# Changelog

Versions of the jstyle plugin. A minor version changes how the agent writes or
behaves. A patch changes wording or metadata without meaning to change
behaviour. A major version would remove or rename something users rely on.

## 0.4.1 (2026-12-11)

Wording and metadata changes for the review in Anthropic's plugin directory.
No change is meant in how the agent writes.

- **Skill:** it no longer says "README" or "URL". Its description and its
  advice on cold reads say "documentation" instead, and its list of sources
  says "a web page".
- **Plugin README:** it drops words the directory flags, such as `CLAUDE.md`,
  "subagent", and "hooks". It no longer calls itself a README or points to
  the project page.
- **`plugin.json`:** it keeps only the homepage link, and drops the `readme`
  keyword.

## 0.4.0 (2026-11-02)

- **Cold-read model:** where the agent can choose, the reader runs on a model
  a tier below the agent's own, but no lower than a mid-tier model, such as
  Sonnet for an Opus session. A second reader uses the agent's own model,
  with the same floor. Before, the reader ran on the agent's own model.

## 0.3.0 (2026-11-02)

- **Cold reads:** the agent now treats a reader's question as a sign of where
  the reader got lost, not as a request to change that passage. It looks for
  the cause, which may be a word, missing context, or an unsettled idea, and
  may sit outside the quoted passage.
- The plugin has its own README, an icon, and keywords for a directory
  listing, and its display name now says "prose style". The skill's
  frontmatter names its license.

## 0.2.0 (2026-11-01)

- **Handover** is now the moment a text is finished for you, including a part
  of a text the person accepts before the conversation moves on. Before, it
  was the moment the text reached its reader, so in co-editing an agent could
  treat every round as still a draft.

## 0.1.0 (2026-11-01)

- First release: one skill, `/jstyle:write`, with principles, facts and
  sources, sentence traps, revising, a final check, and cold reads.
