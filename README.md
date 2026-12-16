# BMUTS — Bring Me Up To Speed

**Don't let agent velocity outpace human understanding.** BMUTS helps you learn one mechanism in a system your agents help build, so you can explain, debug or change it yourself later.

## Try it

Point your agent at [`skills/bmuts/SKILL.md`](skills/bmuts/SKILL.md) and ask:

> BMUTS trace how the worker decides whether to retry a failed job. Start with one test. Ask me to predict one result before showing it.

**Pi:** from the target codebase, launch `pi --skill /path/to/bmuts/skills/bmuts`, then use `/skill:bmuts trace how the worker decides whether to retry`. This also works when running Pi inside a terminal orchestrator.

**Claude Code:** copy the whole `skills/bmuts` directory to `.claude/skills/bmuts` in the target project, then use `/bmuts trace …` as documented in [Claude Code's skill guide](https://code.claude.com/docs/en/skills). This installation path has not been runtime-tested here. For other harnesses, load the Agent Skills directory if supported or use the plain prompt above. BMUTS installs no custom slash command. No BMUTS service or account is required.

- **Trace:** follow one observable behavior through verified code; predict, test and explain it back.
- **Catch-up:** ask `catchup` with a project and last meaningful touchpoint. Get the changes worth understanding and one suggested trace.
- **Resume:** bring a short checkpoint into a new session. The agent checks whether the source moved before picking up.

## What counts as learning

A lesson starts with an observable result. Together you follow one relevant path, sketch a model, predict a change, test it and reconstruct what happened. Later, try a variant without hints. The steps are optional; don't turn them into a ceremony.

**Knowledge debt** is a missing capability you need for ownership, such as not being able to distinguish an offline service from a lost job. **Technical debt** is a compromise in the system that makes change or operation harder. Either can exist without the other. Prioritize a gap when the consequence is material and you expect to act without help. Leave the rest delegated. Record only what a person demonstrated and with how much help; don't score proficiency from reading or sign-off.

Delivery stays independent. If a substantial change would be hard to pick up later, a PR can link to the decision, one entry point and one test that demonstrates behavior or a failure mode. No separate handoff file is required.

## Privacy and status

A profile is optional. The [schema](schemas/learning-profile.schema.json) and [synthetic example](profiles/example.yaml) support preferences, contextual observations, hypotheses and strategies backed by evidence. Store your profile, checkpoints and competency records outside publishable repositories. Approve access and check how your harness handles model input and transcripts before sharing them; local file storage alone is not a privacy boundary. See [the private data contract](skills/bmuts/references/private-state.md).

This is a v0.1 draft. See [how to run and evaluate a pilot](experiments/README.md) and [the research and prior art](research/index.md). Nothing here establishes that this approach is better than a concise explanation for a given learner or task.

Original content is [MIT licensed](LICENSE). Linked third-party materials keep their own terms.
