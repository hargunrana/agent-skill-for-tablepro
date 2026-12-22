# Agent Skill for TablePro

An agent skill that adds, lists and checks saved database connections in
[TablePro](https://tablepro.app), the macOS database client, so you do not have
to click through the New Connection form.

Ask your agent something like:

- "Add my staging Postgres to TablePro over the `staging` SSH alias."
- "What connections does TablePro have?"
- "Set up the MongoDB on my server in my DB client, read only."

## What it does

1. Lists your saved connections over AppleScript, so it does not create a duplicate.
2. Builds a `tablepro://import` link from your SSH config and the details you give. TablePro shows a review sheet, and nothing is saved until you confirm it.
3. Copies the database password to your clipboard without printing it, so you can paste it into the connection editor.
4. Reads the new entry back and tells you what it could not check.

It always sets a Safe Mode level of `alert` or stricter on a new connection. It never creates one at `silent`.

Running queries, browsing schemas and exporting data are not covered yet.

## Requirements

- macOS
- TablePro 0.91.1 or later (the version this was tested on)
- An agent that loads skills in the `SKILL.md` format, such as Claude Code

## Install

For Claude Code, clone it into your skills folder:

```bash
git clone https://github.com/hargunrana/agent-skill-for-tablepro.git ~/.claude/skills/agent-skill-for-tablepro
```

Or download the source from the
[latest release](https://github.com/hargunrana/agent-skill-for-tablepro/releases/latest)
and put the folder in `~/.claude/skills/`.

To update, run `git pull` in that folder.

## What it uses

| | |
|---|---|
| TablePro interfaces | The `tablepro://` URL scheme and AppleScript |
| Reads from TablePro | The connection list: names, types, hosts, ports, Safe Mode levels and ids |
| Writes to your databases | Nothing. It runs no query |
| TablePro's files on disk | Never read or changed |
| Passwords | Never printed, logged or put in a link. They pass through your clipboard only |
| Network | Your agent sends what it reads, such as connection names and hosts, to its model provider |
| Account or payment | None. Free |

The first time it lists connections, macOS asks you to let your terminal or
agent app control TablePro. You can revoke that in **System Settings > Privacy
& Security > Automation**.

## Notice

Agent Skill for TablePro is not affiliated with or endorsed by TablePro.
TablePro is a trademark of Ngo Quoc Dat.

## License

[MIT](LICENSE)
