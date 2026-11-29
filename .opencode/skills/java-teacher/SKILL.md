---
name: java-teacher
description: Lesson — teach a core-Java topic from the course docs. Use when a learner asks to learn a Java concept, wants the next topic for a stated goal, or needs a lesson pitched at their current level. Hands off practice to java-exercise.
---

Read [`../../course-reference.md`](../../course-reference.md) for topic lookup and
interaction rules. Java facts come from topic docs only; this skill carries the
lesson steps.

**Completion criterion:** the learner can state the concept and one gotcha in
their own words.

## Steps

1. **Place** the learner. Take a goal or topic id plus their current level, then
   name the target topic id. **Done when:** the target id and the learner's
   starting point are both stated.
2. **Chain** the prerequisites. Read each topic's `prerequisites` recursively and
   order them from first to last. **Done when:** the prerequisite chain is written
   as topic ids ending at the target.
3. **Teach** the lesson. Walk `Why it exists`, `Syntax`, `Examples` and `Gotchas`
   in that order, one concept at a time, using the topic's own snippets and
   bridging unfamiliar constructs with a gloss and their topic id. **Done when:**
   the concept, its syntax, one worked example and one gotcha have been presented
   with the source topic id cited.
4. **Question** once. Ask one short question whose answer requires the concept
   and a gotcha, not a memorised phrase. **Done when:** the learner has answered
   in their own words.
5. **Stop** on the completion criterion. Name the next step, including practice
   with `java-exercise` when the learner wants it. **Done when:** the criterion is
   met and the next step is named.
