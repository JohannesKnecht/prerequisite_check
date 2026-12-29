# Prerequisite Check

A practical guide to discovering and verifying the prerequisite relationships needed to build a knowledge graph. The goal is to identify exactly which concepts and skills an objective depends on, including hidden steps in explanations and tasks.

This is a content-design check, independent of any learner's progress. The [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph) represents the resulting dependencies. Individual readiness, mastery thresholds and scheduling are separate concerns of [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform/blob/main/docs/learning-progression.md).

## What counts as a prerequisite?

A prerequisite is a concept or skill that is necessary to understand or perform a particular learning objective. It can be a definition, symbol, convention, operation, representation, rule or reasoning step.

Ask: **Could a learner who knows everything else still complete this step without knowing this idea?** If the answer is no, the idea needs to be established first. Similarity, convenience or a shared subject alone is not enough to create a dependency.

## How to discover and verify dependencies

### 1. Identify the target and the expected starting knowledge

Start with one objective, its intended teaching activities and assessment. List the candidate prerequisites with their graph identifiers, where available. Treat this list as a hypothesis to verify, not as evidence that any learner has mastered them. Do not assume a dependency merely because a lesson belongs to a particular course or level.

### 2. Walk through the material in learner order

Check each explanation, illustration, worked example, independent task, answer choice, hint, feedback message and flashcard.

Identify knowledge that is needed to interpret or solve each step. Include terms and symbols in the question itself, intermediate calculations and the method required to move from one step to the next.

For every requirement, identify whether it belongs to the current objective, is introduced earlier within the current lesson, or is a separate prior concept or skill. Map each required prior concept to an existing graph node, or propose a new foundational node if none exists. Record the necessary relationship.

### 3. Solve the independent task with only the allowed knowledge

Work through the final task without reading the answer or assuming an unstated technique. Make each essential inference explicit in the review.

Check that the introduction and worked examples provide enough preparation for this particular type of task. Merely mentioning a term or showing a final formula does not teach a procedure. Identify both the conceptual knowledge and the practical operations the task requires.

A solution that needs an idea outside the declared dependency set or the instruction exposes a missing prerequisite, even if the answer is correct. Conversely, if a proposed dependency is not needed to understand or solve the material, remove it.

### 4. Repair the gap at the right level

- Explain a small missing term or convention before using it, if it fits the lesson objective.
- Add a dependency on an existing lesson when a substantial skill is required.
- Introduce a separate foundational lesson when the necessary knowledge is not yet represented.
- Simplify or defer a task that requires knowledge beyond the intended scope.
- Remove unnecessary prerequisites if the learner can succeed without them.

Do not solve a dependency problem by putting the missing explanation only in the answer, by creating a circular dependency or by assuming undeclared prior knowledge.

### 5. Check the knowledge graph

Follow the [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph) guide. Verify that every referenced node exists, that the prerequisite links represent real learning dependencies, and that there is no cycle or inaccessible required foundation.

Check the transitive prerequisites as well as direct prerequisites. If A requires B and B requires C, both B and C belong to the dependency closure of A. Add direct edges for genuine immediate requirements; avoid redundant edges that add no new constraint.

Structural graph checks can detect missing identifiers, circular dependencies and invalid ordering. They cannot establish that an explanation contains all the semantic knowledge required; the material itself still needs review.

### 6. Build the graph iteratively

For each objective, output its direct prerequisite nodes and the reason each is necessary. For each newly discovered prerequisite, repeat the same check until the graph reaches teachable foundations. Repair the affected lesson or card and recheck all changed relationships.

The output is a dependency graph that is semantically justified and structurally valid. It does not contain personal mastery decisions or review schedules.

## Record the check

For each candidate or missing dependency, record the dependent objective, the step that needs the knowledge, the prerequisite node, the reason for the relationship and the resulting graph change. A simple check can use the following shape:

| Dependent objective | Required prior node | Reason | Graph change |
| --- | --- | --- | --- |
| Objective C | Foundation A | Required intermediate operation | Add A → C |

Mark a dependency check as complete only when all required prior knowledge is represented or explicitly taught at the point of use, and the graph is valid. Re-run checks on downstream material when prerequisites change.

## A quick quality check

- Does every technical term, symbol and operation have an established meaning?
- Can the learner complete each independent task without needing a later lesson?
- Is a required skill demonstrated before independent practice?
- Does each edge have a concrete semantic justification?
- Are dependencies necessary, reachable and acyclic?
- Are references shared across courses instead of duplicated?
- Has each repair been checked in the final material?


## Related guides

- [Learn Factory](https://github.com/JohannesKnecht/learn_factory): Lesson and course design.
- [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation): Atomic recall cards and answer formulation.
- [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph): Concepts, prerequisite edges and learning paths.
- [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform): Learning platform.
