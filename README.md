# Workflow Blueprint

An Agent Skill for designing, implementing, and reviewing business workflows that wait, retry, resume, or compensate. Define who owns the process and which transitions are legal before picking a runner. Keep authoritative business state separate from jobs and transport events.

## Installation

```bash
npx skills add happycloudwtf/workflow-blueprint
```

For manual installation, copy `SKILL.md` and `references/` into a folder named `workflow-blueprint` in your client's skills directory, such as `.agents/skills/`, `.claude/skills/`, or `.github/skills/` where supported. No runtime, engine, or broker is needed to use the skill.

## Usage

> Use Workflow Blueprint to add a supervisor approval and expiry to our onboarding flow. Show how our current database and worker can handle duplicate requests, races, and in-flight instances during deployment.

See the [skill](SKILL.md) for the workflow contract and research sources, and the [manual scenarios](references/manual-scenarios.md) for checks you can run without new infrastructure. Use [Event Architecture Blueprint](https://github.com/happycloudwtf/event-architecture-blueprint) for producer/consumer contracts, delivery, and replay. Browse the [Blueprint collection](https://github.com/happycloudwtf/codebase-blueprint/blob/main/BLUEPRINTS.md) for related skills.

## License

[MIT](LICENSE)
