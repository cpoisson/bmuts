# BMUTS — Bring Me Up To Speed

**Don't let agent velocity outpace human understanding.** BMUTS helps you learn one mechanism in a system your agents help build, so you can explain, debug or change it yourself later.

## Try it

Ask your agent to follow [`skills/bmuts/SKILL.md`](skills/bmuts/SKILL.md), then give it a task:

> Help me understand how this worker decides whether to retry a failed job. Start with one test and ask me to predict the result before showing it.

If your agent supports Agent Skills, load the `skills/bmuts` directory. Otherwise, share the skill instructions in chat along with any relevant code or tests the agent can't access. No special command, BMUTS service, or BMUTS account is required.

- **Trace:** follow one observable behavior through the code, make a prediction, and test it. Ask for a small diagram if it helps.
- **Catch up:** say what you last worked on or reviewed. The agent identifies what changed, what matters, and one behavior worth tracing.
- **Resume:** share your checkpoint in a new session. The agent checks for relevant code changes before picking up where you left off.

## What counts as learning

Remember **it’s OK to slow down.**

Ask to stay on one step, see another example, or pause and pick up later. You set the pace.

Start with one thing you want to do independently. No profile or questionnaire is required. In a first session, make one prediction and end by saying what helped or where you lost the thread.

A lesson starts with an observable result. Together you follow one relevant path, sketch a model, predict a change, test it and reconstruct what happened. Later, try a variant without hints. The steps are optional; don't turn them into a ceremony.

**Knowledge debt** is a missing capability you need for ownership, such as not being able to distinguish an offline service from a lost job. **Technical debt** is a compromise in the system that makes change or operation harder. Either can exist without the other. Prioritize a gap when the consequence is material and you expect to act without help. Leave the rest delegated. Record only what a person demonstrated and with how much help; don't score proficiency from reading or sign-off.

Delivery stays independent. If a substantial change would be hard to pick up later, a PR can link to the decision, one entry point and one test that demonstrates behavior or a failure mode. No separate handoff file is required.

## Privacy and status

A profile is optional. The [schema](schemas/learning-profile.schema.json) and [synthetic example](profiles/example.yaml) support preferences, contextual observations, hypotheses and strategies backed by evidence. Store your profile, checkpoints and competency records outside publishable repositories. Approve access and check how your harness handles model input and transcripts before sharing them; local file storage alone is not a privacy boundary. See [the private data contract](skills/bmuts/references/private-state.md).

This is a v0.1 draft. See [how to run and evaluate a pilot](experiments/README.md) and [the research and prior art](research/index.md). Nothing here establishes that this approach is better than a concise explanation for a given learner or task.

Original content is [MIT licensed](LICENSE). Linked third-party materials keep their own terms.
