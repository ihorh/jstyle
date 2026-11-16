# Usage Over Two Weeks

*16 November 2026. A note for the maintainers.*

What 17 calendar days of ordinary work with jstyle installed cost, and how much
of that the skill added. It follows
[Usage on One Working Day](2026-11-02-usage-one-day.md), which counted a single
day spent mostly on prose. These 17 days mixed code and docs across several
projects.

## How It Was Measured

- **Source.** The Claude Code session logs on one machine, from 31 October at
  13:21 to the morning of 16 November. Before 13:21 that day, the machine also
  loaded the maintainer's own writing rules in every session. The window starts
  there, so jstyle was the only writing guidance in every session counted.
  Each assistant request was counted once, by its message ID. The count covers
  main sessions, subagents, and `claude -p` sessions. It leaves out benchmark
  runs, of which none ran in the window, and the session that made this count.
- **Prices.** List price per million tokens: Claude Opus 5.5 at $4 input and
  $20 output, and Claude Sonnet 5.5 at $2 and $10, both with cache reads at
  $0.20. Claude Fable 5.2 isn't in the price table this count used, so it is
  priced as Claude Fable 5.1: $10, $50, and $0.25 for cache reads. Fable 5.2
  ran about a third of the spend, so this guess moves the total and every
  share below.
- **Cache writes** are priced at the rate each request logged: 1.25 times the
  input price for a 5-minute write, and twice the input price for a 1-hour
  write. The one-day note priced every write at the 1-hour rate.
- **Cold reads** are the subagents and `claude -p` sessions whose prompt asked
  for one.
- **What it isn't.** It isn't what a subscription bills, and it covers one
  machine.

## Numbers

| Where | Requests | List price | Share |
|---|---|---|---|
| Main sessions, from the moment jstyle loaded | 2,764 | $247.52 | 54% |
| Main sessions, before jstyle loaded or where it never did | 2,917 | $193.50 | 42% |
| Cold reads: 41 subagents and 16 `claude -p` sessions | 82 | $9.35 | 2% |
| Other subagents and `claude -p` sessions | 94 | $5.55 | 1% |
| **Total** | 5,857 | **about $456** | |

By model, Claude Opus 5.5 cost $300 (66%), Claude Fable 5.2 $146 (32%), and
Claude Sonnet 5.5 $10 (2%).

That comes to about $27 a day on average, from $0.93 on the quietest day to
$72.64 on the busiest.

In main sessions, cache reads cost $171, cache writes $146, and output $124.
Cache traffic was 72% of what main sessions cost.

## What jstyle Added

- **The skill text: about $2, or 0.5%.** It loaded in 34 sessions and stayed in
  the context of 2,764 requests, at about 2,500 tokens each. Carrying it cost
  $1.44 in cache reads. Writing it to the cache at each load cost about $0.68.
- **Cold reads: $9.35, or 2%.** That covers 57 readers, which made 82 requests
  between them. The most they cost on any one day was $1.78.
- **Extra writing: a ceiling of about $12.** Of the 34 sessions that loaded the
  skill, 17 loaded it partway through, with at least 15 requests before the
  load and 15 after. In those 17, output rose from 755 tokens per request before
  the load to 971 after. Extending that rise of 216 tokens to all 2,764
  requests that carried the skill gives about $12 at Opus prices. That
  extension is itself an assumption. Pricing each request at its own model
  gives $24, but part of that comes from sessions moving to Fable later on,
  which the skill didn't cause. Either figure is a ceiling, not a measurement:
  the part of a session after the skill loads is the part where text gets
  written, and writing produces more output with or without the skill.

Together, the skill text and the cold reads cost $11.47, or 2.5% of the $456.
Adding the ceiling for extra writing at Opus prices gives about $23, or 5%.
Priced at each request's own model, the sum is about $35, or 8%.

## Claude Code's Usage Panel

The `/usage` panel's 7-day view on 16 November, as Claude Code printed it:

