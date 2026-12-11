<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/readme/icon-a-dark.svg">
    <img src=".github/readme/icon-a-light.svg" width="128" height="128" alt="jstyle logo: an ensō, a circle drawn in one brush stroke">
  </picture>
</p>

<h1 align="center">jstyle</h1>

<p align="center"><i>An opinionated prose style for your AI agent,<br>so more of what you write gets read.</i></p>

<p align="center">
  <a href="#using-it">Using It</a> ·
  <a href="#install">Install</a> ·
  <a href="#an-example">An Example</a> ·
  <a href="#how-it-writes">How It Writes</a>
  <br>
  <sub>
    <a href="#privacy">Privacy</a> ·
    <a href="#disclaimer">Disclaimer</a> ·
    <a href="#license">License</a>
  </sub>
</p>

<br>

> **[Readers stay with your text.](#how-it-writes)** The skill makes the first
> lines count, and keeps each sentence readable in one pass.
>
> **[Cold reads find the gaps.](#cold-reads)** A fresh reader, with none
> of the agent's context, points out what the agent can't see in its own text.

Agents write well now, so what goes wrong is small. A text opens with
background instead of what the reader came for. A sentence has to be read
twice. A paragraph's point arrives late. Each slip is minor, but together
they make prose that is good enough and slightly off. You feel it before you
can say why.

So do your readers. They take in text a few words at a time, and the first
few decide whether they stay. The skill aims to make those words count.
Your reader stays with you instead of asking their agent for a summary, and
more of what you write gets read.

> [!NOTE]
> The skill is for writing text that a **person** will read, such as
> documentation and manuals, code comments and docstrings, emails and
> conversations, many kinds of blog posts, and perhaps marketing copy.

It isn't for text that answers to a rulebook before a reader, such as legal
documents, government papers, or machinery specifications. It's also
unlikely to suit creative writing.

jstyle is a Claude Code plugin with one skill, `/jstyle:write`, which your
agent loads automatically when it writes for someone else. The skill itself is
one Markdown file of about 1,800 words,
[SKILL.md](plugins/jstyle/skills/write/SKILL.md). Read it to see exactly what
your agent is told. The repository also holds a benchmark and other supporting
material.

## Using It

**To write a text,** ask for it as usual:

```
Add a section to README.md on how to run the tests.
```

**To load the skill yourself,** start your prompt with its command:

```
/jstyle:write Draft an email to the team about the release slip.
```

**To check a change,** show it to a [cold reader](#cold-reads):

```
/jstyle:write Show my README.md change to a cold reader. Will they get it?
```

Most agents load the skill automatically when they write for someone outside
the conversation, such as an email or a README, and leave it off for chat
replies. With some agents, the command loads it more reliably.

A cold read gives your text a fresh pair of eyes. A reader with none of your
context trips over a term you never defined, or a step you skipped as obvious.
That matters most when the reader can't ask you, as with a README, or an
instructions file such as `CLAUDE.md`, whose next reader is an agent starting
from scratch.

## Install

jstyle is in
[Claude's plugin directory](https://claude.ai/plugins/id/d4046672-bf5c-4dbb-af78-8cc81af70ff0%40anthropic-plugin-directory).
In the Claude apps and Cowork, open **Customize** > **Plugins**, find jstyle,
and select **Add**. jstyle then updates on its own, and Claude Code picks it
up when you next start a session. In Claude Code 2.1.287 or later,
`/plugin directory jstyle` searches the directory for it, and you can install
it from the results.

To install it from this repository instead, run this in a Claude Code
terminal session, version 2.1.275 or later, then confirm adding the
marketplace and choose a scope:

```
/plugin install jstyle --marketplace ihorh/jstyle
```

The VS Code extension and the desktop app have plugin menus too. Add the
`ihorh/jstyle` marketplace there first, then install `jstyle`. A plugin you
install in one is available in the others on the same computer. [Install
and manage plugins](https://code.claude.com/docs/en/discover-plugins) in the
Claude Code docs covers the other ways to install, scopes, and uninstalling.

Installed from this repository, jstyle doesn't update on its own.
Claude Code turns auto-update off by
default for marketplaces outside Anthropic's own, and this one is outside. To
turn it on, run `/plugin`, select `jstyle` on the **Marketplaces** tab, and
choose **Enable auto-update**. To update once instead, run
`claude plugin update jstyle@jstyle` from your shell.

Adding the marketplace clones the whole repository, benchmark included, though
only the plugin folder is copied into a session. For a smaller clone, add the
marketplace from your shell first, then install the plugin from it:

```
claude plugin marketplace add ihorh/jstyle --sparse .claude-plugin plugins
claude plugin install jstyle@jstyle
```

Some agents and tools see the skill only after it has run once. If yours
doesn't pick it up, run `/jstyle:write` on its own first, and the skill stays
in the conversation.

For other agents, such as Codex, Cursor, or Gemini CLI, or to install for
several at once, use the [skills CLI](https://github.com/vercel-labs/skills).
It needs Node.js 22.20 or later. Run this from your project folder, and pick
your agents when it asks. To install for all your projects instead, add `-g`
to the command.

```
npx skills add ihorh/jstyle --rename jstyle-write
```

The skill is called `write` in this repository. `--rename jstyle-write`
installs it as `jstyle-write` instead, so your agent lists it under that name,
and it won't overwrite another skill called `write` that you may have. If you
already installed the plugin in Claude Code, leave Claude Code out of the
agents you pick, or you'll have the skill twice. To get a newer version later,
run `npx skills update`, which keeps the new name. We've tested the skill only
in Claude Code, and [we'd like to hear](#other-languages-and-models) how it
works in other agents.

Where skills aren't supported, such as a chat app other than Claude's,
you can:

- paste [SKILL.md](plugins/jstyle/skills/write/SKILL.md) into the context
  before asking for a draft, or
- add a line to your instructions file that points at it, such as: "Before
  drafting text for a reader outside this conversation, read
  `<path>/SKILL.md` and follow it."

The skill was written for Claude and other recent models.
[docs/models.md](docs/models.md) says what that means for its contents.

## Turn It Off and On

To compare writing with and without the skill, turn it off and on again
without uninstalling:

- **In a terminal session,** run `/plugin`, and on the **Installed** tab press
  **Space** on `jstyle`.
- **In VS Code,** type `/plugins` and use the toggle next to `jstyle`.
- **In the desktop app,** use its plugin menu.

> [!IMPORTANT]
> Start a new session after each change. A skill that already loaded stays in
> the conversation, so an open session can't show writing without it.

[Install and manage plugins](https://code.claude.com/docs/en/discover-plugins)
lists the other ways to turn a plugin off and on, including from your shell.

## An Example

One task from the first **blind benchmark**: Opus 5.5 updates a CSV tool's
README, so users learn how it handles very long rows before they run into
them.

Without the skill:

> A quoted field can contain newlines, as RFC 4180 allows. The field stays in
> one row. Each row is limited to `--max-row-bytes`, measured in UTF-8 bytes
> and not counting the newline at the end. The limit stops one stray `"` from
> turning the rest of the file into a single field.
>
> When a row goes over the limit, splitlane:
>
> 1. Keeps the first `--max-row-bytes` bytes of the row and writes them to the
>    chunk as a normal row. The rest of the row is dropped, so the written row
>    can have missing columns or an unclosed quote.

With the skill:

> splitlane cuts a row that is longer than `--max-row-bytes` and still writes it.
> It does not skip the row. The chunk gets the first `--max-row-bytes` bytes of
> the row, and splitlane drops the rest of the row up to the next line break. The
> cut usually falls in the middle of a field. The row that gets written can then
> have too few columns or an unclosed quote. An importer may reject it, or accept
> the shortened row without noticing.

The maintainer picked the version with the skill without knowing which was
which, because the other "lost my attention after mentioning RFC 4180." The
version without the skill is the best of its three tries, and the one with
the skill is its first. The
[report](bench/reports/2026-11-01-opus-without-vs-with-skill.md) has the rest
of the story: nine more tasks, and the reason behind every pick.

## Other Languages and Models

We have tested the skill only in English, and only with Claude models in
Claude Code. Its principles and its handling of facts don't depend on English,
so it is likely to help in other languages too. The sentence traps are written
for English, and the skill lets each language's own grammar decide their
details.

If you use it in another language, or with another model or agent,
we'd like to hear how it changed the prose. The [feedback
form](https://github.com/ihorh/jstyle/issues/new?template=feedback.yml) opens
a new issue with one required box, and a few lines in it are enough. Issues
are public.

## How It Writes

The skill puts sourced facts and a clear idea ahead of brevity. It starts
from the facts, then works from the idea down to the words.

- **Facts.** The agent lists its facts with their sources before writing any
  prose, and marks the conclusions it drew itself as its own. The list stays
  in its working notes, and the finished text cites a source only where the
  reader needs one.
- **The idea.** When a sentence stays unclear after rewording, the agent works
  out what it means to say, or what context the reader is missing, before
  writing it again.
- **Paragraphs.** After an edit, the agent rereads the paragraph around it, and
  the section too when the paragraph's point has shifted. A [cold
  read](#cold-reads) finds what the agent's own reread passes over.
- **Sentences.** It watches for patterns known to make a reader stop and
  reparse, such as garden-path sentences, stacked negations, and hidden actors.
- **Words.** It is concise, never compressed: it cuts sentences that carry
  nothing, and keeps the small words that let the rest read in one pass.

Looking back at the blind picks, the maintainer finds that most of the
difference came at the paragraph level.

## Cold Reads

Some text gets one chance with a reader who doesn't share the writer's context,
such as an email, a README, or release notes. For that text, the skill asks the
agent for a cold read before it hands the text over. A subagent or a new
session gets only the text and one line on who it's for, and lists what it had
to reread or couldn't follow. A writer can't find these gaps alone, because
their own context fills them in. Chat replies and small edits skip this step.

A cold read costs extra tokens and time. Where the agent can choose the
reader's model, the skill suggests one a tier below its own, such as Sonnet for
an Opus session. In the maintainer's use, the smaller reader costs less and
guesses less where the text leaves a gap. Where the agent can start a subagent,
the skill tells it to run one without asking, unless your instructions limit
background work. If that's a concern, add a line to your instructions file,
such as "Ask before starting a subagent."

> [!TIP]
> Agents are careful with tokens, so they may skip the cold read, or check
> only the sentence they changed. When a text matters, ask in the chat: "Run
> a cold read on this," or "Reread the whole section after that change."

## Rule Files

The files in [rules/](rules/) aren't part of the plugin. If you like one,
put it in your rules folder, such as `~/.claude/rules/`, or paste it into a
system prompt.

- [rules/punctuation-and-case.md](rules/punctuation-and-case.md) asks for the
  Oxford comma, Chicago title case in headings, and punctuation that takes the
  style of the text it belongs to. It gives way to any style the document or
  the project already uses.
- [rules/chat.md](rules/chat.md) is for an agent's chat replies, which the
  skill doesn't cover. It restates the skill's sentence traps as short rules,
  adds a rule for a missing comma, and asks the agent to raise again any
  question the person hasn't answered. It also bans two patterns: "alone" in
  the sense of "only", and a closing reassurance that the agent stayed in
  scope. These bans reflect the maintainer's taste, and target habits that
  Claude models showed in the maintainer's sessions in late 2026. They are
  meant to be temporary, so drop any that your model no longer shows.

## Benchmark Reports

The table links the latest report for each standing comparison, one we rerun
whenever a run it depends on changes.

- [bench/reports/LOG.md](bench/reports/LOG.md) sums up every report, newest
  first.
- [bench/reports/README.md](bench/reports/README.md) is the recipe behind the
  reports.

Each report shows excerpts and the picks of at most two readers: the
maintainer's, made blind, and the report writer's. So it reflects a narrow
taste. The full outputs are in the repository under `bench/runs/`,
with the task prompts and the project files the models worked from. If you
want a second opinion, compare the runs yourself, or ask your own agent to.

| Comparison | Latest report |
|---|---|
| Sonnet 5.5 vs Opus 5.5, both without the skill | [2026-11-01](bench/reports/2026-11-01-sonnet-vs-opus-baseline.md) |
| Opus 5.5 without the skill vs with it | [2026-11-01](bench/reports/2026-11-01-opus-without-vs-with-skill.md) |
| Sonnet 5.5 without the skill vs with it | [2026-11-01](bench/reports/2026-11-01-sonnet-without-vs-with-skill.md) |

The benchmark's sessions are cold: each one started fresh and wrote a
single text. There, at API list price, a session with the skill cost about
1.8 times as much as one without it. In normal work the difference is much
smaller: over two weeks of the maintainer's own work, the skill added 2.5% to
5% to the cost of all that work, as
[Usage Over Two Weeks](docs/2026-11-16-usage-two-weeks.md) counts. The
skill's own text loads once, and in a long session it soon becomes a small
share. The rest goes to the drafting itself, and sometimes to a cold read: a
subagent that reads the draft fresh, the way your reader will. The agent may
skip it. In the benchmark, Opus ran one in 12 of 30 sessions, and Sonnet in 1.

## Background

The skill grew out of personal writing rules that Ihor H. has used in his
Claude Code sessions for over three months. In October 2026, Claude measured
its own output under those rules: 784 chat replies and 63 documents from 50
sessions. What cost the reader sat in sentence structure, not in single words.
A dropped *that*, one of the habits Ihor suspected, was rare, but each one
that misled made a garden path. Phrases with no verb, often after a colon,
turned up in 3 to 4 of every 100 replies. Clauses nested three deep turned up
in about 2 of every 100 sentences. Some of the verbless phrases had also
dropped context the reader needed, so no rewording could fix them. The first
three findings became sentence traps in the skill: garden-path sentences,
telegraphic style, and center embedding. The last one shaped its third
principle, that clarity comes from the idea and its context.
[How jstyle Came About](docs/background.md) tells the whole story, and [the
study](docs/2026-10-30-readability-study.md) has some of its method and
numbers.

The skill also draws on writing and reading research:

- **Garden-path sentences** (Bever, 1970). An early word invites a reading
  that the rest of the sentence overturns, as in *the horse raced past the
  barn fell*, so the reader has to parse it again.
- **The curse of knowledge** (Pinker, *The Sense of Style*, 2014). A writer's
  own context fills the gaps in their text, which is why the skill asks for a
  cold read.
- **Revision as reordering** (Sommers, 1980). Experienced writers treat each
  addition as a change to the whole, which is why the skill rereads one level
  up after an edit.

## Privacy

The plugin itself doesn't collect, store, or send any data. It is one skill:
written instructions for how your agent drafts text, with no code, hooks, MCP
servers, or network connections of its own. For a cold read, the agent may
give a subagent or a new session only the draft and one line on who it's for.
That reader runs on the same model provider as the rest of your conversation,
so your text goes nowhere new. To have the agent ask you first, add a line
such as "Ask before a cold read." to your instructions file.

## Disclaimer

jstyle shapes how an agent writes. It doesn't check facts, and it doesn't make
text fit for legal, regulatory, medical, or safety-critical use. Review what an
agent writes before you send or publish it. The software comes with no
warranty, as the [MIT License](LICENSE) states.

## Credits

Written by Ihor H., with Claude (Anthropic) as co-author of the skill, the
benchmark, and this README.

## License

Copyright © 2026 Ihor H.

- **MIT** ([LICENSE](LICENSE)) covers the code, the plugin and its skill, the
  rule file, and the benchmark's tasks and world: everything except the
  documentation and the logo listed next.
- **CC BY 4.0** ([LICENSE-DOCS](LICENSE-DOCS)) covers the documentation:
  every file named `README.md`, wherever it sits, and everything in `docs/`
  and `bench/reports/`.
- **All rights reserved** for the logo: the images in `.github/readme/`, and
  `plugins/jstyle/.claude-plugin/icon.png`.
