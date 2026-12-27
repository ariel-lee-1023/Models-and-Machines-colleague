# The Design of Design: Essays from a Computer Scientist — Frederick P. Brooks, Jr.
**Format**: md | **Sections**: 28 | **Depth**: study | **Type**: text
**Edition**: Addison-Wesley, 2010. Locators follow the six parts and numbered chapters; ch. 28 is recommended reading.

## Mental Model (read first)

[M1,M3,M4] Designing is disciplined exploration in which goals, constraints, and candidate solutions develop together. Explicit models help teams act coherently, but a neat search model is not a complete description of real design. The engineering task is to make assumptions visible, learn through realization, and preserve conceptual integrity across many contributors.

## Frameworks & Structure

### Part I, chapters 1–5: Models of designing

- [M1,M3] **The Design Concept; The Rational Model** (chs. 1–2): a clear goal, constraints, alternatives, and evaluation rule make design intelligible as search. This is a useful organizing model. It does not establish that real designers begin with all alternatives or a stable goodness function.

- [M1,M3] The System/360 **design concept** was the computer as a programmer would encounter it. An organization of circuits could implement that architecture and physical components realize the circuits. Several machines at different prices and speeds could embody the same concept. A carefully contested prose description with diagrams could thus express what the family shared better than pointing to one working specimen (ch. 1, p. 7).
- [M1,M3] The rational procedure itself admits a stopping choice. Following the most promising branch down, backing up from an impasse and stopping at a satisfactory result can leave a preferable unseen design elsewhere. That is a different objection from discovering, while building, that the tree lacks the alternative one needs (chs. 2–3, pp. 16, 24).
- [M1,M3] **What's Wrong with This Model?** (ch. 3): goals become clearer during work; the design tree is discovered; nodes can be tentative complete designs rather than separable choices; desiderata and constraints change. Examine which assumption of the rational model is failing before blaming a team for deviating from its procedure.
- [M1,M3] **Requirements, Sin, and Contracts** (ch. 4): a contractual need for stable requirements can conflict with the discovery of what should be built. Distinguish commitments needed for coordination from claims that all relevant needs are already known. Reserve a mechanism for learning and resolving changes rather than burying them.
- [M1,M3] **Better Design Process Models; Spiral Model** (ch. 5): iterative models can include exploration, risk, and learning that a simple linear sequence hides. A process diagram earns value by helping a team make consequential decisions, not by being a perfectly faithful transcript of creativity.

- [M1,M3] A building commission separates two risks. The client can pay for architectural work while a conceptual design is tried on the people who will use it. More detailed drawings and models can precede a much firmer agreement with a builder. Requiring a construction price when even the program is unsettled gives both parties an incentive to defend premature specifications. In software Brooks would mark points on Boehm’s spiral where the parties can contract again over the work and risks then understood (chs. 4–5, pp. 44–45, 58).
- [M1,M4] An individual feature has an advocate at a requirements meeting. Speed, size and ease of use can lose a little with every successful addition. Conversely, an open development community can select among contributions when contributors need the product themselves, modules separate and people can afford to give work away. The same arrangement may leave the polish needed by outsiders undone (chs. 4–5, pp. 47, 55–56).

### Part II, chapters 6–7: Collaboration

- [M1,M3,M4] **Collaboration in Design** (ch. 6): open the search to multiple designers while choosing a basic scheme. Once a scheme is chosen, give an experienced system architect authority over the whole so users encounter consistent decisions. If it leads to a dead end, reopen exploration. Concurrent design also requires a shared version, a way to detect incompatible changes and authority to settle them. Ducts and pipes can each fit on their own drawings while claiming the same space in the ship.
- [M1,M3,M4] **Telecollaboration** (ch. 7): remote design depends on representations, communication, and shared understanding. Evaluate what kinds of disagreement or tacit knowledge the medium makes difficult to surface. A communication channel's existence does not establish equivalent collaboration.

