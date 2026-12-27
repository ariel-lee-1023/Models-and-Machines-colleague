# Computation and Human Experience — Philip E. Agre
**Format**: md | **Sections**: 14 | **Depth**: study | **Type**: technical
**Edition**: Cambridge University Press, 1997; supplied printing notes 2006. Locators use the original chapter structure.

## Mental Model (read first)

[M1,M3,M4] **Critical technical practice** makes critique part of building computational systems rather than a verdict delivered from outside engineering. Recurrent technical difficulties can disclose inherited assumptions about human activity. The alternative centers ongoing involvement in a structured world.

## Frameworks & Structure

### Chapters 1–3: What a working program establishes

- [M1,M3] **Two senses of “working”** (ch. 1): a system may conform to a formal specification while the interpretation attached to it misdescribes human activity. Terms such as planning or understanding do explanatory work beyond naming a procedure. Separate a demonstrated computational result from the substantive claim supposedly demonstrated by it.
- [M1,M3] **Metaphor in Practice; Centers and Margins** (ch. 2): technical vocabulary makes some phenomena central and renders others awkward or peripheral. Inspect what a successful formalism repeatedly treats as an exception. A critique becomes useful when it helps reformulate a technical problem and exposes a different implementable possibility.
- [M1,M4] **Mentalism and Interactionism; Machinery and Dynamics** (ch. 3): mentalism explains action primarily through internal structures; interactionism examines ongoing relations between an agent and its environment. These are methodological orientations, not a simple instruction to eliminate internal machinery. Study how behavior arises over time and which environmental regularities support it.

### Chapters 4–7: Abstraction and maintained dependencies

- [M1,M3] **Architectural and Generative Reasoning** (ch. 4): specifying the organization that could produce behavior is different from accounting for the unfolding production of a particular behavior. A computational architecture is not by itself an adequate explanation of human experience. Inspect the abstraction–implementation relation and the interpretive use of apparently ordinary terms such as variable.
- [M1,M2,M3] **The Digital Abstraction; Embodied Computation** (ch. 5): logic depends on a realized organization with temporal and causal relations. A formal account can suppress timing that matters to the activity it purports to explain. The property of an abstraction need not hold of the physical activity from which it abstracts.
- [M1,M3,M4] **Dependency Maintenance** (ch. 6): the initial argument provisionally assumes discrete occasions, reusable symbolic thoughts and reasons expressible as further thoughts, with sense data and axioms given. This is a starting hypothesis about an architecture, open to later criticism. Track which conditions support which conclusions, then revise affected results when their supports change. This makes ongoing reconsideration affordable where circumstances have structure; it is not a promise to cope efficiently with arbitrarily chaotic changes.
- [M1,M3] **Life Rule System** (ch. 7): Agre's rule language operationalizes dependency maintenance through a maintained pattern of consequences. It is the Life system discussed here, not Conway's Game of Life. Building an implementation in Life leaves open whether people reason that way.

### Chapters 8–10: Planning, improvisation, and running arguments

- [M1,M3] **Planning and Execution** (ch. 8): repeatedly alternating a costly planner and executor exposes tensions in the view that plans organize activity by specifying it in advance. An action sequence can look planned retrospectively while having been produced through continual engagement. This is not an assertion that people never plan.
- [M1,M3,M4] **Running Arguments** (ch. 9): continuously reconsider what to do using a structured argument whose dependencies are maintained. Activity can remain coherent as local conditions change. Its efficiency depends on persistence and routines in the world; merely relabeling fast replanning “improvisation” does not remove its computational cost.
- [M1,M3] **Experiments with Running Arguments; Patterns of Transfer** (ch. 10): the RA experiments examine how a chosen organization of goals and arguments affects behavior across circumstances. In the third blocks demonstration the goal changes from putting B on C to putting B on D. Picking up B again requires very little fresh rule firing. Moving it in a different direction and recognizing completion reuse much less. Activity in the existing dependency network can remain high even when few rules fire (ch. 10, Patterns of Transfer). A toy environment supports a specific mechanistic demonstration, not a general theory of human improvisation.

### Chapters 11–14: Representation in activity

- [M1,M4] **Representation and Indexicality** (ch. 11): a representation may be intelligible only relative to the agent's current relation to the world. A context-free inventory of named objects is not the only way to support action. Ask what is identified, by whom, during which activity, and through what continuing access.
- [M1,M3,M4] **Deictic Representation; Entities and Aspects** (ch. 12): objects are selected through activity-relative roles and causally maintained relationships, such as an object presently being acted upon. These roles can reduce bookkeeping and connect perception to action. They depend on reliable selection and attention; an indexical expression is not magic access to its referent.
- [M1,M3,M4] **Pengi; Seriality and Focus** (ch. 13): a video-game agent coordinates situated perceptions and actions without storing a complete plan for each routine. The environment and designed circuitry provide much of the organization. The body's restricted choice of immediate actions, a visual marker's single location and a role's focus on one object at a time fit one another. A representation unable to hold an arbitrary number of functionally identical objects can therefore suffice on this board. The screen leaves nothing behind the player, an important limit on the analogy with a mobile body (ch. 13, Seriality and Focus).
- [M1,M3] **Discourse and Practice** (ch. 14): changes in technical language and changes in machinery should discipline one another. A philosophical alternative earns engineering value by changing what can be built, tested, or explained. Critique remains continuous with existing technique, rather than pretending a complete clean start is possible.

## Worked Example

[M1,M3,M4] **Pengi's two-ice-cube trick (ch. 13, fig. 13.2 and pp. 272–273).** No cube lines up with the bee. A kick sends the left cube into the right one. The game stops the moving cube dead on collision, leaving it aligned with the bee. Pengi can circle behind it and kick again. A planner could simulate this sequence. Pengi instead checks possible movements visually and chooses an action in each successive situation. Its designers anticipated the trick, but the agent need not store the routine's order. A better opportunity can interrupt it, with a return only if it still pays. This difference reduction takes place in the world, where a bad move cannot simply be undone as it could in a search tree. A harder game might still call for a strategic plan.

## Decision Rules & Judgment

- [M1,M3] When a demo “works,” report both the formal achievement and the interpretation still needing evidence.
- [M1,M4] When a representation grows unwieldy, inspect activity-relative roles and stable environmental relationships before expanding a world inventory.
- [M3,M4] A routine can run cheaply when the world preserves relevant relations between one decision and the next. Loss of those relations can change which actions are affordable.
- [M1,M3] When critique remains purely verbal, specify a changed representation, mechanism, or test that could reveal its practical consequence.

## Key Takeaways

1. [M1] Technical terms can smuggle substantive theories into a specification.
2. [M3,M4] Coherent activity can be organized through sustained interaction.
3. [M1,M3] Build and critique in the same cycle of inquiry.
