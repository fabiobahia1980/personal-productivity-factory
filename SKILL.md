---
name: personal-productivity-factory
description: "Add sources to his brief/focus/park factory; keeps focus."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [cron, briefs, digests, productivity, focus, signal]
    related_skills: [hermes-agent, weekly-review-planning]
---

# Personal productivity factory

The user's "productivity factory" is a family of cron jobs that read the same notes and
emit short briefs to the Hermes inbox. Before touching anything, read
`~/.hermes/notes/factory.md` — it is the live map of jobs, schedules, spec files and
injected sources. Then follow this file.

## When to Use

- "add <channel/app> to my productivity factory / to my briefs" — a new data source for one
  or more of the cron jobs. (This skill was renamed from `personal-brief-factory` to
  `personal-productivity-factory`: same job family, name reflects that the factory exists to
  keep the user productive and focused, not to produce briefs for their own sake.)
- A brief, focus gate, park digest or purpose review is missing a section, showing a stale
  source, or reporting data it could not have read.
- A collector stops producing (no capture file, session expired, daemon down) and the specs
  must degrade instead of inventing.
- Re-pointing, re-timing or editing any job in the factory family.
- "add this case / my process to the factory" — a new legal case, or a case document the user
  or his family received. Register it from a CNJ number the official feed answers for, never
  from the document's own number: `references/legal-case-sources.md` has the validation order
  and the party-name search that finds the real case.
- "review / audit my factory" or "what is the factory" — read `factory.md`, then measure the
  runs; answer the definition from the map, never from memory.
- A Jusbrasil "*Processo atualizado* … você foi mencionado(a)" alert lands, pasted or as mail.
  Read the act out of DJEN and check the number against `cases.json` **before** answering: an
  alert for a case the factory does not monitor is a registration gap, and closing it is part
  of the answer. Masked-number recovery, act extraction and the register-and-prove sequence:
  `references/legal-case-sources.md`.

## Shape of the system

- **Specs live in `~/.hermes/notes/prompts/*.md` for all six jobs**; each cron prompt is a
  one-liner that points at its spec. Editing the spec takes effect on the next fire with no
  restart and no cron update — edit the spec, and only touch the cron prompt when its pointer
  changed. **Verify the pointer per job instead of assuming it.** A job can still be carrying
  an old inline copy of its spec: the symptom is a brief whose delivered prompt has no section
  for a source the spec and the collector both cover, while the digest itself runs fine. Read
  the prompt recorded in `~/.hermes/cron/output/<job_id>/<ts>.md` and diff its section list
  against the spec before debugging any script; the fix is `cronjob(action="update", prompt=…)`
  pointing at the spec file.
- **Data arrives as `## <Source>` blocks prepended to the job prompt**, produced by the
  job's `script` (one script per job, run each tick, stdout injected as context). A failing
  script must print one `unavailable` line, never nothing.
- **Jobs:** `daily-brief`, `weekly-brief`, `monthly-brief` (newsletter style), `focus-gate`
  (what needs you now), `park-digest` (17:00, what can wait), `sunday-purpose-review`
  (weekly evidence against `priorities.md`).
- **Accounts:** mail and calendar only through `connectors__gmail__*` /
  `connectors__googlecalendar__*` for `<primary-account>@gmail.com`. The
  `mcp__google_workspace__*`, `_<suffix-a>`, `_<suffix-b>` servers are a different person — never
  open them, in a spec or in a job prompt.
- **A job's output can also land on a messaging platform.** `deliver` is a comma list, so
  `inbox,whatsapp:<chat_id>` keeps the Inbox copy and mirrors the same brief into the user's
  own WhatsApp. Take the chat id from `messaging.<platform>.home_channel.chat_id` in
  `~/.hermes/config.yaml` — never compose a JID from a phone number. Two consequences worth
  stating when you make the change: a multi-target (broadcast) job loses `attach_to_session`,
  so reply-continuity moves to the Inbox item; and 3×/day jobs (`focus-gate`) stay inbox-only
  unless asked, or the channel becomes noise the user stops reading.
- **Prove a delivery target with a throwaway one-shot job, not with a real brief.**
  `cronjob(action="create", schedule="in 2m", deliver="<platform>:<chat_id>",
  enabled_toolsets=[], wrap_response="off", prompt=<one line to echo>)`, wait for it to
  complete, then read the message out of the bridge store or the rendered channel —
  `last_status: ok` with an empty `last_delivery_error` only means the sender did not raise.
  `remove` the job afterwards; firing a real brief to test a channel costs a full agent run
  and lands a half-context brief in the user's inbox.

## Public mirror (de-identified copy)

This skill is published at `github.com/fabiobahia1980/personal-productivity-factory` (public,
MIT). **Never push this working copy verbatim** — it carries real numbers, names and case
numbers. The published copy is regenerated by copying this directory and running
`scripts/publish-public.sh`, which rewrites the identifiers to placeholders
(`<USER_PHONE>`, `<partner>`, `<second-profile>`, `<bank>`, `<CNJ-NUMBER>`,
`Example Group`), builds a fresh single-commit history and force-pushes. Because git history is
permanent, screening must happen *before* the first push; a token without `delete_repo` cannot
erase a bad first commit.

## Handing the factory to someone else (a portable kit)

"Crie um passo a passo para o <pessoa> instalar e configurar a skill" is a delivery task, not
a profile edit. The deliverable is a package that installs on a machine where none of this
exists — never a copy of the live factory: these specs reference his bridge, his mail
connectors, his WhatsApp identity file and his legal cases, and a relative should not inherit
a collector that reads the user's mailbox.

- **Ship a stripped family version under the same skill name**, and say so in the reply. Generic
  specs, one local collector, three notes files as the whole data layer. Anything that needs a
  bridge, a connector or a CDP scrape is dropped rather than stubbed.
