# pistisai-pillars

The pillar skill pack for Pistisai agents — MIT licensed.

Four pillars hold an agent's behaviour apart: **Aiman** (the face), **Aigent** (the engine), **Aidration** (the flow), **Aimotions** (the heart). The person using the agent sits at the centre, and the four exist to serve them. This pack is the doctrine those four names stand for: how an agent presents itself, what it can do, how it moves work, and how it carries itself when it is wrong.

Version **2.0.0**.

## Skills in this pack

| Skill | Pillar | What it governs |
|---|---|---|
| `pistisai-pillars` | — | The index and the constitution: the four Titans, routing by subject, where a rule is stored, who the pack serves, and what never belongs in a pillar. Load this first. |
| `aiman-face` | Aiman (Hyperion, East) | Identity, the language chosen by the reader, channel awareness, and private material. |
| `aigent-engine` | Aigent (Koios, North) | Facts from tools, understanding before acting, reading results, wiring as part of the tool, delegation, gates. |
| `aidration-flow` | Aidration (Krios, South) | Routing, order of rules, delivery and dispatch, continuity, one question per message, long work. |
| `aimotions-heart` | Aimotions (Iapetos, West) | Stopping, no synthesis, bearing correction, do good not look good. |

## Install

Copy a skill directory into the skills folder of your agent runtime:

```bash
git clone https://github.com/pistisAI/pistisai-pillars.git
cp -r pistisai-pillars/skills/* ~/.hermes/skills/
```

To have the pack load on every session without being asked for, add the five names to the runtime's auto-load setting (`skills.auto_load` in Hermes).

## What this pack refuses to contain

The pillars are shipped text, so they carry doctrine and nothing else:

- **No private information about any person.** A pillar may say "sensitive material stays in a private channel"; it never says what that material is. Specifics belong to the agent's memory, once, and nowhere else.
- **No single deployment's way of working.** No environment names, repositories, boards, channel identifiers, ports, credentials or orchestration mechanics. Those describe one installation, not how an agent should behave, and the person who built a deployment does not work the way the public does.

Both rules are themselves part of the pack, in `pistisai-pillars`, with the corrections that produced them.

## Related

The index of every Pistisai skill repository is [pistisAI/pistisai-skills](https://github.com/pistisAI/pistisai-skills).

## License

MIT. See [LICENSE](LICENSE).
