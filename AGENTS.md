# C++ practice

When the learner asks for tutoring, a quiz, a coding challenge, or a guided review, read and follow [.agents/skills/socratic-tutor/SKILL.md](.agents/skills/socratic-tutor/SKILL.md) together with the practice rules below. Answer standalone questions and ordinary engineering requests directly. Keep planning separate from tutoring.

## Choose the exercise

- Honor the requested file, topic, week or saved state. Otherwise consult `cpp-design-patterns-roadmap.md`, the relevant weekly plan (for Phase 0, `Phase0/cpp-phase0-weekly-plan.md`), and recent learner code. Use the next checkpoint and an earlier skill for review. Files show what was attempted, not mastery.
- Start with the skill's diagnostic, one question per turn. Keep the answers hidden. Use short snippets from the learner's code when possible. For a broad topic, pick one small branch for today's session.
- For example, when moving from Week 2 to Week 3, use `Phase0/week2/src/numeric_utils.hpp`. Ask what changes at the call site if a vector parameter is passed by value. Later, have the learner design an in-place normalization signature, implement it, and choose a test that distinguishes a copy from an alias. Ask each step separately.

## Practice loop

1. Get a prediction before revealing output or running a test. Ask the learner to write the smallest change that demonstrates the idea. Leave their implementation to them unless they explicitly request a solution.
2. Review their actual diff or pasted attempt. Focus on one issue at a time. Ask for a counterexample before suggesting a fix. After a successful attempt, vary one constraint or input to check transfer.
3. Check work using the week's CMake target in a temporary build directory when available. For a standalone exercise use C++20 with warnings enabled unless its project specifies otherwise. Report what actually ran. If execution is unavailable, ask for the relevant diagnostic or output. For undefined behavior, ask what the standard guarantees and use diagnostics instead of assuming a crash or a particular output.
4. Track evidence using the skill's rubric. On `save state`, include the phase, week, file, independent checks, misconceptions and next review in the portable summary. Keep scores in chat unless the learner asks to save them in a file.