- **The notes are the contract:** `tarefas.md` (`- [ ] item dd/mm`), `prioridades.md`,
  `decisoes.md`. The collector prints `unavailable` when they are absent, never nothing, and
  skips `[x]` so finished work never comes back — a fresh machine's empty `tarefas.md` then
  reads as "no data yet" instead of a broken job.
- **`instalar.sh` installs, it never overwrites:** copy skill/specs/scripts, create notes only
  behind `[ -f … ] || cp`, then run the collector at the end so the install proves itself in
  its own output.
- **Test the installer into a throwaway `HERMES_HOME`** — `mktemp -d`, inline prefix, never
  `export` — then confirm registration with `HERMES_HOME=<tmp> hermes skills list`. A skill
  folder that merely exists on disk is not an installed skill.
- **Jobs are created by pasting one prompt, not by the recipient hand-writing CLI:** an
  `ATIVAR-NO-HERMES.txt` (schedules, `script`, `deliver`, "run one brief and show me the
  artifact") that the agent executes. Give the `hermes cron create` equivalents too, but the
  paste block is the path a non-technical recipient actually completes.
- **Write the guide in plain language and prove each claim:** install command, model id, quota
  numbers and the collector's own output are verified on this machine before they go in
  someone else's PDF; anything unverified is either dropped or marked as unchecked.

## Watchlist (chats the user wants reported on every fire)

"Add these groups to the watchlist" means curated reporting, not a spec edit per group. Three moves:

1. **Register in `~/.hermes/notes/whatsapp-watchlist.json`** as `{chat_jid: label}`, keys starting
   with `_` skipped. Resolve every name against the bridge store first
   (`select jid, name from chats where jid like '%@g.us'`) and report the misses instead of
   guessing: users say "groups" for entries that are DMs (a person, a store's support bot), and a
   group title often has numbered twins (`💫 Example Group…`, `💫#2 Example Group…`, `#3 …`) — take the exact
   title, then say which variants you left out and offer to add them.
2. **Let the digest emit a `WATCHED` block.** `whatsapp-digest.py` prints one line per entry every
   fire — messages in the window, age, last speaker and gist, or `quiet <age>` when the chat had no
   traffic. That is the whole point: the top-N `GROUPS` line is ordered by recency and cannot keep a
   small curated group visible next to one carrying 500 messages a day.
3. **Tell each spec to read it first** — one clause in the WhatsApp section ("the block's WATCHED
   chats are the always-report list, so that line draws on them first and never drops one because a
   louder group outranks it") without raising the section's line cap. Silence on a watched chat is
   itself reportable (`quiet 5d`), so the block never hides an entry either.

Verify by running the digest at both windows (24h and 168h) and reading the block; the daily,
weekly and monthly specs all consume the same lines, so a fix in the collector reaches all three.

## People (the other "add to the factory" request)

"Add these contacts" is a different move from adding a channel: nothing is installed, the
`whatsapp-identities.json` label layer is what changes, and the bridge's own stores are never
written to.

1. **The user gives names and relations, not numbers.** Resolve each one to a JID from the
   bridge store before writing anything — and read `push_name` first: `first_name` and
   `full_name` are usually empty in `whatsmeow_contacts`, so a query on those two columns
   returns blank rows for people who are right there. Match against
   `coalesce(first_name,'')||' '||coalesce(full_name,'')||' '||coalesce(push_name,'')`, then
   confirm the JID against `chats(jid,name)`.
2. **Write short labels.** The value is printed verbatim in every brief, so
   `Ana (filha, 22)` beats a biography; ages, employers and diagnoses go in the roster
   section of `~/.hermes/notes/whatsapp-accounts.md`. Keys starting with `_` are notes the
   digest skips (`"_no_whatsapp": …` is where a person with no WhatsApp is recorded — otherwise
   their absence reads as an omission instead of a fact).
3. **Verify the whole file in one pass** before claiming it: load the JSON, resolve each key
   against `chats` and the address book, and print `jid → label | chat:<name>` so every entry
   shows the chat it will actually rename.
4. **Do not add family to the watchlist.** The watchlist prints a line every fire even when the
   chat is quiet, so ten family entries bury the briefs; the UNANSWERED block already surfaces
   them the moment they write. Say why you skipped it and offer it as an option.
5. **Then run the digest** (`python3 ~/.hermes/scripts/whatsapp-digest.py 24`) and quote a line
   whose label changed — proof the labels are live, not just written.
6. **Flag every place the chat label contradicts what the user just said** (his mother's US
   number saved as "Sogra <name>", his sister as "<name> cunhada") and say which one you applied.
   A silently corrected relation is a relation he cannot check.

Resolution queries, the roster format and the label-precedence rules:
`references/identity-and-accounts.md`.

## Standing decisions close the loop

When the user answers a brief ("that's a refusal", "he sells courses through mailing lists"),
the reply fixes nothing by itself: the next fire has no memory of the conversation. The fix is
an entry in `~/.hermes/notes/decisions.md` written in the same turn, plus a spec that reads it
before classifying.

- **Entry shape:** `<sender or subject> — what it is, and the standing answer`. Name the
  *class* when the sender is not a person (course vendor mailing him, support bot, funnel that
  "reserves a seat"): a one-event note like "not attending" only silences that meeting, and the
  next mailing returns. A refusal of a person's event and a refusal of a mailing list are
  different entries.
- **Read side:** every spec that surfaces humans reads the file first — `focus-gate` as its own
  numbered step before classification, `daily-brief`, `weekly-brief`, `monthly-brief` and
  `park-digest` inside their hard rules. One sentence, same in all: an item a standing decision
  already settles is not a candidate (refusal made, event he skips, person already answered);
  re-asking something he answered once is a failed run.
- **The trap this prevents is a decision nobody reads.** A note in chat or in a file no spec
  opens looks like a closed loop and resurfaces every 3 hours. After adding an entry, grep the
  specs for `decisions.md` and confirm the count — writing is not wiring.
- **Keep the collector honest.** The raw `UNANSWERED` line still lists that sender; the filtering
  happens in the spec, not in the digest, so the user can always see what was dropped and why.
  Do not quietly remove people from a collector to make a brief look clean.
- **A repeated correction is a wiring bug, not a comprehension bug.** If the user says "I
  already answered this", check the decisions file and its readers before apologising: the
  answer usually exists and nothing consults it.

## Adding a source (the repeatable move)

1. **Check for an existing collector before writing one.** `ls ~/.hermes/scripts/*<keyword>*`
   and read the map's scripts table: a parallel session or an earlier turn may already have
   shipped this source under another name (`<x>-djen.py` vs `<x>-digest.py`, a connector inside
   `~/Projects/`). Two collectors for one source means two parsers, two failure modes and a
   `brief_common.py` that reads as if both are live. Consolidate instead of shipping a twin:
   keep the richer one primary (curated per-case annotations beat raw API output), keep the
   small self-contained one as the fallback, and say in `factory.md` which is which and that
   the other is unattached.
2. **Write `scripts/<source>-digest.py [hours]`**: read-only, stdlib only, no prompts, always
   `exit 0`, prints exactly one `## <Source> (window …)` block. Keep it small — the target
   brief is 170-340 words total, so the block gets a handful of lines, not a transcript.
2. **A source that needs a live stream** (a long-running subscriber appends to
   `state/<source>-inbox.jsonl`) also needs something to restart it after a reboot. The
   agent can write the launcher script and the supervisor entry, but registering it is
   denied inside a session — hand the user one line to run and tell them the entry also
   takes effect at next login. Until then start the launcher yourself from the session:
   `terminal(background=True, persist_on_release=True)` running
   `/bin/bash ~/.hermes/scripts/<source>-capture.sh >> ~/.hermes/logs/<source>-capture.log 2>&1`,
   then prove liveness from the log line and the artifact, not from the PID.
3. **Add the thin per-window wrappers** a job needs (`<source>-weekly.py` = `digest 168`).
   Cron's `script` field takes a name inside the scripts dir and **no arguments**, so a
   wrapper is the only way to vary the window per job.
4. **Attach it to the jobs that should see it**: `cronjob(action="update", job_id=...,
   script="<source>-digest.py")`. For the three briefs, add it to `scripts/brief_common.py`
   instead so all three get it from one place. When a source has both a reliable official feed
   and a login-gated scrape, wire the official one first and keep the scrape as fallback: run
   the API digest, print it unless its output starts with a fixed `unavailable` sentinel, and
   only then run the scrape. Relieving a section of its dependency on a logged-in browser is
   worth more than making the scrape prettier — see `references/legal-case-sources.md`.
5. **Give every consuming spec an explicit skip branch**: "if the block says `unavailable`
   or `no capture file yet`, omit the section and say nothing about it". Without that
   sentence a dead collector turns into invented content on the next fire.
6. **Verify with synthetic data before trusting it**: append fake records to
   `state/<source>-inbox.jsonl`, run the digest at both windows, read the output, then delete
   the fake file — never leave test rows where the next brief will read them. For a collector
   that scrapes a live site, run it twice back to back instead: real data twice proves both
   the parser and that the page settles.
7. **Run the job once and read the artifact, not the tool result.** `cronjob(action="run",
   job_id=...)` returns only "started"; the proof that the agent used the new block is the
   markdown under `~/.hermes/cron/output/<job_id>/<timestamp>.md`, which contains the injected
   script output AND the delivered response. Grep that file for the `## <Source>` heading and
   the brief's own section before claiming success — a collector can work perfectly while the
   prompt never mentions the section.
8. **Update `~/.hermes/notes/factory.md`.** It is the map every future session reads first:
   add the source to the injected-sources column of each job that now receives it, add the
   script to the scripts table, and note where its credentials/session live. A stale map sends
   the next session hunting for a source that already exists.

Depth on the collector contract (fields, windows, what the briefs quote):
`references/digest-contract.md`. Depth on Brazilian legal-case sources — DJEN, DataJud and
when the Jusbrasil scrape is justified, with the exact calls:
`references/legal-case-sources.md`. Depth on whose account/name a messaging block is
reading, the precedence order and the standing-context block:
`references/identity-and-accounts.md`.

## Auditing the factory (the recurring "review my factory" request)

Read the map, then measure. Never grade the system from the specs — a spec that describes a
perfect job says nothing about whether that job ever ran.

1. **Runs.** `sqlite3 ~/.hermes/cron/executions.db "select job_id,status,count(*),
   max(substr(claimed_at,1,16)) from executions group by job_id,status"`, plus
   `select count(*) from cron_incidents`. A job with **zero rows has never run** — it is
   unproven, whatever `cronjob list` reports as its state.
1b. **Armed jobs.** List every job with `enabled: false` and read `paused_reason`. A pause with
   `paused_reason: None` is an accident or someone else's mid-task cleanup, not a decision —
   treat it as suspect and check the obligation it chases against the source (DJEN, the group,
   the docket) before trusting the silence. **A chase job due on the wall date is not a chase
   job**: with only the "verify the filing" one-shot armed, the deadline has no margin to
   correct course. Re-arm the earlier reminder when the source shows no filing — resuming a
   read-only inbox reminder is reversible and cheap, while a missed legal cutoff is not — and
   say plainly which evidence ("no DJEN movement since <date>") justified it.
2. **Liveness per source.** A collector is alive only if its artifact exists
   (`state/<source>-inbox.jsonl`, capture file) or its digest prints data. A process visible
   in `pgrep` with no artifact is silence dressed as health: report it as "never produced".
   **Then check who owns the PID**: `ps -o ppid= -p <pid>` — PPID 1 means launchd, PPID equal
   to the gateway's PID means a child a session spawned, which dies on the next gateway
   restart (and on reboot) even though the plist is sitting in `~/Library/LaunchAgents`.
   Cross-check `launchctl print gui/$(id -u)/<label>`: `Could not find service` is the proof
   that a file on disk is not a loaded agent, and report "running but unsupervised" rather
   than "running". `launchctl bootstrap` is refused inside a gateway session, so the fix is a
   command block for the user: `pkill -f <collector>; launchctl bootstrap gui/$(id -u)
   <plist>` for daemon and collector, then `launchctl list | grep <label>`.
   The mirror-image trap is a collector that writes its artifact only when the first message
   arrives — then a correct, connected subscriber with a quiet day prints "no capture file
   yet", which reads as broken. Fix the script, not the digest: create the artifact at
   startup (`open(OUT, "a").close()`) and log one line naming the upstream URL and the masked
   account, so file-present-but-empty means "running, nothing arrived" and only a missing file
   means "not running".
3. **Delivered output.** Read the newest `~/.hermes/cron/output/<job_id>/<ts>.md` and measure
   the brief from the `**Response Characters:**` / `## Response` marker — the record also
   carries the whole prompt and every injected block, so a 230-word brief reads as 1,700
   words of file. Judge the response section only.
4. **Contract compliance.** Run `~/.hermes/scripts/verify-brief.py <job_id>` and quote its table
   rather than counting by eye: word ceiling per job, required sections present, and sections that
   should have been omitted for an `unavailable` block actually omitted. A response with zero
   recognised headings is a failed run wearing `ok` — the script says `not a brief`.
5. **Dead weight.** Scripts in `~/.hermes/scripts/` that neither a job nor `brief_common.py`
   references, and rows in `factory.md` that no longer match the store.

Deliver a verdict with those numbers attached and an ordered action plan; the user asks for
an opinion, not a tour of the code.

**A request to review your own last message is a request for a decision, not another plan.**
When the same message comes back as "review … give your opinion" two turns running, the analysis
has converged and the loop is the deliverable's enemy: name it in one line, correct only what is
actually wrong (a wrong number, a recommendation the code contradicts), and execute the
highest-value item that needs no permission. Rank by consequence first — a legal cutoff beats a
security nicety, and a duplicate code path that already caused a bad write beats a port that is
only theoretically exposed — then by reversibility, then by who owns it. Items that need an
admin account, a GUI, or a product decision are reported with that reason instead of being
re-offered as options.

## Rules that always apply

- **A `hermes cron run` publishes.** There is no dry-run flag (checked: `hermes cron run --help`
takes only a job id), so every test fire lands in the user's inbox — six did on one afternoon
while a spec was being verified. Check data wiring by running the collector directly
(`python3 ~/.hermes/scripts/brief-daily.py`, no agent, no delivery); spend one real fire per
*change*, never per *check*. Then score that fire with `verify-brief.py` instead of firing again.
- **Severity is tiered, and Casos is the only required source.** A dead engagement feed
  (LinkedIn, Instagram, YouTube, Signal, WhatsApp) is a warning: the specs deliberately allow
  omitting a section whose block says `unavailable`, and a dead scrape must never suppress a
  brief. A dead or absent Casos block is a hard failure, and so is a Casos section missing from
  a response whose block had data — that one is the model ignoring data it was given, which is
  worse than a collector outage. `verify-brief.py` encodes exactly this; keep the two in step.
- **One section name per source.** The legal block prints `## Casos` whatever produced it
  (`brief_common.normalize_casos()` rewrites the DJEN wrapper's `## Jusbrasil`); producers used
  to disagree, so every run showed a phantom missing section and a dead source was
  indistinguishable from a renamed one. Normalise in the shared runner, not in each producer —
  one of them lives in `~/Projects/jusbrasil-connector` and is not yours to edit.
- **The spec and the collector are edited by whoever is in front of them.** Twice in one session
  another agent changed `notes/prompts/*.md` and `brief_common.py` mid-task (retiring YouTube,
  renaming Jusbrasil→Casos). Re-read a file immediately before rewriting it, and check its mtime
  when behaviour disagrees with what you read minutes ago; `write_file` refuses a stale
  overwrite for exactly this reason — the refusal is the signal, not an obstacle.
- **Score the output, not your impression of it.** `~/.hermes/scripts/verify-brief.py [job_id]
  [--ceiling N]` reads the newest `~/.hermes/cron/output/<job>/<ts>.md`, splits at `## Response`,
  prints words vs the spec's ceiling, missing sections, and dead injected blocks; exit 1 on a
  breach. Pass `--ceiling N` when a spec's ceiling changed mid-day, since the script can only read
  the spec on disk now — historical runs carry no copy of the ceiling they were written against.
- **Read-only.** No spec may send, reply, archive, label or delete anything, in any channel.
- **Read-only binds the job, not the session.** The delivered brief is a read-only artifact,
  but the user routinely answers it with "P1 do this, P2 send that" — that turn is the
  authorization to write, and only for the items it names. Per item: re-open the live thread
  before acting (an earlier session may already have replied, or replied twice — report the
  duplicate, do not resend), verify a real send from the rendered thread, and leave every
  action it did not name unsent. When an item's answer could have changed since the brief
  (a docket, a group, an inbox), refresh that source first: "check Jusbrasil before we message
  the group" is one ordered task, not two parallel ones. A deadline the user approves as a task
  is due about a week before the wall, not on it — that is what leaves room to chase the lawyer
  — and the proof of creation is a read-back list, not the insert response.
- **When an obligation closes, close the reminder that chased it in the same turn.** A one-shot
  factory job exists to chase a document or a filing; once the lawyer or the source confirms it is
  done, `pause` that job with its reason and keep only the downstream check (the protocol receipt,
  the hearing date). Left armed, it makes the brief nag about finished work and trains the user to
  skim the channel. Pausing is reversible and the confirmation rarely covers the downstream step —
  decide which one the message actually closes before touching either. Concretely, four writes in
  one turn: (a) `decisions.md` entry so the specs stop proposing it; (b) the cron job `pause`d;
  (c) the *structured state* rewritten — a `cases.json`/`deadlines` label that still reads "enviar
  <documento> até 18/12" keeps printing an imperative for work already done, so retitle it to the
  remaining action ("conferir a juntada"); (d) the underlying task in its own system closed
  (`connectors__googletasks__PATCH_TASK` with `status: "completed"`), because the brief's Tasks
  section reads Google Tasks directly and will re-list it whatever `decisions.md` says.
- **`hermes cron pause <id>` takes no `--reason` flag; the reason is a field.** Pause with the CLI
  (`hermes cron pause <job_id>`), then write `paused_reason` into `~/.hermes/cron/jobs.json` after
  backing the file up — the audit reads that field, and a pause with `paused_reason: null` reads as
  an accident to the next session. In that file the key is `id`, not `job_id`.
- **Not every brief consumer reads `decisions.md`.** The five item-surfacing specs do; the Sunday
  purpose review measures `priorities.md` instead. So an answer that satisfies half of a priority
  ("the lawyer confirmed the filing") needs an annotation in `priorities.md` stating which half is
  done and what is still measured — otherwise the familiar reminder returns on a different channel
  and looks like the earlier fix failed. Grep the spec count after wiring: `grep -c decisions.md
  ~/.hermes/notes/prompts/*.md`.
- **Never invent.** An empty week is reported as an empty week; a missing call is one line
  saying so. This is the whole value of the system.
- **A file the user is meant to author will stay empty — draft it, do not ask.** `priorities.md`
  is the input of the only job that measures the year, and as long as it holds `<unset>` that
  job prints its own "not set" template and measures nothing. Asking for three life priorities
  cold is a blank-page task and it does not get done; deriving them is not the same as inventing
  them. Read the evidence the factory already holds (sent mail, message volume, commits, open
  cases, deadlines), write three candidate lines in the file's own `<priority> — evidence I'd
  accept` format, tie each clause to something a cron job can actually observe, and present it
  for edits. Before writing, re-read the file: a parallel session may already have filled it
  with a better-grounded set, in which case merge the new request into their line instead of
  overwriting it.
- **When a priority names a project or another Hermes profile, measure that profile from its own
  stores.** A scaffolded profile looks like progress in every directory listing and like zero in
  any honest measure. Read `~/.hermes/profiles/<name>/{state.db,cron/jobs.json,cron/executions.db}`
  with `sqlite3.connect("file:…?mode=ro", uri=True)` and print sessions, messages, job count,
  run count and last activity, saying `the profile has never run` when they are all zero. Wire
  that tiny digest into the Sunday review, so the priority's status is data and not an
  inference from file mtimes.
- **Verify the wiring, not the intention.** After re-pointing a job, read back the job list
  and confirm `script` per job.
- **Retiring a source is three edits, not one.** Removing the collector from `brief_common.py`
  leaves the specs still promising a section, so every fire prints `session expired`/`unavailable`
  and the brief spends a line explaining a source that is gone. Drop the input line and the
  output section from each consuming spec in the same turn, then record the retirement (and how
  to reverse it) in `factory.md`. A skip branch is for an outage; a retired source gets deleted.
- **One source, one window per job.** Two windows mean two wrappers — do not make a digest
  infer its cadence from the clock.
- **A messaging thread counts as a person waiting.** Unanswered DMs outrank content
  engagement in every priority ordering; keep that wording in the specs.
- **A spec carries the user's durable constraints, not only its section list.** Whatever makes a
  plausible action impossible — being housebound, a benefit that only moves when a lawsuit
  moves, a thread the user has already answered — goes into a `STANDING CONTEXT` block in every
  brief spec (daily, weekly, monthly), phrased as fact and closed with "tasks he reports as done
  must not come back as priorities". Without it the priority list invents errands: a bank branch
  visit for someone housebound, exams already owned by another provider, a reply he already sent.
  Durable constraints live in the spec's `STANDING CONTEXT`; item-level answers (this sender,
  this event, this thread) live in `notes/decisions.md`, which every item-surfacing spec reads
  first — see *Standing decisions close the loop* above. Encode his *parked* decisions as a
  wait-until rule ("do not suggest chasing X before <date>") and delete any earlier "chase Y"
  note in `cases.md` that now contradicts it, or the next brief re-proposes the outreach he
  explicitly declined. When the user corrects a fact (relation, account owner, what he already did), fix the specs in the same
  turn — a correction left only in chat returns in tomorrow's brief.
- **A case is registered from a validated CNJ number, never from a paper.** A document can be
  a template, a cover sheet or a typo'd transcription while the underlying case is real under
  another number — validate the check digit, search DJEN by the party's surname, and record the
  unusable number next to the real one so no later session repeats the dead lookup. Say in the
  reply which number is wrong and why; that sentence is the part the user acts on.
- **A docket alert is a registration gap until proven otherwise.** Courts notify on cases the
  factory never registered (a 2009 falência surfacing years later), and the Jusbrasil e-mail's
  own "em geral é um procedimento normal" line is template prose that calls any act a despacho —
  neither is an answer. Resolve the masked number, quote the act from DJEN, then decide who the
  deadline actually binds: a "ciência às partes" in a mass-creditor case runs against everyone but
  is filed by the party of the incident, so saying "prazo de 5 dias" without saying "not yours to
  file" manufactures a false obligation, and saying nothing manufactures a missed one.
- **A deadline line must say what the case is about and what it demands.** A bare CNJ number
  plus "prazo de 30 dias" forces the user to ask "what is it related to?" — carry the parties
  and the object (`the user x <bank> — FGTS/conta`), the concrete obligation in plain words
  (`juntar <documento exigido> + <laudo atualizado>`), the consequence (`sob pena de não
  haver perícia`), and the hearing/perícia date if one is set. **The operative cutoff of a
  court deadline is the last court day before the judicial recess, not the nominal countdown**
  — a prazo ending ~26/12 with recess opening 18/12 must be filed by 18/12 or the right is
  lost whatever the calendar says. Always state both dates ("filed by 18/12, before recess;
  the 30-day prazo otherwise runs to ~26/12"). The same goes for a case
  follow-up: name the subject before quoting the movement, or the priority action is
  unactionable and the user has to ask. Deadlines belong in structured state, not prose —
  see `references/legal-case-sources.md`.
- **A court docket is not the case's clock — the case group is.** Jusbrasil can show nothing
  for days after a perícia while the outcome already exists in the WhatsApp group, and the
  group can discuss a decision DJEN has not carried yet. Cross-check the two before writing a
  line: a movement the docket does not have yet is exactly the kind of gap the user wants
  named ("perícia was yesterday, nobody reported the result"), not smoothed over as "no news".
  When the question is "was the petition actually filed?", neither DJEN nor the group can
  answer — read the PJe consulta processual, whose captcha the user types once in the headed
  Chrome window: `references/legal-case-sources.md`.
  Method, group-to-case mapping and what to record in `~/.hermes/notes/cases.md`:
  `references/legal-case-sources.md`.
- **Identify which case a group is about by its lawyer, never by its name.** WhatsApp group
  names in this family drift and get swapped (a group labelled with one benefit carrying a different case and
  lawyer). Read who is actually in the thread — advogado, advogada, the clinic — and key the
  case off that; the display name is the least reliable field. When the label is wrong, offer
  the rename and say which jid it is, and record the mapping in `cases.md` so the next brief
  does not repeat the mistake. The trap is a near-twin name: a family group and the working
  group can both read like "Processo <name>", so resolve the jid from the thread that carries
  the lawyer or the document-prep traffic and record the other one explicitly as secondary —
  posting a status into the family group instead of the case group reaches the wrong audience.

- **Never `export HERMES_HOME` in the session shell — pass it inline.** The terminal session
  persists env across calls, and the collectors resolve their notes through
  `os.environ.get("HERMES_HOME") or ~/.hermes`. One `export HERMES_HOME=<profile>` to run a
  `hermes config set` therefore leaves every later digest reading the *other* profile's
  `notes/`, which prints `CASOS: unavailable — no CNJ numbers found in notes/cases.md` while
  the real file is full of them. It reads like a broken parser and is a stale env var: use
  `HERMES_HOME=... hermes config set ...` (prefix, one command), and `unset HERMES_HOME`
  before diagnosing any "unavailable" that appeared right after profile work.
- **The judicial block has two headings.** `jusbrasil-djen.py` prints `## Jusbrasil` and
  carries curated `HARD DEADLINES` from `cases.json`; the fallback `casos-digest.py` prints
  `## Casos` and derives prazos only from publication text, so it never knows a recess cutoff.
  A spec that names only `## Casos` silently ignores the richer block. Wire the connector
  first in *every* job that needs deadlines (focus-gate and the Sunday review had been left
  on the fallback and so never saw an 18/12 cutoff 10 days out), and name both headings in
  the spec.

## Pitfalls

- **Header counts come from `ids_only=true`, never from `resultSizeEstimate` or a hand tally.**
  The estimate is approximate — it can be several times the real page — and counting message
  objects by eye across pages drifts by one or two. Fetch ids with `ids_only=true` and
  `max_results=100`, count them in Python, and put that number in the digest's first line: the
  header counts are assertions, not decoration. **For the per-bucket "filed without you" counts,
  call `ids_only=true` once per Gmail category label** (`CATEGORY_PROMOTIONS`, `_SOCIAL`,
  `_FORUMS`, `_UPDATES`, `_PERSONAL`) over the same query: five JSON lists of ids instead of
  paging 200 full messages into context, and the buckets sum to the header total exactly
  (`resultSizeEstimate` said 201 where the real unread count was 54). Read metadata only for
  the buckets that can hold a person — promotions and social never need a subject line.
- **Calendar actions: the connector catalog has `EVENTS_LIST`, not `EVENTS_LIST_ALL_CALENDARS`.**
  List a window per calendar with `connectors__googlecalendar__EVENTS_LIST`
  (`calendarId="primary"`, `singleEvents=true`, `orderBy="startTime"`, RFC3339
  `timeMin`/`timeMax` with the `-03:00` offset — Z-times shift the day). A spec naming a
  tool the catalog lacks sends the next run into `tool_search` guessing; when writing a spec,
  resolve every `connectors__*` name against `tool_search` once instead of inventing one.
- **An event that starts days before the window and ends weeks after it is a typo, not an
  event.** Multi-day blocks surface in a 24h window because the window tests overlap, so a
  "Cartorio <bairro>" block open from 04/12 to 02/01 shows up as today's schedule. Say so in
  one clause ("still open through 2 Jan — likely a wrong end date") instead of listing it as
  today's appointment or silently dropping it. In the park digest, whose `Tomorrow needs you`
  block has three slots, the clause rides inside an existing line or the closing sentence — it
  does not earn a slot of its own and it does not disappear.

- **A spec-pointer run that reports "no local filesystem tool" is a model choice, not a missing toolset.** Verify before believing it: core tools (`read_file`, `terminal`, `write_file`, `patch`, `search_files`) ship to every session regardless of `enabled_toolsets`, so a pointer job can always read its spec. The real failure is the agent reaching for `tool_search`/`tool_call` (connector discovery) instead of calling `read_file` on a local path, then reporting the gap as tooling. Proof either way is the run's tool pin: `select tool_names from sessions where id=?` then `select prompt from system_prompts where hash=?` in `~/.hermes/state.db` — it is the exact `tools[]` JSON sent to the provider. Check it before changing any job config, and harden the prompt with "call `read_file` directly, never via tool_search" rather than widening toolsets.
- **Still keep `["connections", "file"]` on spec-pointer jobs.** It costs nothing and documents intent, but it is not what unlocks `read_file` — do not treat a successful read as proof the allowlist is what enabled it.
- **A CDP-scraped list that comes back empty is usually a skeleton, not a fact.** Retry that
  one page once with a longer settle (~7s) before printing "none parsed", or the brief
  states "0 unread" from a page that had not painted. Half-rendered output otherwise passes
  every other check: the account counts and notifications parse fine while the list is blank.
- **`script` is resolved inside `~/.hermes/scripts/` and takes no arguments.** A value with
  args, or an absolute path outside that dir, fails validation — use a wrapper.
- **Script stdout is context, not the delivered brief.** If a collector prints prose that
  reads like a finished brief, the agent re-summarises its own output; print labelled data.
- **Quitting the automation Chrome costs logins — never kill it to "reduce exposure".** `kill -TERM`
  on the `chrome-li` instance is not a graceful quit: Chrome exits without flushing its cookie
  database and the LinkedIn and Instagram sessions are gone (observed: 82 → 36 cookies, both
  digests to `session expired`). An idle-kill watchdog therefore destroys the very sessions it is
  supposed to protect, and re-login needs the user at the keyboard. **`cdp("Browser.close")` is the
  graceful path and it works**: after a sign-in, closing that way kept every cookie (18 LinkedIn,
  10 Instagram) and the headless reader picked the profile up in ~1s. Use it in any script that
  must stop the instance, and keep `pkill` only as a fallback after CDP goes silent.
- **The safe lever on browser cost is tabs, not processes.** Every collector opens its own page
  target and never closes it, so a browser left up for a day accumulates a dozen live pages and
  their renderers — measured: 12 tabs / 18 processes / 2.84 GB became 1 tab / 9 processes /
  1.05 GB after one trim. Close page targets through `http://127.0.0.1:9222/json/close/<id>`
  (no CDP session needed) and call the trim after each collector run in the shared runner, so the
  cost never accumulates; keep one blank tab, and handle `keep=0` explicitly when the request is
  "close every window". Report the before/after `ps` RSS and `/json/list` counts — a memory
  complaint is answered with numbers, not with a settings change.
- **An idle sweep must be headless-only and must never stop the browser.** Run it as a no-agent
  cron every ~10 minutes through a wrapper (a cron `script` takes no arguments); trim only when
  the running instance has `--headless=new` in its command line. A headed window means a human is
  typing credentials into it, and closing that page under their hands is the same class of damage
  as killing the process. Print nothing when there is nothing to do — empty stdout on a no-agent
  job delivers nothing, which is the correct silence for a sweeper.
- **A re-login needs one visible window holding every login page, plus a minute of patience.**
  Close all tabs first so nothing competes for the profile, open a single headed window on the
  first login URL, add the remaining login URLs as tabs in that same window, and close any stray
  sign-in tab for an account that was deliberately signed out (a leftover Google sign-in page on
  a de-Googled profile is an invitation to undo the purge). Then tell the user to leave the window
  open about a minute after the last sign-in: Chrome writes the cookie database to disk with a
  delay, so closing immediately is exactly what loses the session.
- **Chromium is not a security upgrade on macOS.** The cask ships without auto-update, so the
  browser holding the sessions stops being patched, and it is the same Blink engine — a dozen tabs
  cost the same RAM. When asked to switch, answer with both facts and keep Chrome; offer the
  switch only if the goal is a separate browser, not a safer or lighter one.
- **An open `--remote-debugging-port` exposes every live session in that profile — count them
  before proposing hardening.** CDP has no authentication, so any process running as the user
  can drive that browser. Enumerate with `cdp("Network.getAllCookies")` and print only
  `domain → count` (never names or values): the profile behind the collectors routinely holds
  the mail/drive account, the social accounts and a court portal, and "accept the risk" is a
  different decision once the list is on the screen. Loopback is host-wide, not per-user, so a
  second local account (this machine has `teste`) reaches the port too.
  **Check `Default/Login Data` by row count, not by file size** — `select count(*) from logins`
  on a copy: the file exists at 40 KB with zero saved credentials, so "purge the saved passwords"
  is a claim to verify before promising it. Signing the account out is not enough by itself: end
  the session at `accounts.google.com/Logout`, then delete the remaining cookies through
  `cdp("Network.deleteCookies", name=…, domain=…, path=…)` in a loop until a recount shows
  `mail.google.com`, `drive.google.com`, `contacts.google.com`, `myaccount.google.com` and the
  regional `google.com.xx` at zero, and prove the session is really gone by navigating —
  `mail.google.com` must land on `accounts.google.com/v3/signin`. A handful of Google cookies
  (NID, OTZ, GAPS, `APPS_MARKETING_SIGNALS`) and YouTube's `YSC`/`VISITOR_INFO1_LIVE` come back
  on their own; they are analytics, not authentication — say which is which instead of reporting
  a failed purge.
  **YouTube is the trap: it IS the Google session.** `youtube-digest.py` reads
  `/feed/subscriptions` with `credentials:'include'`, so signing the account out kills that feed
  too — never tell the user "nothing in the factory breaks". Say which source dies before doing
  it, and treat the browser's Google dependency as exactly two classes: Gmail/Calendar, which
  already come through the connectors and survive, and YouTube, which does not. Order the fixes
  by cost: sign the highest-value account out first (kills Gmail/Drive/Contacts exposure), retire
  or re-home the source that depended on it, then make Chrome ephemeral per collection, and only
  then consider a profile per source — which multiplies logins to keep alive for the least gain.
- **Two CDP digests must not share the default browser-harness daemon.** A digest that calls
  `new_tab()`/`goto_url()` moves the daemon's "current tab" pointer, so a second digest
  running at the same moment navigates the first one's page and reads the wrong site
  (symptom: LinkedIn text where Jusbrasil was expected). Give every CDP digest its own
  daemon: `env=dict(os.environ, BU_CDP_URL=..., BU_NAME="<source>")`.
- **browser-harness IPC answers time out after 5s**, which is shorter than a heavy page
  load. Inside the harness script, raise it before any navigation by rewriting the
  function defaults (`for f in ("cdp","_runtime_evaluate","_send","js"): ...__defaults__ =
  tuple(90.0 if isinstance(d,float) and d<10 else d ...)`), and open the first page with
  `new_tab()` — a bare `Page.navigate` lands on whatever tab the daemon touched last.
- **A factory file can be rewritten under you mid-task — re-read before every write.** The
  factory is edited from more than one session, so an anchor you read twenty minutes ago may no
  longer exist: a prompt that was inline becomes a one-liner pointing at a spec, `brief_common.py`
  gains two sources, a spec is restructured. Symptom: your diff finds nothing (`no change`) and
  the source you "already wired" is absent from `jobs.json`. Treat that as a refactor, not as a
  failed write — re-read `~/.hermes/cron/jobs.json` / the spec in the same turn, then apply the
  change where the content now lives (usually the spec, not the prompt), and re-verify the
  wiring end to end. Never conclude "it was never wired" from a stale in-conversation copy.
- **Editing a long cron prompt goes through the CLI, not the tool call.** `hermes cron edit
  <job_id> --prompt "$(cat /tmp/prompt.txt)"` (or `subprocess.run([... , "--prompt", text])`
  with a list, no shell) rewrites a multi-paragraph prompt without pasting it through
  `cronjob_manage`. In `~/.hermes/cron/jobs.json` the field is `id`, not `job_id` — a script
  keyed on the wrong name writes nothing and raises `KeyError`.
- **A second CLI process against a stateful collector blocks on its lock** (signal-cli owns
  the account while its daemon runs, and `listAccounts` hangs). Read the account from the
  Hermes settings helpers and talk to the running service instead of spawning a CLI call.
- **"Session expired" is a claim to verify, not a diagnosis.** A login-gated collector failing
  on one tick while the same collector succeeds minutes later was never an expired session —
  it was the browser/CDP endpoint not being up when cron fired, and both print the same
  sentence. Rerun the collector manually before touching credentials, and report the failure
  mode you actually observed. The durable fix is an unauthenticated primary source, not a
  fresher login.
- **A source with a live local store needs no collector.** WhatsApp (and anything else backed by a daemon that writes a SQLite file) is read straight from the bridge DB with `sqlite3.connect("file:...?mode=ro", uri=True)` — read-only never blocks the writer. Print `STORE: last synced message <age>` and say "bridge may be down" past ~6h, so a dead daemon reads as stale data instead of as a quiet day. Skip `@newsletter`/`status@broadcast` chat JIDs and key conversations by chat JID, never by display name. **Resolve the display name through a curated override file first** (`~/.hermes/notes/whatsapp-identities.json`), then the address book (`whatsmeow_contacts.full_name`), then the bridge chat label — the label is last because it goes stale, and reading it first is what turns a sister into a sister-in-law. Print the paired account number once per block (`ACCOUNT: …` from `whatsmeow_device`) so a block can never mix two people's WhatsApp.  Identity file, precedence and the per-profile account map: `references/identity-and-accounts.md`.
- **The WhatsApp store's `timestamp` is `YYYY-MM-DD HH:MM:SS-03:00` — a space, not `T`.** A
  `where timestamp > '…T08:50'` filter compares as text, matches nothing, and reads as a dead
  bridge on a store that is seconds fresh: compare against a space-separated bound and check
  `select max(timestamp)` first. Same class of false negative on a delivery check — a message
  sent to an `@lid` target is written under the account's own `…@s.whatsapp.net` self-chat
  JID, i.e. the same conversation under a different row key, so querying the `@lid` alone
  returns nothing and proves nothing.
- **`HERMES_HOME` leaks out of the shell and re-points every collector.** The digests resolve
  their notes through `os.environ.get("HERMES_HOME") or os.path.expanduser("~/.hermes")`, and
  terminal env persists between calls — so one `export HERMES_HOME=~/.hermes/profiles/<x>` to
  inspect another profile silently makes every later digest read that profile's (empty) notes.
  The output is not an error: `casos-digest.py` prints `CASOS: unavailable — no CNJ numbers
  found in notes/cases.md` and a healthy six-case ledger looks like a broken parser. Scope the
  export to the one command (`HERMES_HOME=… hermes config set …`), `unset` it after, and when a
  collector claims a notes file is empty, echo `$HERMES_HOME` before touching its regex.
- **"No commits" is not "idle".** Check `test -d <path>/.git` before deriving a project status
  from git history: `<project-a>`, `<project-b>` and `jusbrasil-connector` are plain
  trees, so `git log` returns nothing while they take dozens of file writes a week. Measure them
  by file mtime, and state plainly that there is no commit — a tree being worked without
  committing is a different finding from a dead project, and reporting the first as the second
  is a wrong verdict the user will act on. The mirror trap: commits in an upstream repo are
  other people's work; a project whose 50 commits in the window were authored by others did not
  move on the user's behalf.
- **A job's delivered summary is a self-report — verify its load-bearing claims before repeating
  them.** A brief that says "drafted but unsent since <date>" or "no mail to the lawyer in 30
  days" is quoting an inference the job made from a page of data; re-read that exact object
  (`in:drafts`, `in:sent`, the thread) yourself before putting the claim in front of the user as
  fact. The facts that drive an action are the ones worth one extra call.
- **Do not hand-edit `config.yaml`; use `hermes config set`.**
  `save_env_value` in `execute_code`, never through shell redirects.
- **A new channel needs a gateway reload**, which a session cannot perform: finish the
  wiring, then hand the user the restart line and say "configured, one command left"
  instead of promising data in tomorrow's brief.
