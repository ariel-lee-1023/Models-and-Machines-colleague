# Computer Power and Human Reason: From Judgment to Calculation — Joseph Weizenbaum
**Format**: md | **Sections**: 10 | **Depth**: study | **Type**: text
**Source condition**: W. H. Freeman, 1976. The supplied Markdown contains only page markers. This reference uses OCR recovered from the matching local PDF; locators give printed pages or chapters. OCR remains fallible.

## Mental Model (read first)

[M1,M3] Recasting a human concern as a computational problem can lose aspects of that concern. A model necessarily selects what matters, and that selection already involves purpose and judgment. Demonstrating a technique's feasibility does not decide whether its use is appropriate, who has authority to choose, or what obligations a person should retain.

## Frameworks & Structure

### Introduction: ELIZA and interpretive investment

- [M1,M3] **ELIZA and DOCTOR** (Introduction, pp. 2–7): a language-processing program combined with a script can sustain the appearance of a therapeutic conversation. Even a person familiar with the program's construction wanted privacy when conversing with it (p. 6). Knowing how a system works need not prevent emotional investment. The lesson is about how people interpret a performance and transfer authority to it; it is not evidence that the program understood their lives.
- [M1,M3] **Technique and Human Encounter** (Introduction): A parody of one therapeutic technique should not substitute for the human relationship. The objection concerns the meaning of the encounter and the commitments of the parties. It supplies no comparative evidence of clinical efficacy.

- [M1,M3] **Why begin with an apparent success?** (Introduction, p. 11). ELIZA prompts a question already present in the education of programmers. Learning a technique can give access to facts without determining what will count as a fact or which question deserves the effort. Weizenbaum sees the computer as amplifying an older tendency to regard people mechanically. The history of that tendency matters to any explanation of the response to his program.

### Chapters 1–3: Tools, formal power, and machines

- [M1,M3] **On Tools** (ch. 1): tools transform practices and how people understand themselves, as well as increasing instrumental power. Examine the activity reorganized by a tool and the dependence it creates. The existence of an available instrument does not make its associated way of framing a problem compulsory.

- [M1,M3,M4] **A tool can conserve an institution** (ch. 1, pp. 27, 31, 37). A hammer's rigidity gives it a use and excludes other uses. At an institutional scale, a new technical possibility can also close off alternatives. Postwar administrative overload could have prompted a change in the organization of services. Automating existing arrangements made them easier to continue and created a constituency for maintaining the apparatus. The proposed alternatives are historical counterfactuals. Survival of an arrangement shows what the tool enabled, without establishing that the arrangement was necessary.
- [M1,M2,M5] **Universality and Effective Procedure** (ch. 2, including pp. 65–66): universal computation concerns effectively specified procedures. Some general questions, such as deciding halting for arbitrary program–input pairs, are not algorithmically decidable. This is a formal boundary, not a proof that people can solve all such questions or that a specific task cannot be automated.

- [M1,M2] **What an effective procedure supplies** (ch. 2, fig. 2.1, pp. 46, 68). Distributing pebbles cyclically among twelve ashtrays and removing complete rounds leaves a number of occupied trays, with an empty round read as twelve. The player can produce a clock sum without understanding division. The rules determine the next move. Similarly a formal transformation can be executed on symbol shapes alone. Its preservation of an arithmetic interpretation depends on how the two systems were related. A grammatical substitution that seems to preserve the meaning of one English sentence can alter another.
- [M1,M3] **How Computers Work** (ch. 3): symbolic instructions acquire operational effects through an organized physical machine. A program's intelligible expression and the machine's execution are different objects of inquiry. Knowing the mechanics does not settle the meaning or legitimacy of the larger application.

- [M3,M4] **Calling a routine** (ch. 3, pp. 89–90, 108). A square-root worksheet is useful in a larger procedure only if each call starts it in the proper condition. The kitchen analogy supplies the missing conventions. The caller lays out ingredients in order, records their starting location and leaves a return address. The specialist finds the inputs, deposits the result at an agreed place and transfers control back. Simply assuming the worker already knows how to solve the subproblem would conceal the issue. Writing a program can expose just such a gap even though the author can still rely on other routines whose internals remain unfamiliar.

### Chapters 4–5: Abstract machines and purposeful models

