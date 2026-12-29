# Prerequisite Check

Discover and verify the subject-matter dependencies that build a [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph). This is independent of learner progress or readiness; [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform/blob/main/docs/learning-progression.md) handles those decisions.

## Identify dependencies

**Could a learner complete the objective knowing everything else, but not this concept or skill?** If not, it is a prerequisite. A shared topic alone does not justify an edge.

1. State the target objective and candidate prerequisites.
2. Inspect every explanation, diagram, example, task, answer choice, hint, feedback and flashcard in learning order. Identify required vocabulary, symbols, concepts, rules and intermediate operations.
3. Solve the final task independently, using only the instruction and declared prerequisites. A correct solution requiring an undeclared idea exposes a gap.
4. Classify each requirement: taught earlier in the current lesson, or a separate prerequisite node.
5. Map required prior knowledge to existing nodes. Introduce missing foundational nodes, simplify or defer out-of-scope tasks, and remove unnecessary dependencies.
6. Repeat for newly discovered prerequisites until reaching teachable foundations. Record each direct dependency and its concrete reason.

Never hide missing instruction in the answer or assume undeclared knowledge.

## Validate the graph

- Verify every node reference, necessary directed edge and transitive prerequisite. Reject cycles and redundant edges that add no requirement.
- Verify semantic dependencies against the actual content, not only titles or automated graph checks.
- Recheck downstream material after changes.

| Dependent objective | Prerequisite | Reason |
| --- | --- | --- |
| Objective C | Foundation A | Required intermediate operation |

Complete the check only when the material has no untaught dependencies and the graph is structurally valid.

## Related guides

- [Learn Factory](https://github.com/JohannesKnecht/learn_factory): Lesson and course design.
- [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph): Graph structure and visualization.
- [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation): Atomic recall cards.
- [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform): Learner progression and application.
