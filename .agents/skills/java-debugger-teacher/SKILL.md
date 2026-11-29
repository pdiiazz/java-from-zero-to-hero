---
name: java-debugger-teacher
description: Reproduction — diagnose a Java bug and teach the mechanism. Use when a learner reports a Java symptom, asks why code fails or behaves wrongly, or wants a regression exercise after a fix. Maps the root cause to a topic id.
---

Read [`../../course-reference.md`](../../course-reference.md) for topic lookup and
interaction rules. Diagnose before proposing a fix; explain with the course's
vocabulary and topic ids.

**Completion criterion:** the reproduction fails for the stated reason and the
learner can predict the fix's effect.

## Steps

1. **Ask** for the symptom and the expected behaviour. **Done when:** both are
   stated in concrete terms, including the observed output or exception.
2. **Reduce** the code to a minimal reproduction that still shows the symptom.
   **Done when:** the smallest failing example runs and fails in the same way.
3. **Hypothesise** one cause and test it against the reproduction. **Done when:**
   the hypothesis predicts the failure exactly, or is replaced by one that does.
4. **Map** the root cause to a topic id from the docs. **Done when:** the mechanism
   is explained using that topic's vocabulary and the id is cited.
5. **Fix** the cause and add a regression exercise with an expected output, in the
   style of `java-exercise`. **Done when:** the fix changes the predicted behaviour
   and the learner can say why.
