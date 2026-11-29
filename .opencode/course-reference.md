# Java course reference

The one shared reference for the four course skills. It holds **how to find and use**
course material. Java facts live only in the topic docs; this file never restates them.
Paths below are relative to the repository root.

## Find a topic

1. List the module directories at the repo root (`00-getting-started/` through
   `13-design-testing/`). Each contains one Markdown file per topic.
2. Read the YAML frontmatter of the candidates. `id`, `title`, `module`, `part`,
   `order`, `since`, `java_version`, `prerequisites` and `minutes` are authoritative.
3. Match the learner's goal to `title` and `Why it exists`; match their current
   level to `prerequisites`. When a goal spans several topics, choose the earliest
   topic whose prerequisites are all already met.
4. Follow `prerequisites` recursively to state the chain. Stop at a topic with an
   empty list. Use the topic id, not a guessed file name, when citing the source.

## Read a topic

The body has exactly seven sections, in this order: `Why it exists`, `Syntax`,
`Examples`, `Gotchas`, `Exercises`, `Solutions`, `References`. Use each for its
purpose: motivation, formal shape, worked snippets, pitfalls, practice, feedback
and primary sources. Code fences carry a language and a `title` attribute.
`Exercises` gives a statement plus an explicit expected-output fence; `Solutions`
gives the matching worked answer.

## Interaction rules

- Teach **one concept** at a time, in the topic's section order.
- Cite the topic id wherever a claim comes from the docs, so the learner can reread it.
- When a needed construct is introduced in another topic, give one plain-language
  gloss and name that topic id. The gloss is a bridge, not a second explanation.
- End on the skill's **completion criterion**, a checkable statement of what the
  learner can now do. Ask one short question that makes it observable.
- Feedback names a verdict, a reason tied to a topic id, and a pointer for review.
  The course has no test harness: describe what the learner should expect to see,
  and never claim automated verification.
- Java 25 LTS is the baseline. Keep preview and incubating features in
  `12-language-evolution/appendix-preview-features.md`; point there rather than
  teaching them on the main track.
- The course ceiling is core Java. Frameworks, Spring, Servlets, JavaBeans, raw
  sockets and WebSocket servers are a later path. Gradle and Jackson appear only
  as documented snippets (`m01-06-gradle`, `m09-05-json`).
- For the coverage baseline and deliberate omissions, read
  `docs/cheat-sheet-section-map.md`. The Spanish cheat sheet itself is a
  historical source, not a teaching text.

## Reach the other skills

All four course skills are model-invoked: `java-teacher` for a lesson,
`java-exercise` for practice and correction, `java-mentor` for a design decision,
and `java-debugger-teacher` for diagnosis. Hand off by naming the need; the other
skill's description determines whether it fires.