- [M1,M2,M3] **Abstract and Physically Embodied Machines** (ch. 4, pp. 111–112): imagined machines can have rules that physical realizations cannot satisfy. A simulation can explore an impossible machine without realizing that machine's physical behavior. The software game has its own rules while the host still obeys physical constraints.
- [M1,M3] **Science and the Compulsive Programmer** (ch. 4): technical mastery can become detached from an external purpose and from human experience. The target of the critique is a practice organized around endless control of the machine. The portrait has no standing as a diagnostic taxonomy.

- [M1,M3] **Which end governs the work?** (ch. 4, pp. 116, 126, 131). Long hours alone do little to distinguish dedication from the conduct Weizenbaum criticizes. In the latter the ostensible problem provides an occasion to renew mastery of the machine. A world whose rules the programmer stipulates is unusually hospitable to tests of control. The danger extends to scientific work when that experience of certainty is transferred to circumstances in which the investigator has no corresponding power to set the rules.
- [M1,M3] **Theories and Models** (ch. 5, pp. 132–153): reproducing an observed input-output relation, reproducing an internal mechanism, and explaining a machine at a general computational level are different achievements. Multiple mechanisms can fit observations. Select the explanatory level needed for the question and identify what observations could distinguish alternatives.
- [M1,M3] **Essential Features and Purpose** (ch. 5): the choice of what a model excludes is governed by intended use. Neglecting air resistance can be serviceable for one falling-object question and fatal to an account of a parachute. The reverse error is to confer an incidental property of a model on its object. An optical computer could model an electronic one without showing that light is essential to computation (p. 150). Conversely, a flexible simulation could fit orbital irregularities with a fictitious turbulent medium. Matching a trajectory alone would leave the proposed cause in question (p. 151).

- [M1,M3] **A theory can change what is asked** (ch. 5, p. 142). An aerial photograph and a demographic map of the same territory support different searches. A theory similarly supplies categories for posing problems and designing observations. Its value can appear in an unexpected question raised about the description of a case, before any prediction is calculated. Judging only its stock of ready answers misses this function.

### Chapters 6–8: Psychological and linguistic claims

- [M1,M3] **Computer Models in Psychology** (ch. 6): constructing a program that exhibits an effect does not establish that human cognition uses that mechanism. Ask what the model explains, what independent observations support it, and whether a claim changes meaning as it moves between technical and ordinary vocabularies.

- [M1,M3] **Explanatory errors** (ch. 6, pp. 161–162, 167). Perfect recall of paired nonsense syllables would defeat Feigenbaum's purpose. A minimal description distinguishes a new syllable from the ones already stored. A similarly sparse cue points toward its associate. Confusion and correction lead to more detailed descriptions. A second list can interfere with the first because the descriptions overlap. Check the shape of the interference against the human observations. On retesting the first list, overt errors tend to import responses from the second. The first list usually recovers after a single retest. Across learning trials, omissions outnumber overt mistakes. A model could match the total errors and miss all three patterns.

- [M1,M3] **How general is the Problem Solver?** (ch. 6, pp. 168, 174, 180). A heuristic suggests a promising move with no guarantee of success. A particular program can employ means–ends analysis, and several programs can be consistent with the wider information-processing theory. A weakness peculiar to one program would therefore leave the theory open. The deeper scope question concerns who supplies the initial objects, the desired ones, their interpretation and the admissible operations. Treating every human predicament as already having this form gives the method much of its apparent reach.
- [M1,M3] **The Computer and Natural Language; Artificial Intelligence** (chs. 7–8): linguistic performance and problem-solving demonstrations occur within histories, bodies, and meanings that formal descriptions select only partially. A failure to perform a task by the time of writing establishes no permanent impossibility (ch. 9, p. 229). Ethical objections can survive a later technical success.

- [M1,M3] **When is the context available?** (ch. 7, pp. 187, 193–194, 200). In the detective story the clues that make a gambling interpretation of an early sentence intelligible can arrive chapters later. Nearby words alone will fail a human reader too. Winograd's blocks world supplies a restricted context in which an instruction can have a precise consequence. In ordinary speech a dinner invitation can also express longing. A representation adequate for arranging the meal may omit what matters most to the speaker. Requiring identical private imagery would rule out ordinary human understanding. The dispute concerns what degree and kind of understanding the occasion demands.

