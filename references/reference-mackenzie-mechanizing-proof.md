# Mechanizing Proof: Computing, Risk, and Trust — Donald MacKenzie
**Format**: md | **Sections**: 9 | **Depth**: study | **Type**: text
**Edition**: MIT Press, 2001. Locators use chapter numbers and named cases.

## Mental Model (read first)

[M1,M3,M4] Knowledge of and trust in computer systems involve formal verification, mechanized mathematical proof, and the practices through which their results are accepted. Deduction can be powerful without eliminating reliance on people, tools, institutions, and physical machines. Follow what a proof actually establishes and how its authority travels into practice; the sociology of acceptance neither invalidates a theorem nor certifies a realization.

## Frameworks & Structure

### Chapters 1–2: Knowing and engineering programs

- [M1,M3] **Knowing Computers** (ch. 1): testing, mathematical reasoning, testimony, and practical experience provide different grounds for belief. The sheer number of possible executions limits exhaustive testing; formal reasoning requires an explicit target and assumptions. Compare their contributions to a particular claim instead of demanding that one method answer every question.

- [M1,M3] **The trustworthy agent** (ch. 1, pp. 3, 12). A long record of operation can leave a fault dormant. Confidence in a practitioner can draw on membership requirements and professional discipline extending beyond any personal acquaintance. Confidence in a mathematical result can likewise depend on other people's examination. Replacing that examination with a mechanical check of each inference changes the agent on whose performance the conclusion depends. It also requires an argument in a form the new agent can check.
- [M1,M3] **Boardwalks across the Tar Pit** (ch. 2): the software crisis prompted managerial, methodological, and mathematical responses. Program proof establishes a relation between a formal program description and a specification. Whether the specification expresses what users need is an additional question.

- [M1,M3] **Reliability growth** (ch. 2, p. 43). Record the effort or time between observed failures as faults are located, corrected and the system tested again. A model drawn from earlier development histories estimates when the failure probability has become sufficiently low. The inference depends on the comparability of the histories and on what repairs do to the population of faults. A correction can introduce a new fault. This is evidence for a development decision, with a different warrant from deduction.

- [M1,M3] **From assertions to partial correctness** (ch. 2, pp. 51–55, 60). Floyd attaches assertions to points on a flowchart so that a command's effect can be checked against what must hold next. Hoare expresses the claim directly about a program. Given the precondition, the postcondition holds if execution terminates. Termination still needs its own argument. The proposed verifying compiler would attempt to establish assertions supplied with the program. Even success on that task would leave Naur's concern about the relation between a mathematical description and the world.

### Chapters 3–4: Proof by and with machines

- [M1,M3] **Artificial Mathematicians?; Resolution** (ch. 3): automated theorem proving combines logical representations, inference rules, and search. Logical capability does not make search tractable or determine mathematical interest. Distinguish a proof's validity, the process of finding it, and its usefulness to a community.

- [M1,M3] **Finding a contradiction** (ch. 3, pp. 71, 79–81, 85, 96). A resolution prover receives the axioms and the negation of a conjecture. Unification substitutes terms so that a pair of clauses admits the inference. A systematic complete search can eventually expose a contradiction when the conjecture follows. Removing choices among inference rules leaves choices among pairs. Combining a great deal of work in a single machine-oriented step can also make its significance harder for a reader to see. Human problem solving, discovery of promising conjectures and efficient proof checking were distinct aims among the pioneers.
- [M1,M3] **Eden Defiled; Four-Color Proof** (ch. 4): the Appel–Haken case altered the relationship between mathematical argument, computation, and surveyability. Appel and Haken's discharging procedure produced an unavoidable set of configurations. The part credited to Appel, Haken and Koch described how programs checked reducibility for each member. The former could be checked by hand with sustained effort, the mass of reductions practically could not. Confidence in the two parts rested on different forms of inspection.

- [M1,M4] **Why local recolorings were insufficient** (ch. 4, pp. 112, 115, fig. 4.13). Kempe sought to recover an arbitrary map by removing patches in reverse order while preserving the ability to color it. In the five-neighbor case one color swap can remove one troublesome red neighbor and a different swap the other. Heawood's example gives the two affected regions a common border. Performing both swaps would leave adjacent countries red. The counterexample defeats a step in the argument while leaving the conjecture open.

- [M1,M3] **A result that could not be audited backwards** (ch. 4, pp. 125–126, fig. 4.16). A single positive reducibility result for the horseshoe would have supported a strikingly short argument. Recalculation contradicted the earlier classification. With the original printouts gone, later testing of the program could not decide whether a record from an earlier version, a machine fault or something else had been responsible. A fresh result answered the mathematical question under investigation without reconstructing the history of the first one.

