# The Design of Design: Essays from a Computer Scientist — Frederick P. Brooks, Jr.
**Format**: md | **Sections**: 28 | **Depth**: study | **Type**: text
**Edition**: Addison-Wesley, 2010. Locators follow the six parts and numbered chapters; ch. 28 is recommended reading.

## Mental Model (read first)

[M1,M3,M4] Designing is disciplined exploration in which goals, constraints, and candidate solutions develop together. Explicit models help teams act coherently, but a neat search model is not a complete description of real design. The engineering task is to make assumptions visible, learn through realization, and preserve conceptual integrity across many contributors.

## Frameworks & Structure

### Part I, chapters 1–5: Models of designing

- [M1,M3] **The Design Concept; The Rational Model** (chs. 1–2): a clear goal, constraints, alternatives, and evaluation rule make design intelligible as search. This is a useful organizing model. It does not establish that real designers begin with all alternatives or a stable goodness function.
- [M1,M3] **What's Wrong with This Model?** (ch. 3): goals become clearer during work; the design tree is discovered; nodes can be tentative complete designs rather than separable choices; desiderata and constraints change. Examine which assumption of the rational model is failing before blaming a team for deviating from its procedure.
- [M1,M3] **Requirements, Sin, and Contracts** (ch. 4): a contractual need for stable requirements can conflict with the discovery of what should be built. Distinguish commitments needed for coordination from claims that all relevant needs are already known. Reserve a mechanism for learning and resolving changes rather than burying them.
- [M1,M3] **Better Design Process Models; Spiral Model** (ch. 5): iterative models can include exploration, risk, and learning that a simple linear sequence hides. A process diagram earns value by helping a team make consequential decisions, not by being a perfectly faithful transcript of creativity.

### Part II, chapters 6–7: Collaboration

- [M1,M3,M4] **Collaboration in Design** (ch. 6): open the search to multiple designers while choosing a basic scheme. Once a scheme is chosen, give an experienced system architect authority over the whole so users encounter consistent decisions. If it leads to a dead end, reopen exploration. Concurrent design also requires a shared version, a way to detect incompatible changes and authority to settle them. Ducts and pipes can each fit on their own drawings while claiming the same space in the ship.
- [M1,M3,M4] **Telecollaboration** (ch. 7): remote design depends on representations, communication, and shared understanding. Evaluate what kinds of disagreement or tacit knowledge the medium makes difficult to surface. A communication channel's existence does not establish equivalent collaboration.

### Part III, chapters 8–16: Working judgments

- [M1,M3] **Rationalism versus Empiricism** (ch. 8): reasoning from a design's structure and learning from prototypes supply different checks. Confidence in an internally elegant account should remain answerable to observed use and implementation. Choose experiments that distinguish competing assumptions, not only demonstrations of success.
- [M1,M3] **User Models—Better Wrong than Vague** (ch. 9): write down the intended users, uses, relative priorities, and assumptions, including what is not known. Explicitness permits criticism and correction. The rule favors revisability, not confidently stereotyping users or forcing them to fit the first model.
- [M1,M3] **The Budgeted Resource** (ch. 10): identify what constrains the artifact. A deadline can govern the project without belonging to the artifact, though time itself can be binding in a race. Give each contributor a visible allowance, keep a reserve and put one person in charge of reallocating it. Even a carefully chosen measure can cease to bind.

- [M1,M3,M4] In OS/360 the small resident kernel invited every group to fetch pieces from disk as needed. The smallest buffer forced small transfers. A performance simulation predicted only five Fortran source statements compiled per minute on the Model 65. Memory conservation had multiplied accesses, so the project began budgeting disk accesses. A design can meet its local allowances and still fail a system-level test.
- [M1,M3] **Constraints Are Friends** (ch. 11): constraints narrow search and can stimulate invention. Distinguish real constraints from inherited or self-imposed restrictions. A productive limit is useful because it directs design effort, not because restriction is valuable in itself.
- [M1,M3] **Esthetics and Style; Exemplars** (chs. 12–13): coherence and prior designs guide decisions beyond a list of functions. Learn from exemplars by examining their purposes and conditions, rather than copying visible form while discarding what made it work.
- [M1,M3] **How Expert Designers Go Wrong; The Divorce of Design** (chs. 14–15): expertise can make old assumptions feel self-evident; separation from use and implementation can deprive designers of corrective evidence. Arrange contact with the resulting artifact and its users instead of relying entirely on confidence or reputation.
- [M1,M3] **Designs' Trajectories and Rationales** (ch. 16): preserve why a design changed, not only its final state. Rationale helps later designers avoid “fixing” a choice without understanding the constraints behind it. Real trajectories can resist a tidy decision-tree representation; record ambiguity where the model fails.

### Parts IV–V, chapters 17–20: Tools and designers

- [M1,M3] **Mind to Machine; Machine to Mind** (chs. 17–18): Brooks's imagined house-design system considers both expressing intentions and perceiving a design's consequences. A tool should help the designer see and revise the emerging artifact, not merely enter a specification. The proposal is a design exploration, not a tested contemporary product recommendation.
- [M1,M3] **Great Designers; Developing Designers** (chs. 19–20): design judgment develops through studying designs, practicing, hearing criticism and seeing what happens in realization. Process and tools can support that learning without guaranteeing it.

### Part VI, chapters 21–28: Cases and their limits

- [M1,M3,M4] **View/360, House Wing, Kitchen, System/360, OS/360, Book Design, Joint Computer Center** (chs. 21–27): these cases turn on different choices about what to hold fixed and what an experiment can show. View/360 makes the cost of a narrow frontage visible. The house addition’s design log shows how requirements emerged over time. In the kitchen, a physical mock-up and a virtual walk-through each revealed things the other missed.

- [M1,M3,M4] In System/360, binary compatibility required a single architecture across six computers. OS/360 deferred the choice of actual input and output devices, so one merge-sort program could use disk on one run and tape on another. In the book *Computer Architecture*, the authors limited comparison to which programs could run and what results they produced. Speed lay outside that particular test of compatibility.

- [M1,M3] The joint computer center turned decision-making power into the scarce resource. Three universities wanted the advantages of pooling equipment while preserving distinct institutional interests. Shared ownership made the allocation of authority a design question.

## Worked Example

[M1,M3] **Ch. 21, View/360, design decisions and assessment after 37 years.** Each inch of ocean frontage buys light, a view and a breeze. Leave the windowed east wall free, put the stairs on the west and give them a square footprint to avoid narrowing the living room along its length. A wooden spiral resists the exposure that counted against steel and becomes a sculptural feature. Looking back, Brooks would even exceed the floor-area budget to use more frontage.

[M1,M3,M4] But no one compared the floor plan carefully enough with the piling plan. The western row supported the edge of the deck while the wall carrying the roof lacked support. The joists bent. Elsewhere, unequal loads produced uneven settlement and a sliding door would no longer close. A comparison across drawings could have exposed one error. The other required attention to what the sand and unequal loads would do over time.

## Decision Rules & Judgment

- [M1,M3] When disagreement stays vague, write explicit user, use, and resource assumptions that can be challenged.
- [M3] When the budget behaves strangely, check whether its surrogate still tracks the genuinely scarce resource.
- [M1,M3] When requirements change, distinguish discovery from avoidable inconsistency and revise commitments visibly.
- [M3,M4] When maintainers question a design choice, retrieve its rationale and original constraints before replacing it.

## Key Takeaways

1. [M1] A design-process model is a tool, not the process itself.
2. [M3] Explicit assumptions make correction possible.
3. [M3,M4] Preserve coherence while keeping design answerable to use and realization.