- [M1,M3] **The limit of the tacit-knowledge objection** (ch. 8, p. 208). A person unable to state how to balance a broomstick can still demonstrate the movement. A machine might learn from a demonstration, acquire information through sensing or generate intermediate procedures in the course of running. Inability to give verbal rules therefore supplies no impossibility proof. Weizenbaum's separate objections concern which experiences and commitments the resulting performance warrants attributing to the machine.

### Chapters 9–10: Comprehensibility and responsibility

- [M1,M3] **Incomprehensible Programs** (ch. 9): growth and patching can make a system difficult for its makers to understand while institutions become dependent on it. Complexity does not confer independent legitimacy. Ask whether anyone can evaluate the relevant behavior and take responsibility for continued use.

- [M1,M3] **Two meanings of heuristic** (ch. 9, p. 232). One concerns a search method inside a program. The other concerns the way the program was put together. A collection of successful patches may lack an independent theory against which to diagnose its behavior. By comparison, an established theory of the controlled process can indicate that a result is wrong and point toward the fault. A description of the algorithm alone misses this difference in the available checks.

- [M1,M3] **Which past survives the format?** (ch. 9, pp. 237–238). In Philip Morrison's account the earthquake map uses recent observations in a common format. Older observations require considerable work to reconcile. A similar number of omitted events might seem a modest statistical cost. Yet earlier work helped develop the concepts, instruments and practices that made the map possible. Reliance on the accessible record can hide that history and eventually give the selection rule authority over what counts as evidence.
- [M1,M3] **DENDRAL and MACSYMA** (pp. 229–230): Technically important achievements are possible in well-structured domains. A theory of the instrument allows the analyst to predict the spectrum for a candidate structure returned by DENDRAL and compare it with the observed one. Measurement precision limits this reverse check, and the performance claim covers only certain classes of molecules. MACSYMA manipulates mathematical expressions symbolically.
- [M1,M3] **Against the Imperialism of Instrumental Reason** (ch. 10, especially pp. 260, 265): tracing a calculation does not answer the question of a responsible choice. Feasibility does not entail obligation to implement. Research priorities and uses of talent are choices that should be open to ethical deliberation, rather than presented as irresistible technical destiny.
- [M1,M3] **Disagreement with Simon** (p. 260): Simon’s ant analogy locates much of the complexity of behavior in the environment. Extending this account to the whole person meets an objection about explanatory scope. The reason for a choice can involve a sense of obligation that no trace of instructions obeyed supplies.

- [M1,M3] **Two grounds for declining a project** (ch. 10, pp. 264, 269–270). Weizenbaum rejects substitution where respect and understanding are constitutive of the human function. A report that an encounter with a device helped someone reflect would leave that objection intact. He treats projects with partly unforeseeable, irreversible consequences separately. Here he asks whether a pressing human need can be shown and whether it can readily be met another way. The second judgment includes the cost of directing scarce human intelligence toward this project.

- [M1,M3] **Distance and responsibility** (ch. 10, pp. 276, 278, 280). A chain of sponsorship can distance an investigator from the eventual effects of the work. Weizenbaum locates a choice in the investigator's own participation, even when withdrawal would do little to change the immediate outcome. His educational argument follows the same line. Technical fluency supplies a means of expression. A student also needs substantive inquiry and the capacity to examine personal motives.

## Worked Example

[M1,M3] **The explorers and the closed machine (ch. 5, pp. 132–134).** Explorers can enter messages, inspect responses and read the machine's tapes. Only the privileged observer knows the hardware and program. An exact reconstruction would show one kind of understanding. Even a functional copy might use entirely different components. No finite series of external tests could certify that copy against every input and occasion. A response might change only on a particular Thursday in a leap year. A general account of computation could still explain versatility while missing why two languages differ in execution time. Calling one language more familiar merely labels a difference that the hidden translation procedures would explain.

## Decision Rules & Judgment

- [M1,M3] If a model claims to capture a person, ask which concerns its variables exclude and who decided they were inessential.
- [M3] If implementation is justified by “it can be done,” request a reason for doing it and identify the person or institution making that choice.
- [M1,M3] If an impressive result has a bounded domain with independent checks, acknowledge that achievement without expanding its scope.
- [M3] If dependence makes replacement difficult, treat that as a governance problem to address, not evidence that the system's authority is deserved.

## Key Takeaways

1. [M1] Behavioral resemblance does not establish an identical mechanism or human significance.
2. [M3] Model selection already contains judgment about purpose.
3. [M3] Technical power leaves the responsibility to choose intact.
