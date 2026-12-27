# What this expert needs to load

The [work-by-work review](depth-review-2026-12-27.md) documents the questions, evidence and limits. The [earlier allocation](allocation-2026-12-27.md) supplies the comparison point. Both reviews took place on 27 December 2026.

The [core](../SKILL.md) costs about 4,559 tokens, including 2,740 before the loading guide after front matter and 1,629 from the guide onward. Keep the distinction between abstraction, implementation and use. The routing table justifies each source choice. Individual derivations and failure cases stay in the source files.

The 21 files together changed from 49,077 to 106,294 body tokens and from 52,995 to 110,259 whole-file tokens. A consultation loads the selected files only. Against the whole-file comparison, 19 fall below, 2 within and 0 above.

## Two different comparisons

Body estimates use the same script-density estimator on both snapshots, excluding front matter, standalone headings, marked opening bibliographic fields and table rules. Inline evidence and examples remain. The earlier editorial body ranges are retained unchanged to expose deviations. They were judgments made during the earlier review and supply no independent test of sufficiency. Whole-file estimates include all text. Actual host tokenization may differ.

The Books-to-Skill-Refs comparison uses the table of contents. The estimate adds 2,250 for study or 1,700 for reference to (1,050 + 1,500 × √sections) multiplied by 1 for study or 0.55 for reference and by 1.45 for technical material or 1 for prose. The band extends 10% either way. Its historical fit used five English narrative works at study depth. It provides a reason to inspect omitted material. It cannot decide whether the expert can answer a difficult question. A dash indicates that no defensible section input was available.

