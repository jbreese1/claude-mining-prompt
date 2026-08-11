You are auditing my own Claude Code usage to find where my workflow
hurts. This is a DIAGNOSIS-ONLY task. Do not build, fix, or write any
skills, hooks, or automations. Do not edit a single file. Your only
deliverable is a report. If you feel the urge to solve something, put
it in the "recommended remedy" column and stop.

## Data source
My session transcripts live as JSONL files under ~/.claude/projects/
(one folder per project, one file per session). Each line is a JSON
object: user messages, assistant messages, tool calls, tool results,
and housekeeping entries.

IMPORTANT — before reading anything:
- EXCLUDE files named agent-*.jsonl. Those are subagent transcripts,
  not my sessions, and they vastly outnumber real sessions.
- EXCLUDE the current session's own transcript.
- SCOPE: only sessions modified in the last 30 days (find -newermt).
- Transcript lines can be huge. Subagents must NOT Read whole files.
  Use jq/grep to extract fields, e.g.:
    - interrupts:      grep -c "Request interrupted by user" FILE
    - compactions:     grep -cE '"(isCompactSummary|compactMetadata)"' FILE
    - tool errors:     grep -c '"is_error":true' FILE
    - user messages:   jq -r 'select(.type=="user")' for re-explain checks
  Only read actual message text selectively, around the signals found.

## Step 1 — Fan out with parallel subagents
Split the session files into batches (roughly one subagent per project
folder, merging small folders) and launch parallel Explore subagents.
Each subagent returns raw SIGNALS only (no solutions). For every
session, extract:
  - compaction_count: how many times the session was compacted /
    ran out of context
  - interrupts: how many times I stopped or corrected the assistant
    mid-task (aborted tool calls, "no", "stop", "that's wrong",
    re-steering, "[Request interrupted by user]" markers)
  - tool_errors: count and dominant type of failed tool calls
    (permission denied vs. genuine failure vs. wrong-path/not-found)
  - permission_denials: tool calls I declined — these are friction too
  - repeated_context: things I had to re-explain that the assistant
    should have known (same instruction appearing across sessions
    counts double)
  - abandoned: did the session end mid-task with no resolution? (y/n)
  - duration: wall-clock time from first to last timestamp
  - a one-line description of what the session was trying to do
Return this as structured rows (one per session), not prose.

## Step 2 — Score pain
Rank sessions by a friction score built from compaction_count,
interrupts, tool_errors, and permission_denials, normalized by session
duration (a 4-hour session with 3 interrupts is fine; a 20-minute one
is not). State the formula you used. Surface the worst 20%. Treat
these as PROXIES, not truth. Flag any session where the metrics look
high but the session was actually fine (e.g. me thinking out loud, or
deliberate trial-and-error).

## Step 3 — Cluster
Group the signals across ALL sessions into recurring themes. A theme
must appear in 3+ sessions to count. Kill one-off noise. For each
cluster give: name, how many sessions it spans, representative
examples (quote the actual transcript text, with project + date), and
estimated time cost from the timestamps.

## Step 4 — Decide per cluster (recommend, don't build)
For each cluster, classify the recommended remedy as exactly one of:
  - NEW SKILL (recurs often enough to codify)
  - AUTOMATION / HOOK
  - CONFIG or CLAUDE.md fix (includes permission allowlists)
  - ONE-OFF (fix by hand next time, not worth systematizing)
  - LEAVE IT (not worth the maintenance surface)
Rule of thumb: happened once = ONE-OFF; happened three-plus times =
worth systematizing. Bias toward LEAVE IT when unsure. Every skill is
maintenance cost.

## Output
A single report:
  1. Top friction clusters, ranked, with session counts and time cost
  2. A table: cluster -> recommended remedy -> why -> rough config
     sketch (sketch only — do not implement)
  3. The 3 highest-ROI changes if I only did three things
  4. What you deliberately chose NOT to recommend, and why
  5. Data caveats: how many sessions you scanned vs. skipped, and
     anything the proxies can't see
Do not create any files. Print the report in your reply.
