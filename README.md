# Claude Mining Prompt

A copy-paste prompt that makes Claude Code audit *your own usage of Claude Code* and tell you where your workflow hurts.

Every session you run leaves a transcript on your machine. Those transcripts contain signals you never look at: how often you ran out of context, how often you interrupted or corrected the assistant, which tool calls failed, what you keep re-explaining session after session. This prompt mines all of it and hands you a ranked report of your friction, plus the three highest-ROI changes to make.

I walked through this on [my podcast](https://marketingwithjim.com). This repo is the giveaway.

## What it does

Paste the prompt into a Claude Code session and it will:

1. **Fan out parallel subagents** over your last 30 days of session transcripts (`~/.claude/projects/`), extracting per-session signals: compactions, interrupts, tool errors, permission denials, repeated context, abandoned sessions
2. **Score the pain**, normalized by session length, and surface the worst 20%
3. **Cluster** the signals into recurring themes; a theme must appear in 3+ sessions to count, so one-off noise dies
4. **Recommend, not build.** Each cluster gets exactly one verdict: new skill, automation/hook, config fix, one-off, or leave it alone

The output is a single printed report: ranked friction clusters with time costs, a remedy table, the top 3 changes if you only did three things, and what it deliberately chose *not* to recommend.

## How to use it

1. Open Claude Code (any project, or your home directory)
2. Paste the entire contents of [`MINING_PROMPT.md`](MINING_PROMPT.md)
3. Wait. The fan-out over many transcript files takes a few minutes
4. Read the report and act on the top 3, nothing more

## Why it's designed the way it is

- **Diagnosis only, by force.** The first paragraph forbids Claude from building anything. Without that, an eager assistant "helpfully" writes five skills and a hook before you've even validated the problems are real.
- **Subagents return signals, not opinions.** Raw counts come back as structured rows; the judgment happens once, centrally, not scattered across twenty subagents.
- **Metrics are treated as proxies, not truth.** A session full of interrupts might be you thinking out loud. The prompt explicitly requires flagging sessions where the numbers look bad but the session was fine.
- **Bias against systematizing.** Happened once: fix it by hand next time. Happened three-plus times: worth codifying. When unsure: leave it. Every skill you add is maintenance surface.
- **Excludes subagent transcripts** (`agent-*.jsonl`) and the current session, and greps/`jq`s for signals instead of reading whole files, because transcript lines can be enormous.

## Before you share the output

The report quotes real text from your transcripts (project names, dates, snippets of what you said). That's the point, but it means the *report* can contain private material even though the *prompt* contains none. Read it before you paste it anywhere public.

## Customizing

- **Time window**: the 30-day scope is one line (`find -newermt`). Widen it for a quarterly review.
- **Cluster threshold**: 3+ sessions is the default bar for a real pattern. Raise it if you run many sessions a day.
- **Friction signals**: the per-session extraction list is just bullet points. Add your own (cost per session, model switches, whatever your transcripts can support).

## License

MIT. Take it, change it, mine your own workflow with it.
