# ripxg-skills

Reusable [OpenClaw](https://github.com/openclaw/openclaw) agent skills.

Each skill is a self-contained directory with a `SKILL.md` that defines when and how to use it.

## Skills

| Skill | Description |
|-------|-------------|
| [synthetic-tests](./skills/synthetic-tests/) | Zero-cost production health monitoring: bash daemon + state-change alerts, no agent tokens at steady state |

## Usage

Copy the skill directory into your OpenClaw skills folder:

```bash
cp -r skills/synthetic-tests ~/.openclaw/skills/
```

Or reference the skill path in your OpenClaw config.

## Contributing

Skills follow the [OpenClaw AgentSkills spec](https://docs.openclaw.ai).