- [M1,M3,M4] When a proposed stack organization cost too much for the small System/360 machines, the team let thirteen small groups sketch alternatives under the same ground rules and deadline. Two arrived independently at much the same idea. The value of independence lay in generating rival schemes. IBM’s later Future Series showed the difficulty of joining clever subsystems into a whole that anyone could comprehend (ch. 6, pp. 73, 76).
- [M1,M3] A shared text forced Blaauw and Brooks to get specific. A phone call could quickly settle what a phrase meant. Persistent inability to state the rule sometimes exposed trouble in the architecture itself. Extended face-to-face sessions cleared accumulated disputes. The collaborators had already spent years designing together at IBM (chs. 7, 26, pp. 93, 96, 350).

### Part III, chapters 8–16: Working judgments

- [M1,M3] **Rationalism versus Empiricism** (ch. 8): reasoning from a design's structure and learning from prototypes supply different checks. Confidence in an internally elegant account should remain answerable to observed use and implementation. Choose experiments that distinguish competing assumptions, not only demonstrations of success.
- [M1,M3] **User Models—Better Wrong than Vague** (ch. 9): write down the intended users, uses, relative priorities, and assumptions, including what is not known. Explicitness permits criticism and correction. The rule favors revisability, not confidently stereotyping users or forcing them to fit the first model.
- [M1,M3] **The Budgeted Resource** (ch. 10): identify what constrains the artifact. A deadline can govern the project without belonging to the artifact, though time itself can be binding in a race. Give each contributor a visible allowance, keep a reserve and put one person in charge of reallocating it. Even a carefully chosen measure can cease to bind.

- [M1,M3] An explicit user model can record how often each operation occurs, the spread about a typical value, the population sampled and how usage might change in five or ten years. At the boundary of the data, declaring a guess gives colleagues a number to contest. Early exercises with users, simulation and regression tests as the design grows expose different ways it could be wrong (chs. 8–9, pp. 107–109, 116).

- [M1,M3,M4] In OS/360 the small resident kernel invited every group to fetch pieces from disk as needed. The smallest buffer forced small transfers. A performance simulation predicted only five Fortran source statements compiled per minute on the Model 65. Memory conservation had multiplied accesses, so the project began budgeting disk accesses. A design can meet its local allowances and still fail a system-level test.
- [M1,M3] **Constraints Are Friends** (ch. 11): constraints narrow search and can stimulate invention. Distinguish real constraints from inherited or self-imposed restrictions. A productive limit is useful because it directs design effort, not because restriction is valuable in itself.
- [M1,M3] **Esthetics and Style; Exemplars** (chs. 12–13): coherence and prior designs guide decisions beyond a list of functions. Learn from exemplars by examining their purposes and conditions, rather than copying visible form while discarding what made it work.

- [M1,M3] Parsimony can turn reading a program into a puzzle. A technical design also needs an intelligible structure and a direct way to express a common intention. In architecture, signed representations of zero can demand special rules. A pipeline can be hidden from a programmer. Consistency lets someone who knows one operation anticipate another, and generality leaves room for combinations that no designer thought to request (ch. 12, pp. 142–144).
- [M1,M3] Early inventions and revolutions leave unusually rich records because designers still argue about first principles. A mature exemplar tends to come with an orderly retrospective account that conceals wrong turns and changes of purpose. The Atlas paging scheme and the broader idea of virtual memory illustrate why the device, its initial purpose and the later use of the idea belong in different parts of that history (ch. 13, pp. 157–159).
- [M1,M3] **How Expert Designers Go Wrong; The Divorce of Design** (chs. 14–15): expertise can make old assumptions feel self-evident; separation from use and implementation can deprive designers of corrective evidence. Arrange contact with the resulting artifact and its users instead of relying entirely on confidence or reputation.

- [M1,M3,M4] Designers of Job Control Language carried over a successful batch system’s picture of a few independent scheduler cards. In OS/360 whole scripts had to express interdependent actions. Keeping the verbs few pushed operations such as the later disposition of a file into parameters that looked declarative. Card-column conventions outlived the physical medium. The earlier success had concealed a change in the kind of language being designed (ch. 14, pp. 171–172).
- [M1,M3] **Designs' Trajectories and Rationales** (ch. 16): preserve why a design changed, not only its final state. Rationale helps later designers avoid “fixing” a choice without understanding the constraints behind it. Real trajectories can resist a tidy decision-tree representation; record ambiguity where the model fails.

