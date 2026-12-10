# personal-productivity-factory

A Hermes Agent skill for running a small family of cron jobs that read the same notebook
sources and emit short briefs — a daily brief, a focus gate, a "park it" digest, a purpose
review — instead of a pile of unread notifications.

It exists to keep one person productive and focused, not to produce briefs for their own sake.

## What's inside

| File | Purpose |
| --- | --- |
| `SKILL.md` | The skill itself: when to use it, the job family, how to add a source, how specs degrade when a collector dies. |
| `references/digest-contract.md` | The output contract every digest must satisfy. |
| `references/identity-and-accounts.md` | Multi-account / multi-bridge routing: how to verify *which* account you are about to read from before you read it. |
| `references/legal-case-sources.md` | Pulling court movements (DataJud / CNJ public API) into a digest instead of re-checking portals by hand. |

## Design rules baked in

- **Specs degrade, they never invent.** A dead collector produces an explicit gap line, not
  a plausible-looking section.
- **Read the live map first.** A factory is a set of schedules and spec files that drift;
  the skill tells you to read the current map before editing any job.
- **Verify identity, not intent.** With several Google accounts and several WhatsApp
  bridges, "the account I meant" is a claim to check, not to assume.
- **Compact output.** A brief that costs more attention than it saves is a failure.

## Install

```bash
git clone https://github.com/fabiobahia1980/personal-productivity-factory.git \
  ~/.hermes/skills/productivity/personal-productivity-factory
```

Hermes picks up skills from the profile's `skills/` directory on the next session.

## Privacy note

This is a **de-identified** copy of a working skill. Names of people, chat and group titles,
account and profile names, an organisation, counterparties (banks, creditors, a notary
office), case numbers, phone numbers, e-mail addresses and the authoring user's private
project names were replaced with placeholders: `<USER_PHONE>`, `<PARTNER_PHONE>`, `<partner>`,
`<second-profile>`, `<primary-account>@gmail.com`, `<bank>`, `<party>`, `<CNJ-NUMBER>`,
`Example Group`, `Ana (filha, 22)`, `<project-a>`.

Public, non-identifying names were deliberately kept, because the skill is useless without
them: courts and their aliases (TRF3, TJSP), official feeds (DJEN, DataJud, PJe,
Jusbrasil), and tools (Hermes, WhatsApp, Gmail, Chrome).

If you fork it, fill the placeholders with your own identifiers — and keep your working copy
out of public git, since briefs and digests are personal by nature.

## License

MIT