| File | Sections | Earlier body range | Body before → now | Whole before → now | Whole-file band | Position |
|---|---:|---:|---:|---:|---:|---|
| [agre-computation-and-human-experience](../references/reference-agre-computation-and-human-experience.md) | 14 | 1,600–2,400 | 1,913 → 3,878 | 2,062 → 4,027 | 10,720–13,102 | below |
| [agre-rosenschein-interaction-agency](../references/reference-agre-rosenschein-interaction-agency.md) | 22 | 2,700–3,800 | 2,938 → 5,406 | 3,325 → 5,793 | 12,577–15,372 | below |
| [weizenbaum-computer-power-human-reason](../references/reference-weizenbaum-computer-power-human-reason.md) | 10 | 1,500–2,300 | 1,941 → 3,917 | 2,077 → 4,053 | 7,239–8,848 | below |
| [suchman-human-machine-reconfigurations](../references/reference-suchman-human-machine-reconfigurations.md) | 15 | 1,400–2,300 | 1,622 → 3,707 | 1,785 → 3,870 | 8,199–10,020 | below |
| [lee-seshia-embedded-systems](../references/reference-lee-seshia-embedded-systems.md) | 17 | 2,000–3,000 | 2,416 → 5,791 | 2,582 → 5,957 | 11,466–14,014 | below |
| [mackenzie-mechanizing-proof](../references/reference-mackenzie-mechanizing-proof.md) | 9 | 1,500–2,400 | 1,839 → 3,999 | 1,993 → 4,153 | 7,020–8,580 | below |
| [clark-natural-born-cyborgs](../references/reference-clark-natural-born-cyborgs.md) | 8 | 1,300–2,100 | 1,594 → 3,739 | 1,745 → 3,890 | 6,788–8,297 | below |
| [lee-plato-and-the-nerd](../references/reference-lee-plato-and-the-nerd.md) | 12 | 1,500–2,600 | 2,091 → 4,378 | 2,249 → 4,537 | 7,647–9,346 | below |
| [lee-coevolution](../references/reference-lee-coevolution.md) | 14 | 1,450–2,400 | 2,029 → 4,260 | 2,176 → 4,407 | 8,021–9,804 | below |
| [brooks-design-of-design](../references/reference-brooks-design-of-design.md) | 28 | 1,800–2,600 | 2,118 → 4,722 | 2,277 → 4,880 | 10,114–12,361 | below |
| [wiener-human-use-human-beings](../references/reference-wiener-human-use-human-beings.md) | 11 | 1,250–2,300 | 1,494 → 3,955 | 1,668 → 4,146 | 7,447–9,102 | below |
| [brooks-mythical-man-month](../references/reference-brooks-mythical-man-month.md) | 15 | 1,550–2,500 | 1,890 → 4,707 | 2,050 → 4,880 | 8,199–10,020 | below |
| [smith-reckoning-and-judgment](../references/reference-smith-reckoning-and-judgment.md) | 13 | 1,500–2,400 | 1,718 → 4,355 | 1,862 → 4,498 | 7,837–9,579 | below |
| [simon-sciences-of-artificial](../references/reference-simon-sciences-of-artificial.md) | 8 | 1,500–2,600 | 1,893 → 5,010 | 2,056 → 5,182 | 6,788–8,297 | below |
| [winograd-flores-computers-and-cognition](../references/reference-winograd-flores-computers-and-cognition.md) | 12 | 1,500–2,300 | 1,815 → 4,992 | 1,978 → 5,156 | 7,647–9,346 | below |
| [meadows-thinking-in-systems](../references/reference-meadows-thinking-in-systems.md) | 7 | 2,350–3,300 | 2,881 → 5,619 | 3,077 → 5,815 | 6,542–7,995 | below |
| [meadows-randers-limits-to-growth](../references/reference-meadows-randers-limits-to-growth.md) | 8 | 2,350–3,400 | 3,136 → 6,600 | 3,354 → 6,818 | 6,788–8,297 | within |
| [bessis-mathematica](../references/reference-bessis-mathematica.md) | 20 | 2,050–3,000 | 2,595 → 5,868 | 2,815 → 6,096 | 9,007–11,009 | below |
| [hadamard-mathematicians-mind](../references/reference-hadamard-mathematicians-mind.md) | 9 | 2,000–3,100 | 2,485 → 5,848 | 2,711 → 6,074 | 7,020–8,580 | below |
| [arthur-nature-of-technology](../references/reference-arthur-nature-of-technology.md) | 11 | 3,050–4,500 | 3,892 → 7,677 | 4,096 → 7,881 | 7,447–9,102 | within |
| [arthur-increasing-returns](../references/reference-arthur-increasing-returns.md) | 10 | 3,800–5,200 | 4,777 → 7,866 | 5,057 → 8,146 | 9,585–11,715 | below |

## Why the space is used this way

The earlier body range remains visible even where a worked inference or an exception requires more space. Each entry identifies the material worth keeping and the boundary of the treatment. A synthesis file reuses evidence credited under its contributing works.

### agre-computation-and-human-experience

Study depth, technical. Body above the earlier range. The source contents number 14 chapters through Discourse and Practice.

An objection can block a move while its own support can be contested. A fast reused circuit can coexist with costly construction and a simulated pause. The generative claim is independently testable. Brightness only counts outdoors. Both time claims can lapse. Even a continuing compound action needs fresh adoption each cycle. Selected bodies across all chapters. No replications of the RA traces, unrestricted transfer, or experimental attribution to human vision.

### agre-rosenschein-interaction-agency

Study depth, technical. Body above the earlier range. The source volume has 17 contributions and 5 closing reviews. The comparison counts all 22. The reference distills the 17 contributions.

Each research paper now has a traceable condition or mechanism, including why a scarce container restores scheduling, how orientation stores state and when a zero bit fails to establish absence. Restricted starts recur indefinitely with fair ties. Phase pooling needs independent observations above half accuracy at each state under stable error laws. For RULER, intersect broad bounds with the tighter consequences of known actions. All 17 contributions sampled, five reviews identified and omitted. Numeric experiments and long proofs were not reproduced. Use volume pages, as journal pagination restarts.

