# Review of the 21 source references · 27 December 2026

Each work below corresponds to one [source manifest](source-manifest.json) entry and one runtime file. The supplied English Markdown matched the recorded SHA-256 for all 21 entries. All references remain in English, following the editions used. This includes the English translation of S18. There was no language override. S03 required the matching English PDF to recover any prose. S12 and S21 used the corresponding PDFs to resolve broken passages.

## How to read this review

This is a targeted revision of the existing collection. The [earlier coverage record](source-and-coverage-ledger.md) and initial inventory remain historical. I checked each module’s exposition, decision rules and example against the earlier extraction and at least two selected source passages, looking especially for a counterexample, an omitted step or a qualification that could change an answer. The entries below describe which passages received a fresh check. Unlisted sections retain their earlier evidence status. No book received a new cover-to-cover reading. No assessment was rerun.

Each decision below includes the direct-statement check. The argument should turn on a mechanism, case or condition. Names still identify the source, a participant, a position under dispute or the limits of testimony. The M1–M5 tags indicate editorial relevance to the colleague’s questions. They imply no agreement among the writers. Where the earlier example supplied a new analogy or evaluation procedure, the revision returns to the source’s own case. The body ranges are editorial estimates for this use, in `bookrefs.tokens.estimate_tokens` units. They exclude headings and source notes. The companion `allocation-2026-12-27.md` separates measured body length from the cost of opening the file.

## Reading record

The [reading ledger](review-2026-12-27/reading-ledger.json) contains 402 intervals totaling 175,596 estimated tokens of cleaned input. Coordinates refer to the reading copy for each source. The count includes recorded headings and empty results, excludes search locations, file checks and wrapper text, and describes the selected input only. A line can hold a heading, a fragment or many sentences. The fraction of lines touched cannot establish how much of a book’s argument was understood.

| Source | Cleaned input | Reading allowance for output | Input / allowance | Unique lines in the reading copy |
| --- | ---: | ---: | ---: | ---: |
| S01 | 3,733 | 2,400 | 1.56 | 306 |
| S02 | 10,023 | 3,800 | 2.64 | 708 |
| S03 | 4,964 | 2,300 | 2.16 | 380 |
| S04 | 5,358 | 2,300 | 2.33 | 38 |
| S05 | 6,133 | 3,000 | 2.04 | 187 |
| S06 | 5,247 | 2,400 | 2.19 | 13 |
| S07 | 3,987 | 2,100 | 1.90 | 8 |
| S08 | 7,483 | 2,800 | 2.67 | 94 |
| S09 | 5,920 | 2,400 | 2.47 | 48 |
| S10 | 6,179 | 2,500 | 2.47 | 253 |
| S11 | 8,349 | 2,300 | 3.63 | 83 |
| S12 | 7,053 | 2,300 | 3.07 | 743 |
| S13 | 7,453 | 2,400 | 3.11 | 116 |
| S14 | 6,204 | 2,600 | 2.39 | 42 |
| S15 | 7,478 | 2,300 | 3.25 | 166 |
| S16 | 9,230 | 3,300 | 2.80 | 136 |
| S17 | 10,935 | 3,400 | 3.22 | 115 |
| S18 | 11,524 | 3,000 | 3.84 | 238 |
| S19 | 11,995 | 3,100 | 3.87 | 1,102 |
| S20 | 16,234 | 4,500 | 3.61 | 120 |
| S21 | 20,114 | 5,200 | 3.87 | 1,649 |

The allowance column preserves the estimate used during reading. The recommended ranges below reflect a separate editorial decision. For S08 the collision and probability evidence fit a narrower range. S10 and S12 need room for the comparative cases and staffing alternatives respectively. No book crossed four times its reading allowance. As the ratio approached four for S11 and S18–S21, the useful remaining questions narrowed to the relevant edition, late practices, conflicting testimony, design subproblems and mathematical scope. Those checks closed the pass. Damaged formulas and unproved extrapolations stay outside the references.

One deliberate return to S02, lines 6,221–6,272, resolved the scope of the trial-start condition. Its 820 tokens count toward input and its 52 repeated lines count only once toward unique coverage. No other interval repeats line coordinates within a reading copy. A cleaner PDF rendering of the same passage is counted again when read, without treating the two renderings as independent evidence. The page maps include extracted pages. The separate lists below and the ledger’s read events identify the pages actually inspected.

