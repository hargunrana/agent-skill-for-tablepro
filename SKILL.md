---
name: agent-skill-for-tablepro
description: Add, list and check saved database connections in the TablePro macOS app (PostgreSQL, MongoDB, Redis and others, with or without an SSH tunnel) without clicking through its New Connection form. Use this whenever the user mentions TablePro, wants a database "added to TablePro" or "set up in TablePro", asks to connect a GUI client to a server over SSH, or asks what connections TablePro has, even if they only say "add it to my DB client".
---

# Agent Skill for TablePro

TablePro is a macOS database client. This skill covers listing its saved
connections and adding or changing them from the shell.

Everything marked **verified** was run on TablePro 0.91.1 on macOS. Everything
marked **docs** comes from docs.tablepro.app and was not run. Say which is
which when you report back.

## The one rule: documented interfaces only

Talk to TablePro only through the interfaces its developer docs list: the
`tablepro://` URL scheme, database URLs, AppleScript, the `tablepro` command,
the MCP server and Shortcuts.

Never read, write or delete anything the app keeps on disk: its data folder,
its preferences, its Keychain items or its databases. Those files are not under
the app's stability contract, they carry integrity signatures, and a bad edit
can cost the user every saved connection. Passwords are not in them anyway.

Find the app by its bundle ID, `com.TablePro`, not by a fixed path. It can live
in any folder.

## Step 1: look before you add (verified)

Check that the app is installed and which version it is.

```bash
APP=$(osascript -l JavaScript -e 'ObjC.import("AppKit"); var u = $.NSWorkspace.sharedWorkspace.URLForApplicationWithBundleIdentifier("com.TablePro"); u.isNil() ? "" : u.path.js')
[ -n "$APP" ] && /usr/libexec/PlistBuddy -c "Print :CFBundleShortVersionString" "$APP/Contents/Info.plist"
```

List what exists over AppleScript, so you do not create a duplicate name. The
first call makes macOS ask the user for Automation permission. Wait for them to
answer it; do not work around a refusal.

```bash
osascript <<'EOF'
tell application id "com.TablePro"
  set out to ""
  repeat with c in connections
    set out to out & (name of c) & " | " & (database type of c) & " | port " & (port of c) & " | safe mode: " & ((safe mode of c) as text) & linefeed
  end repeat
  return out
end tell
EOF
```

These are the user's servers. Print only what the task needs, and leave hosts
out unless the user asks for them.

What a script can read on each connection: `id` (the UUID that deep links
take), `name`, `database type`, `host`, `port`, `current database`,
`connected`, `safe mode`, `external access`, `color`, `group path`, `tags`.
Every property is read only.

What a script cannot read: the username, any password, the SSL mode and every
SSH setting. A connection whose **External Clients** level is Blocked is not in
the list at all, so a name can be taken without showing up here. With a project
active, the list holds that project's connections only.

## Step 2: add a connection with the import link (verified)

`tablepro://import` opens a review sheet in TablePro. The connection is saved
when the user confirms the sheet with **Add Connection** (it becomes **Add as
Copy** when a connection to the same server is already saved). Only the name is
editable in the sheet. Never try to confirm the sheet for the user.

```bash
open -b com.TablePro 'tablepro://import?name=NAME&host=DB_HOST&port=DB_PORT&type=MongoDB&username=DB_USER&sslMode=Disabled&safeModeLevel=alert&ssh=1&sshHost=SSH_HOST&sshPort=22&sshUsername=SSH_USER&sshAuthMethod=Private%20Key&sshPrivateKeyPath=/absolute/path/to/key'
```

Required: `name`, `host` (or `socket`), `type`. Percent-encode spaces
(`Private%20Key`, `Verify%20CA`). An unknown parameter is dropped silently and
an unknown value falls back, so check the result in step 4.

| Parameter | Values | Note |
|---|---|---|
| `type` | `MySQL`, `PostgreSQL`, `MongoDB`, `Redis`, `ClickHouse`, `Oracle`, `DuckDB`, `Cassandra`, and the rest | Case-insensitive |
| `port` | number | Defaults to the type's standard port |
| `database`, `username` | text | |
| `sslMode` | `Disabled`, `Preferred`, `Required`, `Verify CA`, `Verify Identity` | **Falls back to `Required` if omitted** |
| `safeModeLevel` | `alert`, `alertFull`, `safeMode`, `safeModeFull`, `readOnly` | **Always pass it.** See the rule below |
| `ssh` | `1` | Without it, every `ssh*` parameter is ignored |
| `sshHost`, `sshPort`, `sshUsername` | | Port defaults to 22 |
| `sshAuthMethod` | `Password`, `Private Key`, `SSH Agent`, `Keyboard Interactive`, `None` | Falls back to `Password` |
| `sshPrivateKeyPath` | path | Use an absolute path |
| `sshJumpHosts` | JSON array of `{host, port, username, authMethod, privateKeyPath}` | docs |
| `color` | `Red`, `Orange`, `Yellow`, `Green`, `Blue`, `Purple`, `Pink`, `Gray`, `None` | |
| `groupName`, `tagName` | text, repeatable | `groupName` nests, outermost first |
| `af_<fieldId>` | driver field, e.g. `af_mongoReplicaSet=myrs` | Field ID case must match exactly |
| `localOnly` | `1` | Keeps the connection off iCloud sync (docs) |

