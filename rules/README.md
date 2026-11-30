# Rules

The files in this folder aren't part of the plugin. Installing jstyle doesn't
copy them anywhere, and no session loads them unless you add them yourself.
If you like one, put it in your rules folder, such as `~/.claude/rules/`, or
paste it into a system prompt.

[punctuation-and-case.md](punctuation-and-case.md) asks for the Oxford comma,
Chicago title case in headings, and punctuation that takes the style of the
text it belongs to. It gives way to any style the document or the project
already uses.

[chat.md](chat.md) is for an agent's chat replies, which the skill doesn't
cover. It restates the skill's sentence traps as short rules, adds a rule for
a missing comma, and asks the agent to raise again any question the person
hasn't answered. It also bans two patterns: "alone" in the sense of "only",
and a closing reassurance that the agent stayed in scope. These bans reflect
the maintainer's taste, and target habits that Claude models showed in the
maintainer's sessions in late 2026. They are meant to be temporary, so drop
any that your model no longer shows.