### Recovering three broken conversions

- **S03** has 627 lines of markers and spacing. The historical PDF digest matched. This review used fresh English OCR of selected grayscale pages at 200 dpi with Tesseract 5.5.2. Only nonempty page outputs entered the reading copy. The inspected physical pages were 4–5, 21, 147–149, 165–166, 244–245, 275. The reference uses printed page labels. OCR can miss individual characters or punctuation.
- **S12** preserves all 5,448 Markdown lines first. The supplement uses native text on physical PDF pages 6, 36–40, 46–47, 130, 162–164, 168–169, 172 for the inspected passages. The table layout in the Markdown obscures the numerical alternatives.
- **S21** preserves all 10,262 Markdown lines first. The native PDF passages inspected were on physical pages 5, 30, 41, 47–49, 59–60, 85–87, 95, 99, 104, 109–110, 112, 131, 147–151, 169, 174–175, 201–203, 211, 214, 221–222. Prose clarifies several assumptions that broken mathematical glyphs cannot safely supply.

For all three, the page map uses one-based physical pages. Rendering and native text extraction used PyMuPDF 1.28.2. Trim each selected page, split into lines and append in page order, with no extra separators. Join the resulting reading copy with line feeds and one terminal line feed for the recorded digest. The ledger keeps the source and derivative digests separately. It contains no book text.

## Decisions by source

### S01 · Dependency transfer and Pengi’s interrupted maneuver

[Philip E. Agre — Computation and Human Experience (Cambridge, 1997, supplied printing notes 2006)](../references/reference-agre-computation-and-human-experience.md)

*Ch. 6, Main Ideas of Dependency Maintenance, ch. 10, Patterns of Transfer, ch. 13, fig. 13.2 and Seriality and Focus.*

Replaced generic transfer advice with unequal reuse within one task and a limit on real-world backtracking. Preserved temporary symbolic premises and the difference between activity counts and rule firings. The revised episode keeps the collision rule and interruption, and leaves the harder-game concession intact. The conversion fragments the numerical table, so the comparison is qualitative. Removed a cross-source maintenance prompt and retained M-tags as editorial indexing only.

The proposed body range is **1,600–2,400 tokens**. Four connected distinctions need separate room. Formal success, reusable dependencies, action in the world and focus have different failure conditions. The block comparison and Pengi expose two of them.

### S02 · Seventeen different accounts of situated work

[Philip E. Agre and Stanley J. Rosenschein, eds. — Computational Theories of Interaction and Agency (MIT Press, 1996)](../references/reference-agre-rosenschein-interaction-agency.md)

*Barto et al. §§5.3 and 6.1–6.2, theorems 1 and 3, Horswill abstract, Kirsh figs. 10–11 and §6, Shoham and Tennenholtz defs. 3.4–3.5, Whitehead and Lin §§4.4 and 5.1, figs. 8 and 10.*

Separated full and restricted convergence, clarified which coordination plans suffice and qualified the Tetris explanation. A training reset must stay outside the discounted update. The restricted-start result has different premises and covers relevant states. The one deliberate rereading resolved which starting rule belongs to which guarantee. A representation may merge observations if it still predicts rewards. When the required cue has already vanished, the memory window and recurrent features have different limits. In the coordination study a plan can branch, yet success is required on every execution. Conditional optimization leaves synthesis open. The Tetris observation is separate from the explanation, and the measured timings cannot be generalized. Kept all seventeen contributions distinct. This pass checked the listed sections in Markdown. The historical PDF recovery and initial inspection of all seventeen openings remain in the earlier record. Proofs and the five excluded reviews were outside this pass.

The proposed body range is **2,700–3,800 tokens**. Keep all seventeen contributor units identifiable. Concentrate detail on discounted updates, conditional specialization, time-sensitive information, focal-state reachability and reward sufficiency, which fail for different reasons.

### S03 · Which kind of explanation does a working copy supply?

[Joseph Weizenbaum — Computer Power and Human Reason: From Judgment to Calculation (W. H. Freeman, 1976)](../references/reference-weizenbaum-computer-power-human-reason.md)

*Introduction p. 6, ch. 5 pp. 132–134 and 150–151, ch. 9 pp. 229–230, ch. 10 p. 260.* Matching PDF checked by fresh selective OCR. Supplied Markdown contains page markers only.

