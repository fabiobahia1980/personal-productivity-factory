# Identity and accounts — whose WhatsApp, whose name

A brief that attributes a message to the wrong person is worse than no brief. Two failure
modes recur: reading the bridge's chat label as the identity, and reading the wrong
profile's account as the user's.

## Name resolution (precedence, top wins)

1. `~/.hermes/notes/whatsapp-identities.json` — curated jid (or bare number) → label, e.g.
   `"5511…@s.whatsapp.net": "<partner> (esposa, 5511…)"`. Highest priority; edit freely.
2. `whatsmeow_contacts` from `store/whatsapp.db` — the phone address book. Its populated
   column is `push_name` (the name the contact publishes); `first_name` and `full_name` are
   usually empty, so a lookup on those alone finds nobody.
3. `chats.name` from `store/messages.db` — the WhatsApp chat label. **Last**, because it is
   the field that goes stale: a number can sit in the chat list under a relationship the
   user corrected years ago while the address book already says the true one.

Overriding beats deleting: never "fix" a wrong label by mutating the bridge DB (it is
someone else's sync state). Add the jid to the JSON and let the digest prefer it.

## Which account am I reading

`SELECT jid FROM whatsmeow_device` in `store/whatsapp.db` names the paired account
(`5511…:<device>@s.whatsapp.net`, platform iphone). Print it as an `ACCOUNT:` line in every
digest block. Two Hermes profiles can hold two different WhatsApp accounts, and a store
left over from another profile looks identical from the outside.

To answer "is profile X paired?": look for `platforms.whatsapp` in that profile's
`config.yaml`, an MCP entry pointing at a bridge, a non-empty `platforms/pairing/`, and the
`whatsmeow_device` row. A number appearing as a *contact* in the default store is not the
same thing as an account paired to another profile — say so plainly instead of assuming.
Pairing a second account needs a QR/code typed on that person's phone: hand the user the
steps, never simulate it.

Known map (verify, do not trust blindly): default profile = the user's own number <USER_PHONE>,
paired to the bridge on port 8080; the second profile = **<partner>'s number <PARTNER_PHONE> on its
own bridge, port 8082, store `~/.hermes/profiles/<second-profile>/whatsapp-bridge/store/`** (paired via
the `WHATSAPP_PAIR_PHONE` pairing code, LaunchAgent
`ai.hermes.whatsapp-mcp-bridge-<second-profile>`); `<PARTNER_PHONE>` = <partner> (wife, separate account);
`<THIRD_PHONE>` = the sister — the chat label once read "<name> cunhada"). The factory's
briefs read the 8080 store only — that is the user's traffic, and the second bridge is a
separate linked device.

Handing a second profile the default profile's MCP block is the mistake to avoid: it gives
that profile a *client* on the user's phone and looks correct in `config.yaml`. The profile only
owns its own account when its entry carries its own `WHATSAPP_API_URL` and
`WHATSAPP_BRIDGE_TOKEN`.

## A genuinely separate account (the move that actually works)

The bridge opens `store/whatsapp.db` and `store/messages.db` by **relative path** and takes
its port from `WHATSAPP_BRIDGE_PORT`, so an account is isolated by the process's
**WorkingDirectory**, not by a config value. To give a profile its own WhatsApp:

1. Make a bridge dir under the profile: `<profile>/whatsapp-bridge/store/`.
2. Copy the LaunchAgent, change `Label`, `WorkingDirectory`, `StandardOutPath`, and add
   `WHATSAPP_BRIDGE_PORT` (8082 here; 8080 is the default profile, 8081 the signal-cli
daemon, 3000 the Hermes platform bridge) plus `WHATSAPP_PAIR_PHONE`.
3. Point the profile's MCP entry at it: `WHATSAPP_API_URL=http://localhost:8082/api` **and**
   `WHATSAPP_BRIDGE_TOKEN` from that bridge's `store/.bridge-token`. Without the token the
   bridge answers 401 and the MCP server reports a bare connection failure.
4. `launchctl bootstrap` is refused inside a supervised gateway — hand the user the command
   and tell them the log prints a fresh pairing code every retry cycle (KeepAlive).
5. Verify with `select jid, push_name from whatsmeow_device` in the profile's store: an empty
   result means configured-but-unpaired, which must be reported as such, not as "connected".

## Sharing one bridge between two profiles

Adding the same `mcp_servers.whatsapp` block to a second profile gives that profile a *client*
for the bridge, not a second account: one bridge process holds one `whatsmeow_device` pairing,
so both profiles read the same person's WhatsApp. Say this out loud when the user asks for "the
WhatsApp MCP on the other profile" — the wiring is legitimate, the expectation of a different
account is not, and discovering it later looks like the mix-up this file exists to prevent.
A genuinely separate account needs its own bridge store and its own QR/code pairing.

