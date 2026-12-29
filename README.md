# Prerequisite Check

A practical guide to checking whether learning material builds only on knowledge that the learner has already acquired or that the material explicitly teaches. The goal is to eliminate hidden steps between instruction and independent application.

## What counts as a prerequisite?

A prerequisite is a concept or skill that is necessary to understand or perform a particular learning objective. It can be a definition, symbol, convention, operation, representation, rule or reasoning step.

Ask: **Could a learner who knows everything else still complete this step without knowing this idea?** If the answer is no, the idea needs to be established first. Similarity, convenience or a shared subject alone is not enough to create a dependency.

## How to check learning material

### 1. Identify the target and the expected starting knowledge

State the objective and list the explicit prerequisites with their graph identifiers, where available. Do not assume knowledge just because a lesson belongs to a particular course or level.

### 2. Walk through the material in learner order

Check each explanation, illustration, worked example, independent task, answer choice, hint, feedback message and flashcard.

Identify knowledge that is needed to interpret or solve each step. Include terms and symbols in the question itself, intermediate calculations and the method required to move from one step to the next.

For every requirement, find where it is first explained or practiced. A definition introduced earlier in the current lesson may be available for later steps. A skill introduced in another lesson must be reachable through established prerequisites.

### 3. Solve the independent task with only the allowed knowledge

Work through the final task without reading the answer or assuming an unstated technique. Make each essential inference explicit in the review.

Check that the introduction and worked examples provide enough preparation for this particular type of task. Merely mentioning a term or showing a final formula does not teach a procedure. Make sure the learner has both the required concepts and the means to apply them.

A solution that needs an idea outside the available knowledge exposes a gap, even if the answer is correct.

### 4. Repair the gap at the right level

- Explain a small missing term or convention before using it, if it fits the lesson objective.
- Add a dependency on an existing lesson when a substantial skill is required.
- Introduce a separate foundational lesson when the necessary knowledge is not yet represented.
- Simplify or defer a task that requires knowledge beyond the intended scope.
- Remove unnecessary prerequisites if the learner can succeed without them.

Do not solve a dependency problem by putting the missing explanation only in the answer, by using a circular dependency or by declaring the learner already knows it.

### 5. Check the knowledge graph

Follow the [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph) guide. Verify that every referenced node exists, that the prerequisite links represent real learning dependencies, and that there is no cycle or inaccessible required foundation.

Check the transitive prerequisites as well as direct prerequisites. If A requires B and B requires C, access to A requires an appropriate foundation in both B and C. Do not assume that reaching A proves the learner still remembers every earlier idea.

Structural graph checks can detect missing identifiers, circular dependencies and invalid ordering. They cannot establish that an explanation contains all the semantic knowledge required; the material itself still needs review.

### 6. Check retention and fluency before introducing a new concept

Separate a structural prerequisite check (the necessary knowledge has been taught) from an individual readiness check (the learner can reliably retrieve and use it). A prerequisite must be sufficiently consolidated in long-term memory to be available with little effort when solving the new task. The goal is to minimize the working-memory demand of the foundations so that the learner can concentrate on the novel material.

Use spaced retrieval and, for procedures, spaced independent practice. Look for accurate, unaided recall after meaningful delays and sufficiently fluent use of the required skill in context. A completed lesson, a single correct answer or a recently rehearsed response does not by itself establish durable mastery. Do not equate short response time alone with understanding or prescribe a universal threshold.

If a required foundation is weak, return it to practice and reassess readiness before opening the dependent lesson. This check is specific to the prerequisite demands of the new objective; it does not require the learner to finish all reviews in unrelated subjects.

## Record the check

For each gap, record the affected lesson or card, the step that requires additional knowledge, the missing concept or skill, the proposed repair and the result of rechecking. A simple check can use the following shape:

| Item | Required knowledge | Established before use? | Result |
| --- | --- | --- | --- |
| Independent task | Skill A, notation B | A: yes; B: no | Introduce B, then recheck |

Mark an item as ready only when the necessary knowledge is established at the point of use and the linked graph is valid. Re-run checks on downstream material when prerequisites change.

## A quick quality check

- Does every technical term, symbol and operation have an established meaning?
- Can the learner complete each independent task without needing a later lesson?
- Is a required skill demonstrated before independent practice?
- Can the learner retrieve and apply the foundations fluently after a delay, not just immediately after instruction?
- Are dependencies necessary, reachable and acyclic?
- Are references shared across courses instead of duplicated?
- Has each repair been checked in the final material?


## Related guides

- [Learn Factory](https://github.com/JohannesKnecht/learn_factory): Lesson and course design.
- [Flashcard Creation](https://github.com/JohannesKnecht/flashcard_creation): Atomic recall cards and answer formulation.
- [Knowledge Graph](https://github.com/JohannesKnecht/knowledge_graph): Concepts, prerequisite edges and learning paths.
- [OSBLP](https://github.com/JohannesKnecht/OpenScienceBasedLearningPlatform): Learning platform.
