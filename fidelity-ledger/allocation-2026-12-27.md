# Reference allocation review · 27 December 2026

The [source review](source-review-2026-12-27.md) explains the evidence. Figures use the Books-to-Skill-Refs script-density estimator. Actual host usage may differ.

## What loads together

The complete [expert core](../SKILL.md) changed from 4,622 to 4,559 tokens. Approximately 2,740 precede the loading guide after the front matter and 1,629 run from that guide to the end. We reviewed the core against the 4,500-token guideline. Keep the distinction between abstraction, implementation and use. The routing table justifies each source choice. Individual derivations and failure cases stay in the source files.

The 21 reference files total 49,077 body tokens and 52,995 complete tokens, previously 45,785 and 49,823. Only the relevant files load for a question.

## How to read the figures

Body estimates omit front matter, standalone headings, marked opening bibliographic fields and table rules. Short inline locators, tables, judgments and examples remain. The editorial ranges are retrospective judgments about the work each file needs to do. They are independent of the conventional whole-file estimate.

The comparison band uses the source section count, depth and type with the Books-to-Skill-Refs square-root formula and a 10% margin. A shorter treatment can serve a narrow use. A longer treatment may be necessary to reconstruct a difficult inference. Neither deviation decides coverage. A dash means the formula has no defensible input for that file.

| Module | Body before → after | Body range | Whole before → after | Whole-file comparison |
|---|---:|---:|---:|---:|
| [agre-computation-and-human-experience](../references/reference-agre-computation-and-human-experience.md) | 1,755 → 1,913 | 1,600–2,400 | 1,904 → 2,062 | 10,720–13,102 |
| [agre-rosenschein-interaction-agency](../references/reference-agre-rosenschein-interaction-agency.md) | 2,565 → 2,938 | 2,700–3,800 | 2,951 → 3,325 | 12,577–15,372 |
| [weizenbaum-computer-power-human-reason](../references/reference-weizenbaum-computer-power-human-reason.md) | 1,777 → 1,941 | 1,500–2,300 | 1,913 → 2,077 | 7,239–8,848 |
| [suchman-human-machine-reconfigurations](../references/reference-suchman-human-machine-reconfigurations.md) | 1,541 → 1,622 | 1,400–2,300 | 1,703 → 1,785 | 8,199–10,020 |
| [lee-seshia-embedded-systems](../references/reference-lee-seshia-embedded-systems.md) | 2,068 → 2,416 | 2,000–3,000 | 2,234 → 2,582 | 11,466–14,014 |
| [mackenzie-mechanizing-proof](../references/reference-mackenzie-mechanizing-proof.md) | 1,687 → 1,839 | 1,500–2,400 | 1,841 → 1,993 | 7,020–8,580 |
| [clark-natural-born-cyborgs](../references/reference-clark-natural-born-cyborgs.md) | 1,546 → 1,594 | 1,300–2,100 | 1,697 → 1,745 | 6,788–8,297 |
| [lee-plato-and-the-nerd](../references/reference-lee-plato-and-the-nerd.md) | 1,900 → 2,091 | 1,500–2,600 | 2,059 → 2,249 | 7,647–9,346 |
| [lee-coevolution](../references/reference-lee-coevolution.md) | 1,830 → 2,029 | 1,450–2,400 | 1,977 → 2,176 | 8,021–9,804 |
| [brooks-design-of-design](../references/reference-brooks-design-of-design.md) | 1,720 → 2,118 | 1,800–2,600 | 1,878 → 2,277 | 10,114–12,361 |
| [wiener-human-use-human-beings](../references/reference-wiener-human-use-human-beings.md) | 1,455 → 1,494 | 1,250–2,300 | 1,625 → 1,668 | 7,447–9,102 |
| [brooks-mythical-man-month](../references/reference-brooks-mythical-man-month.md) | 1,722 → 1,890 | 1,550–2,500 | 1,901 → 2,050 | 8,199–10,020 |
| [smith-reckoning-and-judgment](../references/reference-smith-reckoning-and-judgment.md) | 1,647 → 1,718 | 1,500–2,400 | 1,790 → 1,862 | 7,837–9,579 |
| [simon-sciences-of-artificial](../references/reference-simon-sciences-of-artificial.md) | 1,718 → 1,893 | 1,500–2,600 | 1,897 → 2,056 | 6,788–8,297 |
| [winograd-flores-computers-and-cognition](../references/reference-winograd-flores-computers-and-cognition.md) | 1,658 → 1,815 | 1,500–2,300 | 1,821 → 1,978 | 7,647–9,346 |
| [meadows-thinking-in-systems](../references/reference-meadows-thinking-in-systems.md) | 2,622 → 2,881 | 2,350–3,300 | 2,834 → 3,077 | 6,542–7,995 |
| [meadows-randers-limits-to-growth](../references/reference-meadows-randers-limits-to-growth.md) | 2,875 → 3,136 | 2,350–3,400 | 3,112 → 3,354 | 6,788–8,297 |
| [bessis-mathematica](../references/reference-bessis-mathematica.md) | 2,484 → 2,595 | 2,050–3,000 | 2,744 → 2,815 | 8,855–10,822 |
| [hadamard-mathematicians-mind](../references/reference-hadamard-mathematicians-mind.md) | 2,448 → 2,485 | 2,000–3,100 | 2,691 → 2,711 | 7,020–8,580 |
| [arthur-nature-of-technology](../references/reference-arthur-nature-of-technology.md) | 4,018 → 3,892 | 3,050–4,500 | 4,222 → 4,096 | 7,447–9,102 |
| [arthur-increasing-returns](../references/reference-arthur-increasing-returns.md) | 4,749 → 4,777 | 3,800–5,200 | 5,029 → 5,057 | 9,585–11,715 |

