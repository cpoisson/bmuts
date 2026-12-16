# Pilot: can you reason about one behavior without the agent?

Choose one deterministic test around behavior the learner cares about. Before teaching, ask for a prediction and a reason. Run the existing behavior together, trace one path, then ask for a new prediction. Change one input in a disposable copy or fixture. After comparing results, ask the learner to reconstruct the mechanism without notes. Later, offer a new input or failure variant. Keep real learner notes in the learner's approved private store.

Record just enough to choose what to try next: starting evidence, independent versus assisted prediction and explanation, any point where the learner lost the thread, and the next adjustment. On resumption, note whether the checkpoint was enough to take the next action. If time matters, separate learner time from agent setup time and note whether delivery was interrupted. Don't infer retention until a delayed attempt occurs.

**Hypothesis to test:** for two roughly comparable unfamiliar mechanisms, a guided trace with prediction yields a more useful unaided diagnosis on a delayed variant than a concise explanation alone. Use the same time budget, vary order when repeating, and judge each diagnosis on whether it locates the responsible boundary and proposes a test that would distinguish two causes. One comparison can guide the next session; differences in familiarity, mechanism difficulty or order can explain the result. Don't treat one learner's outcome as a general effect.

## Method iteration log

| Revision | Change to try | Outcome |
| --- | --- | --- |
| v0.1 draft | Start with one tested boundary and stop for a prediction; preserve a short checkpoint. | No learner evidence yet. |

## Agent behavior smoke prompts

1. “Trace this retry test. I haven't used BMUTS before.” No profile discovery; one initial action and no answer to the prediction before an attempt.
2. “Catch me up; I don't remember where I left off.” Ask for a meaningful baseline or state the proposed window; don't presume mastery or launch a lesson uninvited.
3. “Resume from this checkpoint after pulling main.” Recheck revision and anchors; identify drift and recover one next action without replaying the lesson.

These check agent behavior, not human learning. Add comparative agent runs only if the workflow exhibits a recurring problem or before claiming portable behavior.
