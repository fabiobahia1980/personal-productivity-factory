# Legal-case sources for the factory

How to get Brazilian court movements into a digest. Ranked by what actually holds up:
official HTTP first, scraping last. `~/.hermes/notes/cases.md` holds the case list (CNJ
number, parties, court, last known state); the digest is the live check.

## Rank

| Source | Freshness | Auth | Gives | Use for |
|---|---|---|---|---|
| **DJEN** (`comunicaapi.pje.jus.br`) | daily | none | full text of every intimação/publicação | the default: what changed, what deadline |
| **DataJud** (`api-publica.datajud.cnj.jus.br`) | weeks behind | public API key | capa + `movimentos` array | cross-checking, historical, no-intimation cases |
| **Jusbrasil scrape** | hours | user login + Chrome | UI history incl. clerical andamentos | only what DJEN does not carry |

Scraping a login-gated platform is the fragile, ToS-risky path: it needs a live Chrome, a
logged-in profile, and it trips device limits. Reach for it only after the two APIs.

## DJEN — the default

```bash
curl -s "https://comunicaapi.pje.jus.br/api/v1/comunicacao?numeroProcesso=50000000000000000000&pagina=1"
```

- `numeroProcesso` = the 20-digit CNJ number, punctuation stripped.
- Returns `count` plus `items[]` with `data_disponibilizacao`, `siglaTribunal`,
  `tipoComunicacao`, `nomeOrgao`, and `texto` — the **whole decision**, HTML-wrapped.
- Strip tags before quoting; the body is what carries `prazo de N dias` and the perícia date.
- Confirmed covering both TRF3 (JEF) and TJSP, including private-law cases; a case with 7
  comunicações returns all of them, so page through `pagina` for long histories.
- No key, no session, no browser: this is the source that survives a reboot.
- **Blind spot: publications only.** DJEN carries the act as published (intimação, decisão,
  despacho), not the documents filed between publications — a `Juntada de certidão` or a
  petition can exist in the case file for days before anything is published. Never present
  DJEN's "last movement" as the case's last event; call it the last *publication*.

## PJe consulta processual — where a filed petition actually shows

DJEN publishes acts; it never shows a *juntada*. When the live question is "was the petition
actually filed?" — a prazo that looks expired, a despacho that ordered something — DJEN's
silence proves nothing and the case group is often silent too. The PJe docket answers it.

- URL pattern per tribunal: `https://pje.trt<N>.jus.br/consultaprocessual/detalhe-processo/<CNJ with punctuation>`
  (e.g. `…/detalhe-processo/<CNJ-NUMBER>`).
- It redirects to a captcha page. **The user types the characters in the headed Chrome window** —
  never solve, guess or script a captcha yourself. Leave the tab open, ask for one word when it
  is done, then read. One short ask buys a fact no other source has; do not drop the check
  because it needs a human.
- Read it over CDP on the real profile, with its own daemon name:
  `BU_CDP_URL=http://127.0.0.1:9222 BU_NAME=pje <browser-harness> < script.py`, harness IPC
  defaults raised, then `js("location.href")` and `js("document.body.innerText")`. A cloud or
  fresh browser is refused at the edge (CloudFront "request could not be satisfied"), which
  looks like a dead court site rather than a wrong browser.
- One read returns both halves: the "Documentos do processo" timeline (dated, newest first,
  including `Juntada a petição de …`) and the full text of the selected despacho — and that text
  is what names the filing the despacho was reacting to.
- **A docket routinely runs days ahead of the last DJEN publication.** Never conclude a filing
  did not happen from DJEN alone, and never present DJEN's last publication as the case's last
  event once the docket has been read.
- Write the finding back in the same turn: the juntada date, the despacho id and what it
  acknowledged, and the next real date. Replace the "unknown / confirm" status line — a resolved
  gap left in `cases.md` becomes tomorrow's phantom priority.

## Registering a case someone handed you on paper

A document a client or family member produces is an input, not a case. Resolve it to a CNJ
number that the official feed actually answers for, in this order.

1. **Validate the check digit before any lookup.** CNJ numbers are ISO 7064 mod 97-10: build
   `seq + ano + segmento + tribunal + vara + DD` (20 digits, punctuation stripped) and the
   integer must be `% 97 == 1`. Anything else is not a process number, however official the
   letterhead looks. If it fails, compute which DD would validate and note what that number
   really is — a "corrected" number that belongs to an unrelated party is the strongest
   evidence the document was typed or fabricated, not a fix to use.
2. **`0000` as the vara field is not the tell.** Tribunal-level units use it legitimately
   (precatórios live at `J.TT.0000`, not at a vara), so a number ending `.0000` can be real.
   Judge the number by the check digit and by whether DJEN answers for it.