### weizenbaum-computer-power-human-reason

Study depth, text. Body above the earlier range. The historical contents inspection identified 10 chapters in the matching PDF. The Markdown has only page markers.

A failed association can help a memory model. Inability to verbalize a skill leaves demonstration available. An aid to reflection does not by itself answer a question about substitution. Irreversibility raises a distinct inquiry about need and alternatives. Omissions, intrusions from the intervening list and rapid recovery give separate targets for a model of recall. The Markdown has no usable body. Selected pages were read through OCR of the matching PDF. No exact quotations, numerical validation of psychology or claim of reading omitted pages.

### suchman-human-machine-reconfigurations

Study depth, text. Body above the earlier range. The second edition numbers 15 chapters in addition to its opening introduction.

The four-column transcript distinguishes detection from inference. An unsensed question can receive a timely picture. A responsive installation can deliberately leave intent open. Scope and responsibility change with the chosen boundary. Sequence VIII contrasts a request to identify the object with the designer’s explanation of purpose. It tests the apparent responsiveness in VII. Sampled all chapters in the second edition. The extracted text can flatten tables and omit images. The sequence reading follows the author’s analysis. No access to the original recordings.

### lee-seshia-embedded-systems

Study depth, technical. Body above the earlier range. The second edition, version 2.2, numbers 17 chapters across modeling, design and analysis.

The source now distinguishes absence from zero, sampling from quantization, inheritance from ceiling, trace inclusion from simulation, strong until from indefinite holding, and feasible paths from credible costs. Hardware assumptions accompany schedulability. A successor due at 3 takes one unit. The worked schedule now distinguishes the utilization bound, backward ordering and backward adjustment of deadlines. Selected primary readings across chapters 1–16 and appendix roles. Chapter 17 remains at its existing high-level scope. No operational security material, hardware measurements, assignment solutions or experimental verification of the physical system.

### mackenzie-mechanizing-proof

Study depth, text. Body above the earlier range. The source contents list 9 main chapters on the development and use of mechanized proof.

Formality and mechanization can vary independently. A report of a lemma may leave its instantiation unavailable. A changing population of deployed projects complicates claims about verification and dependable operation. Thomas defended a broader standard. Translation and coverage still require evidence. The dispute ended without a hearing. The different-median example remains sound. The book is a historical study. Procurement and evaluation are the new focus for the security chapter. No present-day safety, software, or tool assurance claims.

### clark-natural-born-cyborgs

Study depth, text. Body above the earlier range. The supplied Oxford edition has 8 numbered chapters.

A symbol can reorganize later unaided comparison. A sketch can change what is seen. A remote viewpoint depends on temporal correlation, while a narrative identity depends on continuing projects. Trail reinforcement and mutually weighted authority have different inputs. The nearer route gets its second marking sooner. Depletion can shift traffic. A record of shared purchases need not favor short distances. The edition contains projections and thought experiments as well as reports. No current clinical, product or algorithm-performance claims. Citations to studies remain mediated by Clark.

### lee-plato-and-the-nerd

Study depth, text. Body above the earlier range. The contents number 12 chapters. Nested sections such as §10.3 are part of their chapters.

The reader can follow equality through a circuit and its instruction, see why operating time disappears, distinguish net information gain from differential entropy, and identify three ways a deterministic forecast can fail. The exact velocities reconstructed from three pairwise impacts reproduce the printed approximations. The calculation preserves momentum and energy while selecting a direction. Selected chapter readings and examples. Technical predictions and reflections on physics are those of the author. No independent verification of legacy devices or interpretation of a physical continuum.

### lee-coevolution

Study depth, text. Body above the earlier range. The MIT Press edition has 14 chapters through the discussion of coevolution.