## Why the files differ

### reference-agre-computation-and-human-experience.md

14 sections · study · technical. The source contents number 14 chapters through Discourse and Practice.

Four connected distinctions need separate room. Formal success, reusable dependencies, action in the world and focus have different failure conditions. The block comparison and Pengi expose two of them. Replaced generic transfer advice with unequal reuse within one task and a limit on real-world backtracking.

### reference-agre-rosenschein-interaction-agency.md

22 sections · study · technical. The source volume has 17 contributions and 5 closing reviews. The comparison counts all 22. The reference distills the 17 contributions.

Keep all seventeen contributor units identifiable. Concentrate detail on discounted updates, conditional specialization, time-sensitive information, focal-state reachability and reward sufficiency, which fail for different reasons. Separated full and restricted convergence, clarified which coordination plans suffice and qualified the Tetris explanation.

### reference-weizenbaum-computer-power-human-reason.md

10 sections · study · text. The historical contents inspection identified 10 chapters in the matching PDF. The Markdown has only page markers.

Keep the interpersonal objection, formal limits, physical realization, inverse modeling and ethical choice distinct. The explorers need space for three standards of explanation and a counterexample. Restored the limit of finite behavioral tests and the precision condition on reverse checking.

### reference-suchman-human-machine-reconfigurations.md

15 sections · study · text. The second edition numbers 15 chapters in addition to its opening introduction.

Instructions, interactional repair and the later politics of agency need separate contexts. An ordered account of one exchange distinguishes a display event from what participants can infer. Reconstructed one identifiable copier exchange and the condition that makes an error repairable.

### reference-lee-seshia-embedded-systems.md

17 sections · study · technical. The second edition, version 2.2, numbers 17 chapters across modeling, design and analysis.

A field reference needs executable distinctions among reaction semantics, dataflow counts, availability, timed tasks and assurance. Compact counterexamples expose failures that a chapter listing would hide. Added the constructive iteration, balanced deadlock and deadline-order reversal with their model assumptions.

### reference-mackenzie-mechanizing-proof.md

9 sections · study · text. The source contents list 9 main chapters on the development and use of mechanized proof.

Keep proof search, surveyability, acceptance, evidence for realization and implementation trust distinct. One disputed chip design needs all four abstraction levels and named accounts. Replaced a generalized chapter 5 composite with the documented VIPER dispute and clarified the trusted theorem type.

### reference-clark-natural-born-cyborgs.md

8 sections · study · text. The supplied Oxford edition has 8 numbered chapters.

Eight chapters support a compact claim about integration and its limits. The paired flight decks and the differences between fluency, understanding and memory need explicit contrasts. Made integration, learned transparency, memory differences and the countervailing effect of browsing concrete.

### reference-lee-plato-and-the-nerd.md

12 sections · study · text. The contents number 12 chapters. Nested sections such as §10.3 are part of their chapters.

Fourteen linked arguments need the freedom to choose realizations, the limits of computation and a full change-of-mass experiment. The philosophical extensions need their assumptions, without circuit history or long proofs. Restored the unequal-mass counterexample and the two one-sided limits.

### reference-lee-coevolution.md

14 sections · study · text. The MIT Press edition has 14 chapters through the discussion of coevolution.

The fourteen chapters connect feedback to agency and selection. The mechanism, the difference between training and instantaneous correction, and rival readings of a single artwork warrant separate space. A history of neural networks would distract from the partnership. Recovered distinct forms of feedback, the artist’s act of selection and the incentives behind a proposed pathology.

### reference-brooks-design-of-design.md

28 sections · study · text. The six parts contain 28 numbered chapters, including 7 cases in chapters 21–27 and recommended reading in chapter 28.

Twenty chapters on design and collaboration lead into seven comparative cases. Each case needs at least its decisive trade, with more room for the resource switch and the building failures. The reading list adds no decision. Recovered the conditions for design authority and the distinct lessons of all seven cases.