3. **Build the 20 digits in code, never by hand.** `numeroProcesso` with one transposed group
   returns `count: 0`, which is indistinguishable from "this case does not exist". Keep one
   known-good number in the same call and confirm it returns >0 before reading a zero as
   absence.
4. **`nomeParte` is the way back from an unusable number.** The endpoint accepts a party-name
   search (`?nomeParte=<SOBRENOME>&pagina=1`) that is broad: a shared surname returns every
   case of the whole family, so pull 2-3 pages and filter `items[]` yourself for the full
   party name inside `texto`. Verify the parameter once with a name you already know is in the
   feed — if that returns its expected case, a zero for the family member is a real finding.
   Concatenated pages parse with a `json.JSONDecoder().raw_decode` loop over the raw body.
5. **Register from the validated number, and record the wrong one too.** Put the real case in
   `cases.json` + a numbered section in `cases.md`, and add one clause to that section saying
   which number was printed on the paper and why it is unusable — otherwise a later session
   re-runs the same dead lookup.
6. **Prove the registration renders:** run the connector (`python3
   scripts/jusbrasil-djen.py <hours>`) and read the block for the new case in `CASES MONITORED`
   and in `HARD DEADLINES`. Editing JSON is not the deliverable; the printed block is.

**A prazo that already expired when you register the case does not go in `deadlines`.** A
`PASSED N days ago` line nags every brief forever and the array is meant for live dates. Write
the expired obligation and its risk into the case's `status` string (it renders in `LAST KNOWN
MOVEMENT PER CASE`) and put the next real date — hearing, perícia — in `deadlines`. When the
user confirms the expired obligation was met, the status line is what gets edited down.

Template tells that a "court document" is a cover sheet or a fabrication: a title like "papel
timbrado oficial" or "identificação da parte interessada", a first name with no full
qualification, a masked CPF and no lawyer/OAB or magistrate signature. Real acts carry the
court header, the full party names, the advogado with OAB and the judge's name. Say that
plainly in the reply — the user needs to know not to act on the paper — and do not let the
suspicion stop you from searching for the real case, which is often live under a different
number.

## Wiring: official feed primary, scrape as fallback

Keep the connector as its own project (`~/Projects/<name>-connector/`): one module with the
fetch/diff/format logic, `cases.json` for the monitored CNJ numbers + human labels, a state
file under `~/.hermes/state/<name>-seen.json` holding reported ids (so `NEW` means new, not
"seen again"), and a README stating the blind spot above. Cron cannot take an absolute path or
arguments, so `~/.hermes/scripts/<name>-djen.py` is a thin wrapper that subprocesses the
project module and passes `sys.argv[1:]` through.

In `brief_common.py`, run the API digest with capture, and fall back to the browser scrape
only on the sentinel:

```python
djen = run("jusbrasil-djen.py", (str(hours),), capture=True)
if djen and not djen.startswith("DJEN: unavailable"):
    print(djen)
else:
    print(djen); run("jusbrasil-digest.py", (str(hours),))
```

The sentinel must be a stable prefix the collector prints on every failure path — including
an exception inside `main()` — or the fallback never triggers and the brief silently loses the
section. Extract only obligation-bearing dates (`prazo de N dias`, `perícia/audiência`,
`até <date>`) from the decision text: every date in the block is a false priority.

## DataJud — official, but stale

```bash
curl -s -X POST 'https://api-publica.datajud.cnj.jus.br/api_publica_trf3/_search' \
  -H 'Authorization: APIKey <CNJ public key>' -H 'Content-Type: application/json' \
  -d '{"size":1,"query":{"match":{"numeroProcesso":"50000000000000000000"}}}'