Restored the limit of finite behavioral tests and the precision condition on reverse checking. The optical implementation shows how incidental features can be projected onto the target. The orbital case tests the opposite danger of fitting an arbitrary mechanism. Both qualify the original account of omitted features. Retained the Simon disagreement as a question of scope. Removed the contemporary benchmark analogy from the reconstruction. Historical research polemics and the rest of the apparatus add no independent check here. Source notes identify the edition and distinguish interpretation from evidence of effectiveness.

The proposed body range is **1,500–2,300 tokens**. Keep the interpersonal objection, formal limits, physical realization, inverse modeling and ethical choice distinct. The explorers need space for three standards of explanation and a counterexample.

### S04 · Why the same copier display can demand different responses

[Lucy Suchman — Human–Machine Reconfigurations: Plans and Situated Actions (2nd ed., copyright 2007, print record 2006)](../references/reference-suchman-human-machine-reconfigurations.md)

*Ch. 8, focus in instruction, ch. 9 sequences XXII–XXIII, ch. 10 on differential modeling, ch. 12 on software service.*

Reconstructed one identifiable copier exchange and the condition that makes an error repairable. The same prompt can confirm, invite another iteration or signal trouble. A global diagnosis can itself be wrong. The local comparison retains the attribution to Burton and Brown. The service example carries unequal visibility into the later edition. Kept Chesher’s vocabulary out of the compact module because the access argument is already present. Removed the invented design test from the example.

The proposed body range is **1,400–2,300 tokens**. Instructions, interactional repair and the later politics of agency need separate contexts. An ordered account of one exchange distinguishes a display event from what participants can infer.

### S05 · A balanced iteration can still block

[Edward Ashford Lee and Sanjit Arunkumar Seshia — Introduction to Embedded Systems: A Cyber-Physical Systems Approach (2nd ed., v2.2, MIT Press, 2017)](../references/reference-lee-seshia-embedded-systems.md)

*§§3.3–4.2, ex. 4.7, exs. 6.7, 6.13–14, §6.4, §§12.2–12.3, ex. 12.2.*

Added the constructive iteration, balanced deadlock and deadline-order reversal with their model assumptions. Checked the shrinking-flight explanation against example 4.7 and the geometric-series prompt. Positive dwell time belongs to a separate exercise. Balance and actual readiness have different witnesses. The same timestamp also changes meaning across semantics. Left out garbled utilization notation and avoided reconstructing damaged equations or extending guarantees beyond the stated model. Review limited to modeling and scheduling, with later application material unchanged.

The proposed body range is **2,000–3,000 tokens**. A field reference needs executable distinctions among reaction semantics, dataflow counts, availability, timed tasks and assurance. Compact counterexamples expose failures that a chapter listing would hide.

### S06 · Which machine was proved correct?

[Donald MacKenzie — Mechanizing Proof: Computing, Risk, and Trust (MIT Press, 2001)](../references/reference-mackenzie-mechanizing-proof.md)

*Ch. 4, Appel, Haken and Koch, ch. 7, figs. 7.6–7.7 and Cohn’s report, ch. 8, Edinburgh LCF.*

Replaced a generalized chapter 5 composite with the documented VIPER dispute and clarified the trusted theorem type. The division of labor in the four-color proof differs from a claim that all its steps were opaque. Preserved disagreement between RSRE, Cohn and the reviewers and the distinct shared limit on silicon. A type restricts how theorem values arise without certifying the axioms. The previous composite joined several incidents into editorial advice. Its original topics remain indexed in chapter 5 without extending them here. No assessment of current systems.

The proposed body range is **1,500–2,400 tokens**. Keep proof search, surveyability, acceptance, evidence for realization and implementation trust distinct. One disputed chip design needs all four abstraction levels and named accounts.

### S07 · Shared work and the power to override

[Andy Clark — Natural-Born Cyborgs: Minds, Technologies, and the Future of Human Intelligence (Oxford, 2003)](../references/reference-clark-natural-born-cyborgs.md)

*Chs. 1–2, flight decks and transparency, ch. 4 on remote presence, ch. 5, retinal display and home supports, ch. 7, Narrowing.*

