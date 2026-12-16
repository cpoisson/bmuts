# What informs BMUTS v0.1

This is a focused reading list, not a systematic review. None of these sources establishes that BMUTS improves codebase ownership.

## Empirical evidence

- **Retrieval and transfer:** [Pan & Rickard (2018)](https://doi.org/10.1037/bul0000151) synthesized experiments comparing retrieval practice with re-exposure. Transfer improved on average but depended on the task and practice conditions. [Butler (2010)](https://doi.org/10.1037/a0019902) observed delayed transfer from tested prose to new inference questions. Try a delayed variant; don't treat repeating the original answer as transfer.
- **Scaffolding:** [Atkinson, Renkl & Merrill (2003)](https://doi.org/10.1037/0022-0663.95.4.774) found benefits when fading worked steps and prompting learners to explain their principles in probability problems. That is a reason to try fading hints, not evidence that the effect generalizes to debugging.
- **Segmentation:** [Rey et al. (2019)](https://doi.org/10.1007/s10648-018-9456-4) report benefits for meaningful segments in multimedia instruction, at the cost of more learning time. Test short interactive steps against a concise explanation; don't assume that visuals or a hands-on format suit every task.

## Tools and research prototypes

Status checked 2026-12-16. These are design precedents; links only, no third-party content bundled.

- [Microsoft CodeTour](https://github.com/microsoft/codetour) authors and replays file-anchored VS Code walkthroughs. [Initial changelog entry](https://raw.githubusercontent.com/microsoft/codetour/main/CHANGELOG.md): 2020-03-08. [Latest GitHub release](https://api.github.com/repos/microsoft/codetour/releases/latest): v0.0.59, 2023-03-24; [the unarchived repo](https://api.github.com/repos/microsoft/codetour) has a [2025 post-release fix](https://github.com/microsoft/codetour/commit/29955a004445d3fd2ad5df35dd00f9cc0400ba7d). [MIT](https://raw.githubusercontent.com/microsoft/codetour/main/LICENSE.txt); current compatibility and support not established.
- [Claude Code output styles](https://code.claude.com/docs/en/output-styles) document Explanatory insights and a Learning style that pauses implementation for `TODO(human)`. BMUTS instead makes the learning pause opt-in and separate from delivery. Intended product behavior; not a runtime test or a license grant to redistribute Claude Code or its plugins.
- [Storey's Cognitive Tours](https://arxiv.org/abs/2611.08456) (preprint v1, 2026-11-05) connects user intent, decisions, code, tests and open questions through human-curated waypoints. [Original prototype](https://github.com/margaretstorey/cognitive-tours), [MIT](https://raw.githubusercontent.com/margaretstorey/cognitive-tours/main/LICENSE). Strong overlap with BMUTS's motivation. The preprint demonstrates the prototype and proposes evaluation; independent learning effects and maintenance commitment were not established.

## Next questions

Which learners and tasks benefit from guidance rather than a concise handoff? When does the checkpoint save a real context switch? Can learners distinguish evidence from agent inference? Prioritize codebase onboarding, debugging pedagogy and AI-assistance studies after the first pilot narrows the question. Survey other catch-up skills before claiming novelty.