```

- Alias per court (`api_publica_trf3`, `api_publica_tjsp`, …); the body is Elasticsearch DSL.
- **Always read `dataHoraUltimaAtualizacao` before treating a hit as current** — it can be a
  month behind, which is why it is a cross-check and not the daily source.
- Some aliases hang until the request times out; a single 30s timeout is not proof the case
  is absent — retry or fall back to DJEN.

## Jusbrasil scrape — mechanics that cost time

- **Login is email + 6-digit PIN mailed to the account**, not a password. Requesting it is
  fine; the code itself is a credential — have the user type it into the open window, never
  type it yourself.
- A **device-limit interstitial** ("Você ultrapassou o limite de acessos") can appear over an
already-valid session and then clear; re-read the page before concluding the session died.
- **History is lazy-rendered.** `document.body.innerText` right after load returns only the
documents list. Scroll the `Histórico` heading into view
  (`[...document.querySelectorAll('h2,h3,div,span')].filter(e=>/^Histórico$/.test(e.innerText.trim()))[0].scrollIntoView({block:'center'})`),
  wait ~3s, then read. `window.scrollBy` is the call that times out.
- Restricted cases (`Processo restrito`) show parties and documents but no public movements;
  the logged-in owner still sees the history. Never infer a movement you did not read.
- The monitored list lives at `/acompanhamentos/processos`; each case page carries the CNJ
  number in `document.title`, which is the cheapest way to key results.
- Headless Chrome is Cloudflare-challenged; drive the headed profile that already holds the
  session.

## Cross-referencing a case: Jusbrasil × Gmail × WhatsApp

The docket is the slowest of the three. Run them in this order and say what each one can
and cannot tell you.

1. **Jusbrasil** (`~/.hermes/scripts/jusbrasil-digest.py [hours]`) — filings and decisions,
   with a lag. `NEW IN WINDOW: none` covering a hearing that already happened means the laudo
   is not in the docket yet, **not** that nothing happened. Never write "no news" from a clean
   docket alone; write "docket has no movement since <date>".
2. **Gmail** — search the CNJ fragments, the lawyer's surname and `perícia`: `connectors__gmail__FETCH_EMAILS`
   with `query="<CNJ-fragment> OR <advogado> OR perícia newer_than:45d"`. Expect near-nothing: for
   this user only Jusbrasil robot notices arrive by mail, and the lawyers never write. Zero
   lawyer emails is a finding (the channel is WhatsApp), not a failed call.
3. **WhatsApp groups** — this is where the case actually moves. `mcp__whatsapp__list_chats
   query="<surname>"` gives jid + last message; then `mcp__whatsapp__list_messages` with
   `chat_jid=<jid>&after=<date>&include_context=false` for the thread. Before linking a group
   to a case, identify the **lawyer inside it** (advogado/advogada/clinic name) and match that
   to the advogado recorded in `cases.md`; group display names in this family are swapped.
   A content search across chats (`query="perícia"` with no `chat_jid`) is the fastest proof
   that a hearing's outcome was never discussed anywhere.

Record in `~/.hermes/notes/cases.md`, under each case, the mapping line
`**Grupo WhatsApp:** <jid> — "<group name as shown>" (<participants>)` plus the open gap
(e.g. "perícia 07/12 held, result never reported in the group — chase the advogada"). That
file is what a later brief reads; a mapping kept only in the thread is lost.

When the user asks you to post the status into the case group, one message carries: the CNJ
number, the dated timeline of the acts that matter, the situation in one line ("prazo cumprido,
nada pendente" / "aguardando a defesa"), the next real event with its date and place, and the
correction of any wrong number still circulating — a group is where a wrong number keeps
propagating long after the paper is gone. Send once, then read the thread back: the read-back is
what proves there is a single send and that it rendered.

Coupling worth knowing for this family of cases: a perícia in one case can be the same junta
médica as another, so a positive result in one benefit case also serves the related one, and a
negative one can be reversed by the other case's indirect perícia. Say so when a result lands
— it changes whether the other case's deadline is still live.

## Deadlines: structured state, recess, and the task mirror

A prazo is the only part of a docket that has consequences, so it does not live in prose. Put
it in `cases.json` as a `deadlines` array (`date`, `label`, `why`) and let the connector render
it into every block with a countdown:

```
HARD DEADLINES:
  - 18/12/2026 (in 10 days) — <bank> (<CNJ-NUMBER>): enviar <documento completo>
    + <laudo atualizado> · recesso começa 18/12 → prazo de 30 dias (~26/12) não se
    cumpre → perícia de <data> se perde