Made integration, learned transparency, memory differences and the countervailing effect of browsing concrete. The two aircraft cases differ on override while sharing delegation. Preserved Hutchins and Maes as distinct attributions. The retinal display remains hypothetical. The home visit account and the remote presence proposal were checked but omitted as additional demonstrations with narrower settings. Removed an ungrounded comparison to Lee and an editorial failure test.

The proposed body range is **1,300–2,100 tokens**. Eight chapters support a compact claim about integration and its limits. The paired flight decks and the differences between fluency, understanding and memory need explicit contrasts.

### S08 · Two limits for one collision

[Edward Ashford Lee — Plato and the Nerd: The Creative Partnership of Humans and Technology (MIT Press, 2017)](../references/reference-lee-plato-and-the-nerd.md)

*§3.3, §10.3 figs. 10.6–10.7 and limiting argument, §11.3.*

Restored the unequal-mass counterexample and the two one-sided limits. The earlier example gestured at unequal masses but only ran the equal-mass case, where either serialization agrees. Reinstated the doubled center mass, symmetry, two approach orders and the spring model. The change isolates the failure of a unique limit. Omitted numerical velocities because the conversion breaks the arithmetic and direction already distinguishes the outcomes. Kept the separate comparison between choosing realizations and explaining nature. The dart concerns a probability under a distribution. The 1% prior is Lee’s illustration of a judgment, with independence as a limiting case for updating. Removed editorial commentary on the indexing scheme.

The proposed body range is **1,500–2,600 tokens**. Fourteen linked arguments need the freedom to choose realizations, the limits of computation and a full change-of-mass experiment. The philosophical extensions need their assumptions, without circuit history or long proofs.

### S09 · What did the artist select?

[Edward Ashford Lee — The Coevolution: The Entwined Futures of Humans and Machines (MIT Press, 2020)](../references/reference-lee-coevolution.md)

*Chs. 4–5, modem training and Black’s feedback model, ch. 10 fig. 10.1, ch. 14 on the Baldwin effect and digital humanism.*

Recovered distinct forms of feedback, the artist’s act of selection and the incentives behind a proposed pathology. Checked training with known signals, simultaneous feedback and a delay counterexample. The bare list of contributors to the portrait lost the argument about selection. Kept both the found-object and paint-maker comparisons and the role of Barrat’s own work. The search-engine case remains a conditional analogy. The auction figure and forecasts add little to the attribution question. Removed the self-description in the decision rule and grounded it in the act of choosing.

The proposed body range is **1,450–2,400 tokens**. The fourteen chapters connect feedback to agency and selection. The mechanism, the difference between training and instantaneous correction, and rival readings of a single artwork warrant separate space. A history of neural networks would distract from the partnership.

### S10 · When a different resource starts to bind

[Frederick P. Brooks, Jr. — The Design of Design: Essays from a Computer Scientist (Addison-Wesley, 2010)](../references/reference-brooks-design-of-design.md)

*Chs. 6, 10, 21 assessment after 37 years, 22–27 case highlights.*

Recovered the conditions for design authority and the distinct lessons of all seven cases. Checked the switch from collective exploration to a chief designer, the simulator behind the OS/360 budget change and the pile layouts in the beach house. Two different structural failures had been compressed to one vague result. Replaced a catalog of six further cases with their choices and evidence. Kept chapter 28 as a bibliographic signpost in the header and moved the exclusion rationale here. The five statements per minute came from a simulation during design. No finished-system measurement follows from it.

The proposed body range is **1,800–2,600 tokens**. Twenty chapters on design and collaboration lead into seven comparative cases. Each case needs at least its decisive trade, with more room for the resource switch and the building failures. The reading list adds no decision.

### S11 · Learning changes the rule for the next action

[Norbert Wiener — The Human Use of Human Beings: Cybernetics and Society (revised text, digital edition August 2025)](../references/reference-wiener-human-use-human-beings.md)

*Copyright and contents, chs. I, III, IX closing passage, X player piano, XI confusion and deliberate opposition.*

Identified the edition and restored the different levels of feedback and the danger of treating all uncertainty as hostility. Verified the revised digital edition against the colophon, including the separate foreword. Kept the elevator as a fixed-policy example and used telephone switching for learning, with the recurrence and cost conditions. Preserved the revised closing qualification in IX and the player piano as the means–ends test in X. XI partly argues against treating ordinary research as a contest. Removed commentary about the indexing lens. Historical forecasts, equipment specifications and present-day legal advice fall outside the chapter claims.

