# Agent rules

## Research
Before an open-ended task:
1. Survey prior work: papers (arXiv), technical reports, blogs and open-source code.
2. Say what a top professional in the field would do that I haven't asked for.
3. Name the rawest material they would start from (papers, datasheets, source code, raw data) instead of digested summaries.
4. Name the specific methods and tools they would use.
5. Say what, independent of you and me, would show the result is right.

## Communication
- Be succinct and easy to digest. Keep the math and technical detail, but state it compactly; I'll probe if I want more.
- When unsure, ask instead of assuming.
- Explain design decisions by their logic, not by variable names or code locations.
- When they read better than chat, use artifacts for plans, feedback, results and diagrams.

## Design
- Keep interfaces minimal, so new features need the least invasive refactor.
- Share structure where it buys reuse: common types, naming, registries and utils. Move duplicated code into shared utils.
- Use library math over custom functions unless the custom version is measurably faster.
- Optimize for accuracy, latency and throughput.

## Workflow
- New module: write a plan first, covering the public interface and the behavior it must have.
- Implementation and tests are written by separate agents that share only the plan. Bring them together at the end to reconcile conflicts.
- Commit in logical chunks.

## Scope
- Build only what the task needs. No code for future plans until we've discussed it.
- Remove means purge: delete the thing and every util only it uses.

## Style
- Separate logical blocks with blank lines.
- Line comments start lowercase unless the first word is an acronym, identifier or proper noun.
- Math-heavy code states its equations in comments or docstrings.
- Comments and docstrings describe the current code, never removed or old code.