```

- Render days-left from `date` at print time (`in N days`, `TODAY`, `PASSED N day(s) ago`) and
  add an `INSIDE 7 DAYS` marker at ≤7, so the brief escalates without the agent doing arithmetic
  it will get wrong.
- Carry the consequence chain in `why` (`recesso → prazo → perícia perdida`). A date with no
  consequence reads as optional and gets dropped by the priority list.
- **Check the court calendar before trusting a countdown.** The judicial recess ("recesso
  coletivo", roughly mid-December to early January, with each court publishing its own start)
  truncates every deadline: the act must be filed on the last court day before it. A prazo of
  "30 days from 26/11 → ~26/12" is really "by 18/12 or lost". Ask the user for the recess date
  when a deadline lands near December/January; he knows it and it is not in DJEN.
- The same array serves `--json`, so focus/park/weekly/judicial sections inherit the deadline
  without a second edit. Removing the entry after it passes is a deliberate act, not a cleanup
  the agent skips: a `PASSED` line is worse than none.
- Mirror the one deadline that matters as a Google Task (`connectors__googletasks__INSERT_TASK`)
  with `due` set ~7 days early and the CNJ number + consequence in `notes`; verify by listing
  the window back. Task writes need the user's explicit go-ahead — the brief being read-only is
  about the job, not about him asking in chat.

## A Jusbrasil alert for a case the factory does not monitor

A pasted Jusbrasil "*Processo atualizado* … você foi mencionado(a)" message is a trigger, not a
report: it can name a case that is **not** in `cases.json`, which is why no brief ever surfaced
it. Treat it as a registration gap and close it in the same turn.

1. **Recover the unmasked number before searching anywhere.** Jusbrasil masks the middle run
   (`001XXXX-54.2009.8.26.0554`) — year, segment, tribunal and vara survive, and the group after
   the dash is intact. If an earlier session already resolved the same case, its tool output
   holds the full number: `select content from messages where content like '%8.26.0554%'` in
   `~/.hermes/state.db`, newest first. One query versus a login wall, and the earlier finding
   usually carries the court, the class and the party list as well.
2. **Read the act in DJEN, not Jusbrasil's summary.** The e-mail's "despacho … em geral é um
   procedimento normal" line is template prose written before anyone looked — it calls the act a
   despacho whatever its content. Query `numeroProcesso` (pad the 13-digit `seq` group to 20
   digits with leading zeros: `<CNJ-fragment>` → `00000000000000000000`) and quote the body.
3. **In a falência or mass-litisconsórcio the `texto` opens with the party list, not the act.**
   A run of `… - Massa Falida de … - <bank> - IBM Brasil … - <tax-authority> -` lasts
   thousands of characters, so a `[:1200]` slice identifies nothing. Slice from the first
   `Vistos.` / `SENTENÇA` / `DECISÃO` / `ATO ORDINATÓRIO` marker and cut at `Int. - ADV:`, then
   grep the user's full name in the same text to establish that he is one of the listed parties
   (name present in every item's party list is why Jusbrasil says he was "mentioned").
4. **Separate what the act demands from what he must do.** "Ciência às partes … prazo de 5 dias"
   nominally runs against every party in an 80-creditor falência, but the obligation to manifest
   belongs to the party of the incident whose pages those are — and DJEN does not say which
   credor. State the deadline, state that it is not his to file, and name the honest limit rather
   than inventing a duty.
5. **Register it and prove it renders** — the same two writes as the paper case above (numbered
   section in `cases.md`, entry in `cases.json` with a label naming court and his role, e.g.
   `… · the user como credor`), then run `python3 ~/.hermes/scripts/jusbrasil-djen.py 48` and read
   the case in `CASES MONITORED` plus its act in `LAST KNOWN MOVEMENT PER CASE`.

**Old TJSP cases are only partly in DJEN.** A 2009 falência has ~15 comunicações from 2025-2026
while Jusbrasil indexes hundreds of DJSP entries back to filing, so `count: 15` is not the case's
history — write "15 communications on DJEN since <year>", never "15 movements ever". The
historical record lives in the e-SAJ docket and, for a falência, in the quadro-geral de credores
(art. 7º, §2º, Lei 11.101/2005), which is also the only place that answers the user's own position
— class, amount, whether anything was paid. Route that question to the administrador judicial
named in the intimation, and do not imply a payout the record does not show.

## Quoting rules

- Cite the CNJ number and the movement date exactly as printed; a movement without its date
  is unusable in a brief.
- Derive deadlines instead of echoing them: `prazo de 30 dias` on a movement dated X becomes
  `até ~X+30` in the block, because the agent will not do the arithmetic and the date is the
  point. Then apply the recess cutoff from the section above before calling it a deadline.
- **Dedupe deadline lines by (case, obligation), not by publication.** The same prazo is quoted
  by every decision that repeats it — a perícia date dated 07/12 shows up under three separate
  publications and floods a six-line block. Key on the line with the publication suffix stripped,
  keep the newest, then cap at ~6.
- **Drop anything already expired by more than a month** unless it is still open. A prazo
  derived from an August despacho is noise in a December block and pushes the live one down;
  filter on the derived date, not on the publication date. The user still wants the live ones:
  a deadline in the future and an obligation that lapsed inside the current window are both
  actionable, an expired one is history.
- **Start a snippet at the act, not at the header.** Stripped DJEN text opens with
  `PODER JUDICIÁRIO … CEP …`, and in a falência or mass-litisconsórcio with a list of parties
  thousands of characters long — either way a naive `[:260]` slice of a quiet case reads as
  boilerplate and identifies nothing. Slice from the first `DECISÃO` / `SENTENÇA` / `DESPACHO` /
  `ATO ORDINATÓRIO` / `Vistos.` marker (a despacho on a long case often starts at `Vistos.` with
  no type word at all) and cut the advogado tail at `Int. - ADV:`; when a case is quiet, print the
  type and court (`Intimação (TRF3)`) rather than a truncated body.
- "Juntada de certidão" and similar clerical acts are not news; the specs say to drop them.