The proposed body range is **1,250–2,300 tokens**. Eleven short chapter arguments need a fixed-policy example, a contrasting learning case and distinct qualifications on social purpose and deliberate opposition. Later commentary and historical apparatus should stay separate.

### S12 · How much work remains after the first slip?

[Frederick P. Brooks, Jr. — The Mythical Man-Month: Essays on Software Engineering (Addison-Wesley, 1975)](../references/reference-brooks-mythical-man-month.md)

*Ch. 2 pp. 22–26, ch. 3 pp. 32–33, ch. 5 closing discussion, ch. 11 p. 116, ch. 13 pp. 148–150, ch. 14 pp. 154–155 and 158.* Source Markdown and matching 1975 PDF checked in slices. PDF repairs the broken staffing passage.

Restored the arithmetic and alternatives behind the slogan and the separate ownership of plan and forecast. The Markdown fragments the figures and interleaves lines. Recovered the count and timing from the same edition’s PDF, including alternatives to adding staff. The copilot knows the code without owning a separate piece. A pilot permits piecemeal redesign. Supplied the regression and status-report mechanisms, including Vyssotsky’s attribution. Kept the historical limits in the edition line and removed maintenance comments from the argument. This review counts the fragment and its cleaner counterpart as two reads of one passage, with distinct file coordinates, never as independent corroboration.

The proposed body range is **1,550–2,500 tokens**. Fifteen essays need the two staffing hypotheses and training calculation alongside the distinct arguments on shared practice, prototypes, integration, milestones and architecture. Later essays and general-purpose productivity tables would blur the edition.

### S13 · What a correct classification leaves unresolved

[Brian Cantwell Smith — The Promise of Artificial Intelligence: Reckoning and Judgment (MIT Press, 2019)](../references/reference-smith-reckoning-and-judgment.md)

*Ch. 2 nn. 14–15, ch. 8 commitment, ch. 9 Four-fold Commitment, chs. 10–11, §§12a–c.*

Replaced generic oversight language with the obligations of a knower and the chapter’s distinct applications. Checked the two halves of the phone example, including the positive case of causal consequences. Restored the reciprocal relation of object and knower to the same world, the child-care case and the open status of judgment in a collective. The three applications give the distinction content beyond a benchmark question. Removed the editorial reviewer protocol from the body. Preserved the difference between Smith’s assessment of then-current systems and a claim of permanent impossibility.

The proposed body range is **1,500–2,400 tokens**. Thirteen chapters connect reference, learned and articulated reasoning, registration and judgment. Keeping the reciprocal commitments, a case of literal compliance and three applications distinct takes more than a binary classification of systems.

### S14 · Stable assemblies and weak interaction

[Herbert A. Simon — The Sciences of the Artificial (third edition 1996, reissued 2019)](../references/reference-simon-sciences-of-artificial.md)

*Ch. 1 Intelligence as Computation, ch. 2 Satisficing and Aspiration Levels, ch. 6 clients and Pittsburgh, ch. 8 watchmakers and Nearly Decomposable Systems.*

Recovered the necessity and sufficiency claims, shifting aspirations and the conditions that give hierarchy explanatory value. The prior summary substituted a reading list for the strength of the symbol hypothesis. Restored the two directions of evidence without assigning them consensus. Checked aspiration levels, the client’s power to respond and goal formation. Distinguished surviving subassemblies from weak inter-room interactions. The two probability expressions follow from the printed assumptions. Excluded a numerical speedup whose interpretation would require further approximations. Replaced the library’s social-planning analogy with the Pittsburgh case.

The proposed body range is **1,500–2,600 tokens**. Eight dense chapters need an empirical hypothesis and its two kinds of evidence, a search procedure, an institutional qualification and two separate hierarchical mechanisms. Illustrative probability belongs with a single attempt, without a general theory of rates.

### S15 · When an exchange ends without satisfaction

[Terry Winograd and Fernando Flores — Understanding Computers and Cognition: A New Foundation for Design (supplied Addison-Wesley printing, year unconfirmed)](../references/reference-winograd-flores-computers-and-cognition.md)

*Title page and contents, §§5.4 fig. 5.1, 6.5, 7.1, 8.3, 11.4–11.5 esp. pp. 159–160.* Full matching source Markdown available and checked in slices. The supplied imprint gives no confirmed publication year.