- [M1,M3,M4] A tree of decisions groups subsidiary questions and alternative answers. A tree of possible products would have a complete design at each leaf, already yielding 2ⁿ combinations for n independent binary choices. A dated log adds something neither static tree conveys. Rejecting two pavilions exposed a desire for a common gathering place and for preserving an oak. Even filing a study under the wing finally built silently settles a question that was still open when the log began. A room assignment can also change the feasible sites for other rooms (ch. 16, pp. 190–194, 197).

### Parts IV–V, chapters 17–20: Tools and designers

- [M1,M3] **Mind to Machine; Machine to Mind** (chs. 17–18): Brooks's imagined house-design system considers both expressing intentions and perceiving a design's consequences. A tool should help the designer see and revise the emerging artifact, not merely enter a specification. The proposal is a design exploration, not a tested contemporary product recommendation.

- [M1,M3] In **progressive truthfulness** a designer can start with a detailed, internally coherent house and successively correct its departures from the intended one. Whatever the designer leaves untouched looks just as definite as a considered choice. A narrow or poor library restricts the designs that come easily. Browsing exemplars becomes important as soon as the collection outgrows memory (ch. 17, pp. 206–207).
- [M1,M3] One hand frames the area, the other indicates a precise position, both can suggest a size, and numbers fix the exact dimension. Walking through a plan changes location and direction continually, eye height rarely. That difference guides the choice of controls. The seated designer still needs the drawing surface while checking an auxiliary three-dimensional view (chs. 17–18, pp. 207, 213, 222).
- [M1,M3,M4] In the imagined acoustic model the designer can locate a washer and traffic, then change which doors and windows are open. The combinations quickly become tedious to audition. An intensity map at ear level could suggest where to listen. Brooks could see no similarly persuasive role for the available haptic displays in this proposed system (ch. 18, p. 225).
- [M1,M3] **Great Designers; Developing Designers** (chs. 19–20): design judgment develops through studying designs, practicing, hearing criticism and seeing what happens in realization. Process and tools can support that learning without guaranteeing it.

- [M3,M4] A product process can protect a few essentials, secure approval, check for oversights and commit resources. Making every early idea survive consensus costs scarce designer time before a whole proposal exists. Brooks favors a chief designer with real authority and a short route to a senior decision on exceptions. Follow-on products have more reason to preserve established expectations (ch. 19, pp. 235, 239).
- [M1,M3] Matching a manager’s salary does little for the design career if the manager alone gets status, staff and undisturbed time. Brooks pairs formal study with work criticized by a master. His floor-plan exercise supplies a family, site and 1,000 square feet, then asks the designer to date the record of assumptions added, constraints deduced, space rationed and rival plans compared. That journal can expose decisions a finished plan conceals (ch. 20, pp. 247, 251, 254).

### Part VI, chapters 21–28: Cases and their limits

- [M1,M3,M4] **View/360, House Wing, Kitchen, System/360, OS/360, Book Design, Joint Computer Center** (chs. 21–27): these cases turn on different choices about what to hold fixed and what an experiment can show. View/360 makes the cost of a narrow frontage visible. The house addition’s design log shows how requirements emerged over time. In the kitchen, a physical mock-up and a virtual walk-through each revealed things the other missed.

- [M1,M3] **House wing.** The slope that restricted expansion made cheap basement storage possible. Repeated layouts could not reconcile the Music Room and study with the setback. Buying five feet of the neighbor’s land changed the feasible set. A proposed dining-room extension fell to cost review even though the original budget was a target. The linked rooms later worked in reverse, with the Music Room seating the overflow from meetings in the Living Room (ch. 22, pp. 285, 292, 294).
- [M1,M3] **Kitchen.** The cook’s aisle grew from an estimated 36 inches to 44 once the mock-up included moving cabinet and appliance doors. Diverting passing traffic through that aisle would disrupt cooking. Moving the pantry and pushing out the north wall bought room. In the virtual kitchen, overhead cabinets by the sink cut up the visual space. That finding called for redistributing storage even after the widths worked (ch. 23, pp. 302–303, 309–310).