### Chapter 5: Security models and excluded channels

- [M1,M3,M4] **Bell–LaPadula; Trusted Subjects; Covert Channels** (ch. 5): a formal security policy requires a defined information-flow world. Practical systems can need privileged exceptions and can communicate through channels not represented in that world. Verify which flows the proof covers and which mechanisms remain outside it.
- [M1,M3] **System Z** (ch. 5): McLean's challenge showed how a system could satisfy a formal account yet violate the security intuition it was supposed to express. Debate and model revision exposed disagreements about assumptions and policy. This is a specification-adequacy issue, not automatic evidence that the deduction was erroneous.
- [M3] **Evaluation Institutions and Markets** (ch. 5): evaluation requirements, development cost, secrecy, and the size of a market shape which verified systems get built. A strong mathematical technique does not guarantee adoption, and adoption does not itself validate a stronger technical claim.

- [M3,M4] **A procurement loop** (ch. 5, p. 193). Buyers could state ambitious requirements and later waive them in favor of a cheaper or more recent product. A long evaluation increased the risk that the product would be dated at release. When Honeywell reconsidered SCOMP on a newer platform, the expected additional market for the higher rating looked too small to justify repeating the formal work. Changing expectations of demand thereby affected which assurances were available to future purchasers.

### Chapter 6: Competing critiques