Restored implicit moves and unsatisfied endings and replaced an invented tracker illustration with The Coordinator. The conversation network allows silence to count, performance lies outside the diagram, and completion need not mean satisfaction. Verified the authors’ own coordination tool and its distinction between reply and fulfillment. Removed cross-book prescription and commentary on the indexing scheme from the runtime. The costs of formalization remain a legitimate comparison for the core. The title page identifies Addison-Wesley. Dates in the bibliography cannot establish the printing year.

The proposed body range is **1,500–2,300 tokens**. The conceptual challenge to formal description needs a concrete network with alternative endings, a distinct example of its organizational use, and a contrast between representational correctness and efficiency. No need for a survey of later workflow tools.

### S16 · A signal can accelerate depletion

[Donella H. Meadows — Thinking in Systems: A Primer (Earthscan UK edition, 2009, edited by Diana Wright)](../references/reference-meadows-thinking-in-systems.md)

*Imprint, ch. 2 figs. 15–20 and 32–36, ch. 3 hierarchy, ch. 5 burden, rules and goals, ch. 6 information, ch. 7 responsibility.*

Separated furnace saturation from inventory oscillation and showed how newly visible information can intensify depletion. Restored the threshold at which the heating loop loses and the dealer’s separate ordering-delay experiment. Temperature is used as the room indicator, with heat as the flow. The original module had appended a design specification to the example. Preserved all traps and intervention names, elaborating the contrast between evasion and obedient pursuit of the wrong objective. Compared visibility with the aquifer counterexample. Identified the central heating story as Meadows’s observation and replaced an editorial evaluation recipe with the book’s small-step learning practice. No reconstruction of the diagrams or independent claim about the size of an observed effect.

The proposed body range is **2,350–3,300 tokens**. Seven chapters and the appendix contribute stock and loop distinctions, eight traps and twelve ordered points of intervention. The direction of a change and its failure conditions warrant several small comparisons. Diagram reproduction would add little to the decisions.

### S17 · Which changes belong to the date of intervention?

[Donella Meadows, Jorgen Randers and Dennis Meadows — Limits to Growth: The 30-Year Update (Earthscan UK 2005, reprinted 2006, copyright 2004)](../references/reference-meadows-randers-limits-to-growth.md)

*Imprint, ch. 4 fig. 4-12, ch. 6 Scenarios 3–6, ch. 7 figs. 7-1–7-4 and How High Is Too High?, appendix 1.*

Corrected the supplied printing and distinguished the shifting crisis mechanisms from the timing comparison. The earlier entry called the text a 2004 edition. That is the copyright year. The title and imprint identify the Earthscan UK 2005 publication and 2006 reprint. Scenario 2 also changes extraction technology, while 9 versus 10 varies the policy start alone. Recovered the contrasting response to delay and to higher material goals, the avoidance of abrupt collapse in 6 despite declining welfare and the distinction between new indicators and changed equations. Replaced editorial advice with the model’s own comparisons. This is interpretation of published runs, without a fresh simulation or present forecast.

The proposed body range is **2,350–3,400 tokens**. Eight chapters, World3-03 revisions and controlled comparisons need a linked account of changing limits, costs and timing. Each major run earns its place by changing the mechanism or comparison. Full equations and numerical output tables would go beyond the explanatory use.

### S18 · Revising an image and checking the calculation

[David Bessis — Mathematica: A Secret World of Intuition and Curiosity (Kevin Frey translation, Yale University Press, 2024, French original 2022)](../references/reference-bessis-mathematica.md)

*Ch. 6 Learning to See, ch. 8 Tactile Theory of the Patience Game, ch. 11 The Price of a Ball, ch. 13 seminar account, chs. 14–19 and A Mathematical Awakening.*

Recovered how to correct the tactile definition, both directions of checking and concrete practices from the later chapters. Verified the translation and the length representation behind the ball problem. The arithmetic strip is a verbal reconstruction and the algebra a check. No diagram was recovered. The opening of the tactile puzzle suffices to show why the starting point requires an equivalence rule. Sampled all six previously compressed later chapters. Kept Serre’s meaning as Bessis’s reading, attributed Thurston via Bessis and qualified the neuron as analogy. Replaced invented measures of tutor efficacy with the reported habits of checking and asking again. No personal story establishes a universal effect or a biological mechanism.