### reference-wiener-human-use-human-beings.md

11 sections · study · text. The revised text numbers chapters I–XI. The preface and 2025 foreword are separate.

Eleven short chapter arguments need a fixed-policy example, a contrasting learning case and distinct qualifications on social purpose and deliberate opposition. Later commentary and historical apparatus should stay separate. Identified the edition and restored the different levels of feedback and the danger of treating all uncertainty as hostility.

### reference-brooks-mythical-man-month.md

15 sections · study · text. The original 1975 edition has 15 essays. Later anniversary essays are absent.

Fifteen essays need the two staffing hypotheses and training calculation alongside the distinct arguments on shared practice, prototypes, integration, milestones and architecture. Later essays and general-purpose productivity tables would blur the edition. Restored the arithmetic and alternatives behind the slogan and the separate ownership of plan and forecast.

### reference-smith-reckoning-and-judgment.md

13 sections · study · text. The MIT Press edition numbers 13 chapters. Sections 12a–c belong to a single chapter.

Thirteen chapters connect reference, learned and articulated reasoning, registration and judgment. Keeping the reciprocal commitments, a case of literal compliance and three applications distinct takes more than a binary classification of systems. Replaced generic oversight language with the obligations of a knower and the chapter’s distinct applications.

### reference-simon-sciences-of-artificial.md

8 sections · study · text. The third edition has 8 chapters. The 2019 reissue adds a separate introduction.

Eight dense chapters need an empirical hypothesis and its two kinds of evidence, a search procedure, an institutional qualification and two separate hierarchical mechanisms. Illustrative probability belongs with a single attempt, without a general theory of rates. Recovered the necessity and sufficiency claims, shifting aspirations and the conditions that give hierarchy explanatory value.

### reference-winograd-flores-computers-and-cognition.md

12 sections · study · text. The supplied Addison-Wesley contents number chapters 1–12. Subsections and front matter are excluded.

The conceptual challenge to formal description needs a concrete network with alternative endings, a distinct example of its organizational use, and a contrast between representational correctness and efficiency. No need for a survey of later workflow tools. Restored implicit moves and unsatisfied endings and replaced an invented tracker illustration with The Coordinator.

### reference-meadows-thinking-in-systems.md

7 sections · study · text. The UK edition has 7 numbered chapters. The appendix is separate.

Seven chapters and the appendix contribute stock and loop distinctions, eight traps and twelve ordered points of intervention. The direction of a change and its failure conditions warrant several small comparisons. Diagram reproduction would add little to the decisions. Separated furnace saturation from inventory oscillation and showed how newly visible information can intensify depletion.

### reference-meadows-randers-limits-to-growth.md

8 sections · study · text. The Earthscan UK printing has 8 numbered chapters. The two appendices do not increase this count.

Eight chapters, World3-03 revisions and controlled comparisons need a linked account of changing limits, costs and timing. Each major run earns its place by changing the mechanism or comparison. Full equations and numerical output tables would go beyond the explanatory use. Corrected the supplied printing and distinguished the shifting crisis mechanisms from the timing comparison.

### reference-bessis-mathematica.md

19 sections · study · text. The English translation has 19 numbered chapters, followed by A Mathematical Awakening and an epilogue.

Nineteen chapters plus the closing essays justify space for a tactile definition, a numerical case, conversation tactics and the previously missing later practices. The full geometric constructions and neural speculation are outside this learning focus. Recovered how to correct the tactile definition, both directions of checking and concrete practices from the later chapters.

### reference-hadamard-mathematicians-mind.md

9 sections · study · text. The source numbers chapters I–IX. Final Remarks, two appendices and the later preface are separate.

The nine chapters and two appendices require several voices to remain distinguishable. Contradictory testimony, a geometric premise and the relay from one result to another need room. Full proofs and a physiological account are unnecessary. Restored disagreement over aesthetic selection, opposing fatigue reports and what the omnibus story cannot establish.

### reference-arthur-nature-of-technology.md

11 sections · study · text. The source contents have 11 numbered chapters, excluding front matter and end matter.

The eleven chapters join recursive design and domain choice to change in collective opportunity. Several paired cases are needed to distinguish novelty, replacement, deepening, adoption and renewed incentives. Keep all six events and the nested printer episode, without the extended historical catalog. Replaced cross-book commentary with source cases for physical modularity, mutual adaptation and price feedback.

### reference-arthur-increasing-returns.md

10 sections · study · technical. The collection has 10 numbered essays, including the coauthored chapters 3, 5, 9 and 10.

Ten technical essays vary decision rules, population structure and what can converge. The coauthored information study, urn conditions and switching market need separate assumptions, counterexamples and a worked mapping. Full proofs and pricing formulas would exceed the scope of model comparison. Recovered the effects of stopping rules and bounded gains, a failed calibration case and the scope of the vertex result.