```
Last 7d · shares overlap

57%  Start fresh when you switch tasks · run /clear
44%  Give simple subagents a cheaper model
26%  Stop sessions you no longer need · some ran 8 hours or more

Skills                  % of usage
/jstyle:write                   7%
/doctor                         1%
/mattpocock-skills:grilling     1%

Subagents               % of usage
general-purpose                 1%
jstyle:write                    1%

Plugins                 % of usage
jstyle                          8%
mattpocock-skills               1%

MCP servers             % of usage
ccd_turn                        3%
cloudflare-docs                 1%
```

### How the Panel Counts

Claude Code's docs don't say how the panel attributes usage. The session logs
show how it likely does. Each assistant request in the log names the skill and
the plugin it is attributed to. The tag starts with the request after a skill
loads and lasts to the end of that turn, through every tool call and subagent
the turn starts. Requests after the next prompt carry no tag, even though the
skill text is still in their context.

The comparison below covers the 7 days before this count, from 9 November at
14:26. Unlike the rest of this note, it includes the session that made the
count, because the panel does. In that window, all requests cost $217.06 at
list price. Those tagged with jstyle cost $20.07:

| Row | Panel | Tagged requests' share of cost |
|---|---|---|
| Plugin `jstyle` | 8% | 9.2% ($20.07) |
| Skill `/jstyle:write` | 7% | 8.3% ($18.09) |
| Subagents `jstyle:write` | 1% | 0.9% ($1.98) |

The same sums over tokens, counting every input, output, and cache token alike,
give 5.0% for the plugin, further from the panel's 8%. So the panel most
likely shows a share of cost. That is an inference from the match, not
something Claude Code states. The gap of about a point may come from the
assumed Fable 5.2 price, or from reading the panel a little before this count.

### How the Two Measures Fit Together

The panel shows where the skill was at work. This note asks what would go
away without it. Over the same 7 days, the two split like this:

| Cost | Panel: the tagged turns | This note: what jstyle added |
|---|---|---|
| Output | $8.59, all of it | At most $5.73, the rise in output only |
| Cache reads and writes | $9.50, the context those turns stored and resent | $0.73, the skill text alone |
| Cold reads | $1.98, those the tagged turns started | $4.01, all of them |
| **Total** | **$20.07 (9.2%)** | **$4.74 (2.2%), at most $10.47 (4.8%)** |

The ceiling for extra writing here applies the rise of 216 output tokens per
request, measured above, to the 1,327 requests in this window that carried the
skill, at Opus prices.

The panel counts more for output and the cache. Most of the output in a tagged
turn is text the person asked for, which would be written with or without the
skill. The cache traffic is the conversation the turn carries, which any turn
pays for. The panel counts less for cold reads and the skill text. A cold read
started in a later turn has no tag, which leaves $2.03 of the window's $4.01
in cold reads out of the panel. The skill text that later turns still carry
has no tag either.

So the panel's 8% is the cost of the turns the skill shaped, not the cost it
added. Over this note's 17 days, the same tagged sum gives $34.76, or 7.6%.

## Provisional Conclusions

- **jstyle added 2.5% to 5% to these 17 days:** 2.5% for its text and cold
  reads, and up to 5% with the ceiling for extra writing.
- **The panel's 8% counts whole turns,** so it overstates the skill's cost. For
  the same 7 days, this note's method gives 2.2% to 4.8%.
- **Carrying the skill text costs about 0.5%.** The one-day note found about
  $0.30 of $44, or 0.7%.
- **Cold reads took 2%.** The one-day note found about 8%, on a day spent
  mostly revising documents.
- **This bears out what the README expects** in
  [Benchmark Reports](../README.md#benchmark-reports): in normal work, the
  skill costs much less extra than the 1.8 times its benchmark sessions showed.
- **Long conversations are the main cost:** cache reads and writes made up 72%
  of what main sessions cost.