The cache has a defensible performance measure while collective understanding lacks one. The switching game isolates how a first mover can lose the ability to respond. The policy question remains open. Eduardo reaches being1. Pablo can then choose tock while Eduardo can only emit tick. The existing switch of leader already distinguishes the two tests. Single-voice exposition of Lee’s examples and conjectures. The book’s illustrations are historical, without current clinical recommendations or formal conclusions about consciousness. No new protocol treatment.

### brooks-design-of-design

Study depth, text. Body above the earlier range. The six parts contain 28 numbered chapters, including 7 cases in chapters 21–27 and recommended reading in chapter 28.

The sequence from changing goals to design alternatives and constraints is recoverable, with tests that expose different failures and contrary experiences of shared interfaces and shared internals. In the original delegations, two of three decide each owner’s vote. The budget exception starts strictly above ten percent. The separate route for escalation still applies. The kitchen’s listed minima sum to six inches less than the reported total on p. 302. Preserve the observed clearance change and avoid treating either aggregate as a derived result. The house system remains a proposal.

### wiener-human-use-human-beings

Study depth, text. Body above the earlier range. The revised text numbers chapters I–XI. The preface and 2025 foreword are separate.

A pair of loops can be distinguished by their behavior with and without a target. The three levels of language and the tactile speech test separate received variation from usable action. Removing the speaker’s own signal from the receiver can elicit shouting even with a working outgoing line. The twelve-word test measures a narrower skill. The historical analogies and reported device performance belong to the revised text. They do not establish current physiology, efficacy, legal standards or a present-day industrial forecast.

### brooks-mythical-man-month

Study depth, text. Body above the earlier range. The original 1975 edition has 15 essays. Later anniversary essays are absent.

A maintainer can distinguish a standard from an accidental implementation behavior, identify noncomparable estimates, and connect the identity of the test copy to the sort of evidence needed after modification. Two veterans reduce the remaining nine person-months to seven while the third trains new hires. Four hires would cover that estimate before repartitioning and extra testing. Original 1975 text only. Some chart labels and fractions in the scan are noisy. Use ratios independently legible in prose and do not reconstruct the schedule chart or import later reassessments.

### smith-reckoning-and-judgment

Study depth, text. Body above the earlier range. The MIT Press edition numbers 13 chapters. Sections 12a–c belong to a single chapter.

The account distinguishes effective operation, grounded interpretation and commitment, and explains why a false report, an apparently impossible event and a failing ontology demand different responses. The same local result can accompany a different destination. The reference now asks what would connect this write to the intended object. The typology and assessment concern Smith’s 2019 argument. The chapter on constructing judgment remains exploratory and supplies no test of present-day systems.

### simon-sciences-of-artificial

Study depth, text. Body above the earlier range. The third edition has 8 chapters. The 2019 reissue adds a separate introduction.

Moves from representation to feasible procedure are explicit, including how a search branch can be worth pursuing yet yield an unacceptable artifact and why an aggregate may remain usable when details cannot be forecast. The designer can abandon a route after paying for the search. The existing discussion separates the value of more information from that of the finished road. Historical laboratory parameters and conjectures about evolution remain illustrative. No general algorithm for finding a useful representation follows from the successful puzzle reformulations. The broad billiard illustration is omitted because it supplies no general criterion for chaos.

### winograd-flores-computers-and-cognition

Study depth, text. Body above the earlier range. The supplied Addison-Wesley contents number chapters 1–12. Subsections and front matter are excluded.

The reader can see when naming a server intrudes, when it enables a remedy, how a store’s commitments can be reconfigured, and why formal design work creates distinctions and responsibility. Retrying and choosing a different server for forwarding require different terms. The existing example already changes the vocabulary with the available action. Only the supplied noisy English Markdown is available. Numbered sections and substantive body paragraphs support the additions. A July 1985 preface does not establish the printing date. Some labels and hyphenation are unreliable.

### meadows-thinking-in-systems

Study depth, text. Body above the earlier range. The UK edition has 7 numbered chapters. The appendix is separate.