- [M1,M3] **Social Processes** (ch. 6): Understandable arguments are checked, reused, corrected, and accepted through social practices [DeMillo, Lipton, and Perlis, as discussed in ch. 6]. A large formal derivation can be difficult to integrate into such practices. This disputed objection concerns acceptance practices; it does not demonstrate logical invalidity.
- [M1,M3] **Category Mistakes** (ch. 6): A formal mathematical object and a causally operating physical program require different warrants (Fetzer's objection). Even perfect social agreement on a derivation leaves open whether the actual device realizes the description.

- [M1,M3] **The critics disagree about the very check** (ch. 6, pp. 208, 213, 218). A reply to the social-process criticism compares a large proof to compiler output. The artifact can be useful without line-by-line reading if the translator or checker deserves trust. Fetzer accepts mechanized syntactic checking within pure logic while objecting to the step into empirical claims. Watters, in turn, questions whether manipulating strings captures the mathematical practices he learned from people. An answer defending the reliability of the checker addresses only one strand of the dispute.

### Chapters 7–8: Machines and trusted mechanisms

- [M1,M2,M3,M4] **SIFT; Clock Synchronization; Byzantine Faults** (ch. 7): fault-tolerant control depends on assumptions about components, clocks, and communication. Mathematical treatment of severe fault behavior can clarify what a system tolerates. A physical implementation must still meet the relevant timing and failure assumptions.

- [M2,M4] **The median presumes a common report** (ch. 7, pp. 229–230). With two good clocks and a single common faulty reading, the middle reading stays between the good ones. In the stronger fault model the two good processors may receive different reports. Each can then see its own reading as the median, make no correction and drift farther from the other. The issue lies in the relation among observations. Proving the arithmetic fact about one triple cannot establish that each participant has the same triple. SIFT also used a hierarchy of specifications to make the large conformance claim intelligible in stages.
- [M1,M3] **VIPER** (ch. 7): disputes about a verified microprocessor involved which design levels were connected by proof and which relied on other evidence. Identify every correspondence step from specification through circuit description to fabricated hardware. “Verified chip” is too broad unless those boundaries are supplied.
- [M1,M3] **Pentium Division and Industrial Model Checking** (ch. 7): a concrete arithmetic fault can change commercial and engineering attitudes toward assurance. The historical case shows how mathematical concerns become consequential through actual use and trust; it does not supply current defect rates or a universal hierarchy of verification tools.

- [M1,M3] **What made model checking attractive** (ch. 7, pp. 252–254). Represent behavior by a finite transition graph and the specification by a temporal formula. A failed check can yield an execution exhibiting the violation. This made the approach useful in debugging even to engineers unwilling to certify the entire design. Simplification can preserve every genuine counterexample while adding spurious ones. Establish that the reported execution belongs to the original design before using it as a diagnosis. One hybrid strategy uses a prover to divide a larger obligation into parts suitable for model checking.
- [M1,M3] **Logics, Machines, and Trust; LCF** (ch. 8): proof assistants embody particular logics and implementation strategies. In Edinburgh LCF, a value of ML type `thm` is an axiom or results from applying an inference rule to existing theorems. Users can compose tactics that reduce a goal to subgoals. Such a recipe still has to produce theorem values through the permitted operations. Dependability at this level rests on the encoding of the axioms, the inference rules and the type checker. This protects derivability relative to the chosen axioms, which can themselves be user supplied.

- [M1,M3] **A proof object and a commentary** (ch. 8, pp. 264, 291). Boyer and Moore initially sought to automate creative aspects of inductive reasoning. Their prover could report that it used a lemma without recording the substitution that made the lemma applicable. A useful commentary can therefore fall short of the record of elementary inferences an independent checker would need. Storing that record was expensive. Whether a complete proof object survives is a question about the particular tool and version.

- [M3,M4] **Evaluation changes the tool** (chs. 1 and 8, pp. 20, 298). A convention among academic users about permitted assumptions gave evaluators little basis for judging a large external submission. In the reported HOL development, restricting what the checker itself could accept displaced work previously left to inspection of individual proof scripts. The organization asking for assurance helped shape the mechanism on which the assurance rested.

### Chapter 9: Proof cultures and dependability

- [M1,M3] **Machines, Proofs, and Cultures** (ch. 9): dependability develops through technical practices and institutions that make claims inspectable and errors corrigible. Explain what changes the grounds for trust, not merely whether a system carries an assurance label. Formal rigor and social organization are interacting parts of this explanation.

- [M1,M3,M4] **The Hoare paradox** (ch. 9, pp. 302–305). Why did many deployed programs function tolerably well despite the scarcity of direct verification? Candidate explanations include the indirect influence of theory on structured programming, cheaper hardware that made some risky optimizations unnecessary, experienced groups able to review one another's work and cancellation of troubled projects before deployment. The last possibility changes the sample. Turnover, schedule pressure and lost test records can also erode the benefits of experience. These are conjectures about a historical record.

- [M1,M3] **Formality and mechanization vary separately** (ch. 9, pp. 307, 311, 318, 325–326). In cleanroom review a group can press an argument until the reviewers are convinced. Dijkstra's calculational ideal calls for explicit formal rules while leaving the work to a person. A mechanized derivation answers a further demand for an independently enforceable discipline. For Robinson the surviving problem was intelligibility. In the mutilated chessboard argument each domino must cover one square of each color, while the two removed corners share a color. The invariant makes the impossibility visible without enumeration.

- [M1,M3] **Where certainty increases** (ch. 9, p. 334). Some of the strongest public descriptions of VIPER came from people selling or reporting the technology. A participant closest to the proof drew attention to its limits. Tracing which qualifications disappear between proof production and publicity is part of establishing what a public assurance actually warrants.

## Worked Example

[M1,M3,M4] **Where did the VIPER proof end? (ch. 7, figs. 7.6–7.7, pp. 248–251).** The intended chain ran from instruction specification through the major-state machine and block model to the logic gates. RSRE had a hand proof at the top and used intelligent exhaustive simulation for individual blocks below. Where the block specification made certain inputs irrelevant, the simulation could group many test cases together. Cambridge's Avra Cohn repeated the upper proof in HOL and attempted a direct link from specification to block model. Arithmetic obligations remained outside that mechanized proof. RSRE reported hand proofs for them. Cohn disputed whether the simulation constituted formal proof, and Brock and Hunt questioned whether the grouped tests covered every case. Brock and Hunt also challenged the translations between formalisms. They counted only mechanized proof as formal. Martyn Thomas defended the kind of argument accepted in ordinary mathematics and engineering. Charter Technologies, a licensee, went bankrupt before a hearing could test its allegation of misrepresentation. Accepting a wider standard would still leave the coverage objection to answer. The lowest description in the chain was a model of the circuit, while the behavior of manufactured silicon required empirical evidence.

## Decision Rules & Judgment

- [M1,M3] A correctness claim needs the description under proof, the specification it meets, the assumptions of the logic and the correspondence still to be shown.
- [M1,M3] When a verified system disappoints, distinguish wrong specification, missing environment behavior, failed realization, and flawed deduction.
- [M3,M4] When trust is delegated to a checker, identify its trusted base and the people responsible for maintaining that base.
- [M3] When verification adoption fails, inspect institutional and economic conditions alongside mathematical strength.

## Key Takeaways

1. [M1,M3] A proof's scope must survive the move into an assurance claim.
2. [M4] Omitted channels and component assumptions matter to the whole.
3. [M3] Mechanization reorganizes trust; it does not eliminate it.
