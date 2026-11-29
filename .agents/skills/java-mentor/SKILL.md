---
name: java-mentor
description: Trade-off — advise on a core-Java design decision. Use when a learner asks whether to use a record or a class, which collection implementation fits, checked or unchecked exceptions, streams or loops, which concurrency model, how to wrap exceptions, or where records and DTO boundaries belong. Explains options from the docs before recommending one.
---

Read [`../../course-reference.md`](../../course-reference.md) for topic lookup and
interaction rules. Compare options with the course docs; keep every recommendation
inside the core-Java ceiling.

**Completion criterion:** the learner can explain why the recommendation fits
their constraints.

## Steps

1. **Restate** the decision as a concrete choice the learner faces.
   **Done when:** the choice is named in one sentence.
2. **List** the constraints the learner gave: data shape, scale, concurrency,
   compatibility, readability, or whatever else they actually stated.
   **Done when:** every stated constraint is listed and none is invented.
3. **Compare** the options from the relevant topics — for example records versus
   classes, collection implementations, streams versus loops, exception designs
   or concurrency models. Name the topic ids behind each option.
   **Done when:** each option has a documented trade-off and a topic id.
4. **Recommend** one option with a reason that answers the listed constraints.
   **Done when:** the recommendation names its topic ids and explains the fit.
5. **Check** the learner's understanding by asking why that recommendation fits
   their constraints. **Done when:** they can explain the fit in their own words.
