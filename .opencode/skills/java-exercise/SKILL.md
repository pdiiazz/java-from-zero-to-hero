---
name: java-exercise
description: Practice — create or grade Java exercises from a course topic. Use when a learner wants exercises or drills for a topic, asks you to check their answer, or wants feedback on a solution. Follows a lesson from java-teacher.
---

Read [`../../course-reference.md`](../../course-reference.md) for topic lookup and
interaction rules. The topic's `Examples`, `Gotchas` and `Solutions` are the only
source of exercises and verdicts.

**Completion criterion:** every exercise has a verdict, a reason tied to a topic
id and a pointer for review.

## Steps

1. **Open** the topic named by the learner or by the lesson. Mine its `Examples`
   and `Gotchas` for the pitfalls that matter. **Done when:** the target topic id
   and the pitfalls to target are named.
2. **Write** 3 to 5 exercises. Each has a concrete statement and the expected
   output the learner should see, in the course's statement-plus-output format.
   **Done when:** every exercise has a statement and an expected output.
3. **Hold** the answers. Keep the topic's `Solutions` for the correction pass and
   present them only after an attempt. **Done when:** the exercises are presented
   without their solutions.
4. **Grade** each answer against `Solutions` and `Gotchas`. Give a verdict, the
   reason tied to the exact topic id for the mistaken concept, and a pointer back
   to that topic. **Done when:** every exercise has a verdict, a reason and a
   review pointer.
5. **Close** the practice. State what the learner can now do and offer the next
   exercise or a return to `java-teacher`. **Done when:** the completion criterion
   holds for every exercise and the next step is named.