The reconstructed 17.27°C equilibrium follows from bounded proportional heating. The order response is distinguished from perception and delivery, including an internal baseline discrepancy. The fishery and field compare changes in profitability with physical renewal. The appendix adds the whole discrepancy in figure 32 and divides by the response delay in figures 34–36. The chapter conflict remains explicit. The equilibrium is an editorial calculation from the model. The baseline caption and rules are not silently reconciled. Some nonlinear curves are graphical only. No full simulation replication, historical policy verification or claim of empirical forecasting.

### meadows-randers-limits-to-growth

Study depth, text. Body above the earlier range. The Earthscan UK printing has 8 numbered chapters. The two appendices do not increase this count.

Explains how to compare plotted variables and separate a true trigger for technological change from a descriptive index. Contrasts the limiting experiment with subsequent runs and follows external cases through pressure, signal, delayed response and redistributed impact. The summary indicators report outcomes. The reference already distinguishes these from feedback and separates the 1970 baseline from the tentative sustainable value. The edition supplies the interpretations and historical anecdotes. The published figures, proxy choices and selected assumptions were checked, without rerunning World3-03, reconstructing a CD-ROM or adjudicating later environmental data.

### bessis-mathematica

Study depth, text. Body above the earlier range. Yale 2024 PDF, contents on leaves 7–8 and numbered chapter 20 opening on leaf 215. The earlier count stopped at 19.

The original 19-section comparison was 8,855–10,822. The revised count uses 20 sections.

Restores the mirror operation and why it survives rotation, three treatments of the same sum, practice in changing viewpoint and the proof obligations that distinguish a new drawing from a different knot. The argument needs all three colors and preservation under moves connecting equivalent diagrams. The reference already identifies both obligations. The supplied 2024 English translation is the witness. The author’s exercises and testimony support an account of practice. They do not establish uniform learning effects, independently settle biographical or historical claims, or supply the full proof of invariance.

### hadamard-mathematicians-mind

Study depth, text. Body above the earlier range. The source numbers chapters I–IX. Final Remarks, two appendices and the later preface are separate.

Relates provisional search to concentrated and scattered attempts, distinguishes an idea intruding during interruption from a result after renewed work and gives a concrete reason to preserve a precise intermediate result. Common sense may allow exceptional points. Hadamard counters it with a curve lacking a tangent everywhere and contrasts a correct intuition about separation. The English volume includes distinct 1945 and 1996 voices. Historical interpretations, anecdotes and the small set of self-reports are preserved as such. No contemporary psychological verdict, neurological localization or technical continuation of historical conjectures.

### arthur-nature-of-technology

Study depth, text. Body above the earlier range. The source contents have 11 numbered chapters, excluding front matter and end matter.

Follows effects into a measuring instrument and assemblies into revised organizations. The restricted experiment with Polak shows the contribution of intermediate functions while leaving endogenous needs outside the experiment. The adder’s sixteen inputs and nine outputs identify a function. Reuse and retention alter the sampling process. The probability caution is an editorial inference. The 2009 account supplies this comparison. No rerun of the circuit experiment or independent priority determination. Some technical illustrations and long historical sequences were omitted where another case already carries the distinction.

### arthur-increasing-returns

Study depth, technical. Body above the earlier range. The collection has 10 numbered essays, including the coauthored chapters 3, 5, 9 and 10.

The next-entry probability can now be reconstructed from several choice rules. Limited private samples can support near dominance even though neither endpoint is a limit. The learning theorem, fitted behavior and pricing experiment have separate assumptions. The urn result specifies a convergence rate and leaves unstable vertices open. With sufficiently fast agglomeration growth, persistent sharing can occur on sequences of probability zero. The collection’s models and illustrative simulations are compared under their stated conditions. Several formulae are unreliable as extracted text. The p. 148 payoff exponents were checked against the rendered page. No comprehensive proof check or numerical replication.
