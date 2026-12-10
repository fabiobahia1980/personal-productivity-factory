# Collector contract (what a digest script prints)

Every collector is `~/.hermes/scripts/<source>-digest.py [hours]`. Cron runs it with the
runtime interpreter, injects stdout into the job prompt, and never shows the output to the
user directly — so the block is DATA for the brief agent, not a finished document.

## Hard contract

- **Always `exit 0`.** A non-zero exit turns into a job failure notice instead of a brief
  line. Catch every exception and print one `unavailable` line with the reason.
- **Exactly one heading**, `## <Source> (window <N>h, fetched <YYYY-MM-DD HH:MM>, <tz>)`.
  Specs key off that heading to decide whether the section exists.
- **Say `unavailable` explicitly** when there is no data yet — e.g.
  `<SOURCE>: no capture file yet — <collector> is not running or the account is not linked.`
  The consuming spec looks for `unavailable` / `no capture file yet` and drops the section
  silently; an empty string would instead look like "nothing happened".
- **Compact labelled lines, not prose.** The shape that works for a message source:

  ```
  VOLUME: <n> messages across <m> conversations
  YOU SENT: <n> messages across <m> conversations — <name> (<n>), <name> (<n>)
  UNANSWERED (last message is theirs): <n>
    - <name> (<age> ago, <n> msgs): <gist ≤160 chars>
  GROUPS: <group> — <n> msg(s), last <age> ago
  ```

  Cap the list (8 lines at 24h, 12 at a week, 18 at a month) — the brief has a word budget
  and will truncate the tail anyway.

## Making the block readable at brief size

The brief agent quotes these lines almost verbatim, so anything the digest does not prune
becomes the user's problem. Four rules, learned by shipping blocks that were technically
correct and still unusable:

- **Drop expired deadlines.** A `prazo de N dias` derived from a publication six months old is
  not news and buries the one live cutoff; keep a derived date only while it is in the future or
  within ~45 days past.
- **Dedupe by the deadline itself, not by the line.** Several publications quote the same
  perícia date with different `(pub. …)` suffixes; key the set on the text before that suffix or
  the block repeats one fact three times.
- **Anchor a decision snippet at the act, not at the letterhead.** Publication text opens with
  court, address and CEP; start the excerpt at the first `DECISÃO` / `SENTENÇA` / `DESPACHO` /
  `ATO ORDINATÓRIO`, otherwise every snippet reads as the same boilerplate.
- **A quiet case is a one-liner of type and court, not a body.** `last 2026-11-23: Intimação
  (TJSP)` tells the user where things stand; a truncated first sentence does not.

## Data model that avoids the usual bug

Key conversations by the **peer identity** (number/UUID, or group id), not by display name
and not by direction. Outgoing records carry the peer in `to`, inbound in `from`; if you key
on a name for inbound and a number for outbound, the same thread splits in two and a replied
conversation keeps showing up as unanswered. Map name for display, join on the id.

Unanswered = the last record of the conversation is inbound. Compute per conversation after
merge, never per message.

## Windows

Cron passes no arguments, so each window gets its own wrapper script
(`<source>-weekly.py` → `digest 168`, `<source>-monthly.py` → `digest 720`). Do not let the
digest infer the window from the hour of day — the same script feeds a 07:00 brief and a
17:00 digest.

## Verification recipe

Append synthetic records covering: one inbound-only thread, one inbound+outbound thread (must
NOT appear as unanswered), one group message, one old record outside the window. Run the
digest at each window, confirm the old record is excluded and the answered thread is silent,
then delete the fake file. Do one run with the file absent to confirm the `unavailable` path.