Config shape, per profile (`hermes config set` has no `--profile` flag — the profile is
`HERMES_HOME`, and an existing `mcp_servers: []` list is normalised into a mapping on first
write):

```bash
HERMES_HOME=~/.hermes/profiles/<name> hermes config set mcp_servers.whatsapp.command uv
HERMES_HOME=~/.hermes/profiles/<name> hermes config set mcp_servers.whatsapp.args \
  '["--directory","/home/user/Projects/whatsapp-mcp/whatsapp-mcp-server","run","main.py"]'
HERMES_HOME=~/.hermes/profiles/<name> hermes config get mcp_servers   # read back
```

Then hand the user the one line a session cannot run — the new server only loads after that
profile's gateway restarts — and do not promise a block in the next brief before it does:

```bash
HERMES_HOME=~/.hermes/profiles/<name> hermes gateway restart
```

## Adding people (name + relation in, JID out)

No numbers are needed from the user: everything is resolved out of the two bridge stores.
Read `push_name` — `first_name`/`full_name` are empty for most rows, so a lookup on those
columns reports "not found" for contacts that are present.

```bash
cd ~/Projects/whatsapp-mcp/whatsapp-bridge/store
sqlite3 -readonly whatsapp.db "SELECT their_jid, first_name, full_name, push_name
  FROM whatsmeow_contacts
  WHERE lower(coalesce(first_name,'')||' '||coalesce(full_name,'')||' '||coalesce(push_name,''))
        LIKE '%<name>%';"
sqlite3 -readonly messages.db "SELECT jid, name, datetime(last_message_time) FROM chats
  WHERE jid NOT LIKE '%@g.us' ORDER BY last_message_time DESC;"
```

Then prove the finished file resolves end to end, not just that it parses: load the JSON,
skip `_` keys, and print `jid -> label | chat-name-or-contact-name` for every entry.

Rules that come out of that pass:

- **A person with no WhatsApp cannot be a contact in this file** — a child on an iPad only
  never appears in the bridge. Record them under a `_`-prefixed note key so a later session
  knows the silence is by design, and say which Apple-only channel reaches them.
- **Two numbers for one person is normal** (a father's main and alternate phone, a mother's
  Brazilian and US lines). Both get entries with the distinguishing clause in the label;
  collapsing them into one loses half the traffic.
- **`@lid` twin rows exist in `whatsmeow_contacts`, but DMs key on `@s.whatsapp.net` in the
  chats table.** Do not add lid aliases speculatively: a wrong lid silently relabels a
  stranger, while a missing one only means the pretty label is not applied yet.
- **Roster detail lives in `~/.hermes/notes/whatsapp-accounts.md`** as a table
  (who | JID | what the user told us). The JSON carries the short label the brief prints; the
  note carries the rest. Keep both in the same turn or the file drifts from what he said.

## Reconciliation pass (when the user says "you got a name wrong")

1. Find the jid: `select chat_jid, timestamp, is_from_me, substr(content,1,70) from messages
   order by timestamp desc limit 600`, dedupe per chat.
2. Dump name sources side by side: `full_name, push_name, first_name, business_name` from
   `whatsmeow_contacts` vs `chats.name`, plus `whatsmeow_lid_map(lid, pn)` to confirm the
   phone/LID pairing.
3. Add the corrected jid to the identity JSON, rerun the digest, and quote the changed line
   back to the user as proof.
4. Ask about the numbers you still cannot name (bare phones in the unanswered list) rather
   than guessing a relation — one question beats a wrong sibling.

## Standing context block (put this in the specs, not in memory)

The user's durable constraints change what a priority action may even suggest. Keep them in
`~/.hermes/notes/prompts/{daily,weekly,monthly}-brief.md` as a short factual block:

- A standing access constraint holds (template: an extended hospital stay, a long trip, a disability) — no branch visits, agencies, in-person appointments,
  errands or travel; health items are already handled by whoever is treating him, so no "book / schedule" health items.
- Family facts that already went wrong once: <sister> = sister, <partner> = wife (her own
  WhatsApp account), so never derive a relation from a chat label.
- A benefit case depends on one lawsuit: monitoring only, never an agency trip.
  The monitoring does not depend on the Jusbrasil login — DJEN (no auth) is the primary daily
  feed, see `references/legal-case-sources.md`. So a collector reporting "session expired" is
  not by itself a priority: rerun it once first, since the usual cause is Chrome/CDP not being
  up at the tick. Shape it as an action item only after that retry also fails.

Keep the block to ~5 lines. It is not a data source; it is the fence the priority list
runs inside.