The proposed body range is **2,050–3,000 tokens**. Nineteen chapters plus the closing essays justify space for a tactile definition, a numerical case, conversation tactics and the previously missing later practices. The full geometric constructions and neural speculation are outside this learning focus.

### S19 · How far can a recollection explain an insight?

[Jacques Hadamard — The Mathematician’s Mind: The Psychology of Invention in the Mathematical Field (Princeton Science Library paperback 1996, 1945 text)](../references/reference-hadamard-mathematicians-mind.md)

*Chs. I and III–V, esp. pp. 12–14 and 60–61, VI p. 79, VII pp. 101–102, Final Remarks, appendices I–II and 1996 preface.*

Restored disagreement over aesthetic selection, opposing fatigue reports and what the omnibus story cannot establish. Checked whom Hadamard credits, the return to conscious work, missing failure reports and his response to Wallas. Gave the overlooked uniqueness premise of the projection example. The explicit reflection explains the symmetry step. Replaced proposed tool tests with the source’s distinct questions about insight and continuation. The first-person report is evidence about experience. The mechanism remains Hadamard’s interpretation. Kept the prefacer and respondents separate and avoided reconstructing fragmented formulas or updating historical problems.

The proposed body range is **2,000–3,100 tokens**. The nine chapters and two appendices require several voices to remain distinguishable. Contradictory testimony, a geometric premise and the relay from one result to another need room. Full proofs and a physiological account are unnecessary.

### S20 · A new component changes the next design problem

[W. Brian Arthur — The Nature of Technology: What It Is and How It Evolves (Allen Lane, 2009)](../references/reference-arthur-nature-of-technology.md)

*Chs. 2–3 recursiveness and effects, 4–5 domains and standard engineering, 6 printer, 7 deepening, 8 banking, 9 active collection, 10–11 arrangements and purposes.*

Replaced cross-book commentary with source cases for physical modularity, mutual adaptation and price feedback. Checked Starkweather’s alignment problem and why another optical component made an otherwise costly solution viable. Restored the role of physical interference, a domain’s entry and exit, change on both sides of banking’s encounter with computation, and the return of price signals to new entry. Preserved the six overlapping events and the distinction between a new principle and a major improvement. Kept Simon’s watchmakers where Arthur himself uses them. Cross-source connections to Lee, Brooks and Arthur’s adoption economics belong in the colleague’s integrated reasoning. Omitted the film discussion while retaining its explicit normative test.

The proposed body range is **3,050–4,500 tokens**. The eleven chapters join recursive design and domain choice to change in collective opportunity. Several paired cases are needed to distinguish novelty, replacement, deepening, adoption and renewed incentives. Keep all six events and the nested printer episode, without the extended historical catalog.

### S21 · When selection stops and when switching continues

[W. Brian Arthur — Increasing Returns and Path Dependence in the Economy (University of Michigan Press, 1994 collection, later printing, chapter coauthors credited in the module)](../references/reference-arthur-increasing-returns.md)

*Contents, ch. 1 fig. 3, chs. 2–3 pp. 18–19, 24–26, 36–37, 4–6 pp. 62–64, 72, 76, 81, 86–89, 108, 7–9 pp. 124–128, 146, 151–152, 178–180, 10 pp. 188, 191, 198–199.* Source Markdown and matching PDF checked in slices. Mathematical notation remains incomplete in places.

Recovered the effects of stopping rules and bounded gains, a failed calibration case and the scope of the vertex result. Checked the coauthors, four outcomes and the classical urn against the PDF where Markdown scrambles lines. The same calculation also identifies the different beta law for other initial counts and the conditions needed for a regional spin-off interpretation. Restored market sharing with increasing returns, the distinction between partial and public information, and a change of stopping rule that flips the result. For switching, separated stationary distributions from path convergence. The PDF prose supplies the strong S-property’s scope, but mathematical glyphs remain damaged, so no new theorem, proof or numerical calibration is certified. Removed editorial comparisons to other books and kept Lee’s tags as indexing only. Kept the chapter-specific author names in the source header.

The proposed body range is **3,800–5,200 tokens**. Ten technical essays vary decision rules, population structure and what can converge. The coauthored information study, urn conditions and switching market need separate assumptions, counterexamples and a worked mapping. Full proofs and pricing formulas would exceed the scope of model comparison.
