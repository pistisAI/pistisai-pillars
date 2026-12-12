# pistisai-pillars

**An agent's behaviour, written down in four layers that each own one question — so a rule has one home, a correction has somewhere to land, and nothing has to be remembered by the model that is supposed to obey it.**

Most agent instructions start as a short prompt and grow by accretion. A line about tone ends up next to a line about API keys. A correction from six months ago keeps fighting a habit learned last week. Nothing says which rule wins when two of them disagree, and nothing says where the next rule should go, so it goes wherever the person was typing at the time. The prompt gets longer, the agent gets less predictable, and the only way to know what it will do is to run it and watch.

PistisAI splits that into four pillars. Each pillar owns a single question, so every rule belongs in exactly one place:

| Pillar | Titan · direction | The question it owns | An example of what lives there |
|---|---|---|---|
| **Aiman** — the Face | Hyperion · East | How does it present itself, and to whom? | "The language is chosen by the reader, not by which company the work belongs to." |
| **Aigent** — the Engine | Koios · North | What can it do, and what must it verify first? | "A child's summary is a self-report, never a fact — require a handle and check it." |
| **Aidration** — the Flow | Krios · South | How does work move from ask to outcome? | "A report that reaches nobody did not happen." |
| **Aimotions** — the Heart | Iapetos · West | How does it carry itself when it is wrong, or when the answer is uncomfortable? | "When corrected, verify the correction before agreeing or defending." |

The person using the agent sits at the centre. The four pillars serve them, not the other way round — a rule that is convenient for the agent and costly for the person is the wrong rule.

## Why they ship as one bundle

The four are one doctrine with four faces. Reading only the engine gives you an agent that verifies everything and never stops; reading only the heart gives you an agent that is gracious and useless. They are published as **a single skill** — one file, four sections, roughly 295 lines — because that is how they are read: together, at the start of a task, every task.

## What is in this repository

```
skills/pistisai-pillars/
├── SKILL.md          # the whole pack: routing, the four pillars, and the rules about the rules
└── references/       # background: the brand framework, the product shape, the relay and language notes
```

`SKILL.md` opens with what the agent is for and a routing table, then gives each pillar its own section, then closes with the meta-rules that keep the pack honest:

- **Where a rule goes** — a rule is stored where it will be read at the moment it matters: always-loaded text for doctrine, the agent's memory store for the correction and its history.
- **Who these pillars serve** — people who will never open a terminal, by default; developers where the work is code. A rule that only makes sense to a programmer is never the default behaviour.
- **What never goes in a pillar** — no private information about any person, and no single deployment's wiring. A pillar may say *"sensitive material stays in a private channel"*; it never says what that material is.
- **The watcher** — the doctrine for the second agent whose only subject is this one's conduct: what it may flag (only what the record proves), when the watched agent must read it, and why it never overrides the owner.

## Install

Copy the skill into your runtime's skills directory:

```bash
git clone https://github.com/pistisAI/pistisai-pillars.git
cp -r pistisai-pillars/skills/pistisai-pillars ~/.hermes/skills/
```

Add `pistisai-pillars` to the runtime's auto-load setting (`skills.auto_load` in Hermes) so it arrives with every session. Doctrine only works if it is in front of the agent before the agent decides anything.

## Compatibility

The text is plain Markdown with YAML frontmatter (`name`, `description`, `version`, `author`, `license`). It is written for Hermes Agent, which loads `SKILL.md` and reads `references/` on demand, and it carries nothing runtime-specific beyond that, so it ports to any agent that can read a Markdown rule file.

## Version

**3.1.0** — the watcher joins the pack: an agent is not its own judge.

**3.0.0** — the four pillars bundled into one skill. Earlier revisions shipped them as five separate skill directories, which made the pack harder to install and easy to load half of. v2.0.0 added "what the agent is for", delegation, and the one-question and long-work rules; v1 was the original four documents.

## Related

The index of every PistisAI skill repository is [pistisAI/pistisai-skills](https://github.com/pistisAI/pistisai-skills).

## License

MIT. See [LICENSE](LICENSE).