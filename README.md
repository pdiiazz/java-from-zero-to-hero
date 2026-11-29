<p align="center">
  <img src="docs/assets/java.png" alt="Java logo" width="180">
</p>

<h1 align="center">Java from Zero to Hero</h1>

<p align="center">A free, organized core-Java learning path — structured for humans and AI agents.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java%2025%20LTS-007396" alt="Java 25 LTS">
  <img src="https://img.shields.io/badge/Core%20Java-007396" alt="Core Java">
  <img src="https://img.shields.io/badge/MIT%20license-green" alt="MIT license">
</p>

<p align="center">
  <a href="#the-course"><strong>Browse the curriculum &rarr;</strong></a><br>
</p>

## The course

The modules below follow a path from the platform and language basics to collections, concurrency, and design — open a folder to work through its topics.

| # | Module | Folder | Topics |
| - | ------ | ------ | ------ |
| 00 | M00 Getting started | [00-getting-started/](00-getting-started/) | 1 |
| 01 | M01 The platform | [01-the-platform/](01-the-platform/) | 6 |
| 02 | M02 Language fundamentals | [02-language-fundamentals/](02-language-fundamentals/) | 7 |
| 03 | M03 Text, numbers and time | [03-text-numbers-time/](03-text-numbers-time/) | 5 |
| 04 | M04 Object-oriented programming | [04-oop/](04-oop/) | 13 |
| 05 | M05 Type system | [05-type-system/](05-type-system/) | 5 |
| 06 | M06 Collections | [06-collections/](06-collections/) | 5 |
| 07 | M07 Functional Java | [07-functional-java/](07-functional-java/) | 4 |
| 08 | M08 Errors and resources | [08-errors-and-resources/](08-errors-and-resources/) | 2 |
| 09 | M09 I/O and files | [09-io-and-files/](09-io-and-files/) | 6 |
| 10 | M10 Data access with JDBC | [10-data-access-jdbc/](10-data-access-jdbc/) | 1 |
| 11 | M11 Concurrency | [11-concurrency/](11-concurrency/) | 6 |
| 12 | M12 Language evolution | [12-language-evolution/](12-language-evolution/) | 1 + appendix |
| 13 | M13 Design, testing and diagnostics | [13-design-testing/](13-design-testing/) | 4 |

## How to use this repo

```bash
git clone https://github.com/pdiiazz/java-from-zero-to-hero
cd java-from-zero-to-hero
java -version
```

The course expects JDK 25. There is no build project: read a topic, run its
snippets with `javac`, `java` or `jshell`, and work through the exercises. Start
with [m00-01-run-java](00-getting-started/m00-01-run-java.md), then follow the
`prerequisites` in each topic's frontmatter to choose what to read next.

### Using the AI skills

Invoke a skill by name in your coding agent; it reads the matching `SKILL.md`
in `.agents/skills/java-*/`:

- `/java-teacher teach me m04-05-inheritance-super` — a lesson from the course docs.
- `/java-exercise practice m06-03-comparable-comparator` — exercises and feedback.
- `/java-debugger-teacher why does this fail?` with a snippet — a diagnosis mapped to a topic id.

See [For AI agents and contributors](#for-ai-agents-and-contributors) for the
full skill list.


## Why this course

- **Core Java only** — the language and standard library, with no frameworks.
- **Java 25 LTS** — aligned with the current long-term support release.
- **A fixed topic structure** — every topic uses the same sections, with exercises and expected output.
- **Agent-friendly by design** — stable topic IDs and frontmatter make the material easy for AI agents to navigate.

## For AI agents and contributors

Four course skills live in `.agents/skills/java-*`: they teach, drill, advise on
and debug the topics in this repo.

- [java-teacher](.agents/skills/java-teacher/SKILL.md) — **Lesson**: teach a core-Java topic from the course docs; use when learning a concept.
- [java-exercise](.agents/skills/java-exercise/SKILL.md) — **Practice**: create or grade exercises for a topic; use when drilling what you learned.
- [java-mentor](.agents/skills/java-mentor/SKILL.md) — **Trade-off**: choose between core-Java options; use for a design decision.
- [java-debugger-teacher](.agents/skills/java-debugger-teacher/SKILL.md) — **Reproduction**: diagnose a Java bug and teach the mechanism; use when code fails.

All four follow the shared topic lookup and interaction rules in
[`.agents/course-reference.md`](.agents/course-reference.md). To add or update a
topic, use [`docs/_template.md`](docs/_template.md).

---

[MIT license](LICENSE) · © 2026 Pablo Díaz