### Safe Mode rule

When `safeModeLevel` is left out, the link saves the connection at `silent`,
which runs every write without asking. This skill never does that:

- Always pass `safeModeLevel`. Use `alert` by default.
- Use `readOnly` when the user only needs to look at data, and offer it for
  production databases and for admin or root users.
- Never pass `silent`. A user who wants it sets it in the connection editor.

### SSH details

Get them from the user's own SSH config instead of asking:

```bash
ssh -G ALIAS | grep -E '^(hostname|user|port|identityfile) '
ssh-keygen -y -P "" -f /path/to/key >/dev/null 2>&1 && echo "no passphrase" || echo "has passphrase"
```

### Things that go wrong

- **TLS through a tunnel.** A database reached through SSH on the server's
  loopback normally has no TLS. Because `sslMode` falls back to `Required`,
  leaving it out makes the connection fail. Pass `sslMode=Disabled`.
- **`localhost` on the far side.** If the database binds `127.0.0.1` only,
  `localhost` can resolve to IPv6 first and miss it. Prefer `host=127.0.0.1`.
- **MongoDB auth database.** There is no documented import parameter for
  `authSource`. For a user created in the `admin` database, leave `database`
  empty so MongoDB authenticates against `admin`. For a user created in
  database `X`, set `database=X`.

## Step 3: the password (verified hand-off)

Import links never carry passwords, and no script can read or set one, so the
user types the password once in TablePro's connection editor. Move it to the
clipboard without ever printing it, and say that you did:

```bash
ssh ALIAS "sudo grep '^PASSWORD_KEY=' /path/to/file.env | cut -d= -f2-" | tr -d '\n' | pbcopy
echo "clipboard holds $(pbpaste | wc -c | tr -d ' ') characters"
```

Then tell the user to open the connection in the editor, paste, save, and copy
something else afterwards (and clear it from any clipboard manager). Never echo
a password, put it in a link, or write it into a file the user did not ask for.

## Step 4: check the result (verified)

Read the new entry back over AppleScript:

```bash
osascript <<'EOF'
tell application id "com.TablePro"
  set c to connection "NAME"
  return {name of c, database type of c, host of c, port of c, (safe mode of c) as text, id of c}
end tell
EOF
```

Error `-1728` means no connection has that name: the user has not confirmed the
sheet yet, or they renamed it there.

AppleScript does not return the username, the SSL mode or the SSH settings. The
review sheet shows them (type, host, port, database, username, SSH auth method,
SSL mode), so ask the user to read the sheet before confirming, and say in your
report that those fields were not read back. Report an actual connect as
untested unless the user confirms it worked.

## Updating an existing connection

There is no documented link that edits a saved connection in place, and every
AppleScript property is read only. Choose by what changes:

- **Password, or one or two fields:** give the user the exact field and value
  to change in the connection editor. This is the reliable path.
- **Many fields:** open a fresh import link with the same name. TablePro offers
  **Add as Copy**, which creates a second entry. Check it, then ask the user to
  delete the old one in the app.
- **Rename only:** the user renames it in the editor.

Deep links and favourites refer to a connection by its `id`, so a copy has a
new identity. Mention that when replacing a connection others use.

## Other entry points (docs)

**Deep links to saved connections.** `tablepro://connect/<id>`,
`tablepro://connect/<id>/table/<table>`,
`tablepro://connect/<id>/query?sql=<percent-encoded>` (opens a tab after a
confirmation, does not run it). Take the `id` from AppleScript.

**Connection URLs.** Plain schemes such as `mongodb://` and `postgresql://`
open with `open -b com.TablePro "<url>"`. A URL that matches a saved connection
uses it; any other URL opens a temporary session that is not saved.

**`.tablepro` files.** TablePro exports and imports connections as files
(File > Import > Import Connections…). Export one from the app to see the
format before writing one by hand.

## Not covered yet

Running queries, browsing schemas and exporting data. TablePro has the
`tablepro` command and an MCP server for those; both need the user to turn the
MCP server on and approve a pairing. Point the user to
https://docs.tablepro.app/integrations/terminal.md and do not turn anything on
for them.

## Report back

Keep it short and separate three things: what was saved and read back, what the
user still has to do (password, confirm, delete an old copy), and what was not
tested (usually the SSH and SSL fields and the actual connect).

## References

- https://docs.tablepro.app/developers/connection-import.md
- https://docs.tablepro.app/developers/url-scheme.md
- https://docs.tablepro.app/developers/applescript.md
- https://docs.tablepro.app/connections/urls.md
- https://docs.tablepro.app/features/connection-sharing.md
- https://docs.tablepro.app/llms.txt (index of every docs page)