- [M1,M3,M4] In System/360, binary compatibility required a single architecture across six computers. OS/360 deferred the choice of actual input and output devices, so one merge-sort program could use disk on one run and tape on another. In the book *Computer Architecture*, the authors limited comparison to which programs could run and what results they produced. Speed lay outside that particular test of compatibility.

- [M1,M3,M4] **Cost of uniformity.** Microprogramming put a rich common operation set within reach of small machines. Decimal operations eased migration for commercial users. Brooks later questioned the software cost and conceptual burden even though the hardware cost was small. The consequences of omitting decimal operations for sales remained conjectural (ch. 24, pp. 321, 326).
- [M3,M4] **Two boundaries in one operating system.** Dataset names allowed device assignment to wait until scheduling. A sequential buffered sort and random access to a reservation still called for different access methods. Inside the system many modules could read and write the same control blocks. Shared representation made a change expensive to maintain even as the device interface made a change of equipment easier (ch. 25, pp. 340, 342).
- [M1,M3] **Book as design.** The architects offered competing solutions and their consequences so readers could weight them for local technologies and purposes. Brooks later taught from vivid specimens first. Publishing that collection earlier would have required reworking its dependence on concepts introduced by the systematic treatment (ch. 26, pp. 350, 352).

- [M1,M3] The joint computer center turned decision-making power into the scarce resource. Three universities wanted the advantages of pooling equipment while preserving distinct institutional interests. Shared ownership made the allocation of authority a design question.

- [M3,M4] Ordinary decisions needed a simple majority of the directors present and voting as individuals. An annual budget increase above 10 percent counted as fundamental. Exactly 10 percent did not trigger that rule. All the institutions had to agree on fundamental matters. Each institution needed a two-thirds vote within its delegation, originally two directors out of three. One dissenting director could therefore lose even on a fundamental issue. An owner could table a question for a month and elevate it by a letter from its chief executive. Brooks recalls no use of the safeguard and credits its availability with making cooperation easier. As shares of use diverged, the owners ultimately tied an additional representative to a threshold share (ch. 27, pp. 361–363).

## Worked Example

[M1,M3] **Ch. 21, View/360, design decisions and assessment after 37 years.** Each inch of ocean frontage buys light, a view and a breeze. Leave the windowed east wall free, put the stairs on the west and give them a square footprint to avoid narrowing the living room along its length. A wooden spiral resists the exposure that counted against steel and becomes a sculptural feature. Looking back, Brooks would even exceed the floor-area budget to use more frontage.

[M1,M3,M4] But no one compared the floor plan carefully enough with the piling plan. The western row supported the edge of the deck while the wall carrying the roof lacked support. The joists bent. Elsewhere, unequal loads produced uneven settlement and a sliding door would no longer close. A comparison across drawings could have exposed one error. The other required attention to what the sand and unequal loads would do over time.

[M1,M3] The casements caught the breeze exactly as hoped. Wood frames still needed steel opening mechanisms. Those exposed to ocean spray needed replacement about every five years, compared with fifteen on the sheltered sides. The failure lay in the material inventory and the weight assigned to upkeep over the life of the house. Most casements eventually gave way to double-hung windows (ch. 21, p. 275).

## Decision Rules & Judgment

- [M1,M3] When disagreement stays vague, write explicit user, use, and resource assumptions that can be challenged.
- [M3] When the budget behaves strangely, check whether its surrogate still tracks the genuinely scarce resource.
- [M1,M3] When requirements change, distinguish discovery from avoidable inconsistency and revise commitments visibly.
- [M3,M4] When maintainers question a design choice, retrieve its rationale and original constraints before replacing it.

## Key Takeaways

1. [M1] A design-process model is a tool, not the process itself.
2. [M3] Explicit assumptions make correction possible.
3. [M3,M4] Preserve coherence while keeping design answerable to use and realization.
