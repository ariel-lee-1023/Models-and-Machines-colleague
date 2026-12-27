# Computational Theories of Interaction and Agency — edited by Philip E. Agre and Stanley J. Rosenschein
**Format**: md | **Sections**: 22 | **Depth**: study | **Type**: technical
**Edition**: MIT Press, 1996; contributions reprinted from Artificial Intelligence 72–73 (1995).
**Coverage**: Seventeen substantive contributions below; five concluding book reviews excluded. Locators are the volume's printed start pages, not the journals' restarted pagination. Cleaner text from the matching PDF supplements fragmented Markdown. This is a conceptual methods reference, not a reproduction of algorithm proofs.

## Mental Model (read first)

[M1,M3,M4] A simple controller may succeed because the environment reliably provides the information needed to act. What can the agent sense now? Which conditions does its own activity maintain? What must it remember? Logical specifications, dynamic programming, dynamical systems and situated control give different accounts of how much representation the work requires.

## Frameworks & Structure

### 1. Agre — Computational research on interaction and agency (p. 1)

- [M1,M3,M4] **Principled Characterizations of Interaction; Toast**: explain living agents or design artificial ones by analyzing how they are involved in environments. A simple mechanism can exploit structure that an isolated-agent account overlooks. Toast's breakfast-making case directs attention to task and material regularities; its simplicity is conditional on that setting.

### 2. Arbib and Liaw — Sensorimotor transformations (p. 53)

- [M1,M3,M4] **Action-Oriented Perception; Schemas; Cooperative Computation**: perceptual and motor schemas coordinate approach, avoidance, detours, and planning. Schema-level organization and neural implementation are different explanatory levels. A biological analogy supplies design hypotheses, not evidence that a robot implements the same biological mechanism. Preserve the relation between function and structure when transferring an idea.

### 3. Barto, Bradtke, and Singh — Real-time dynamic programming (p. 81)

- [M1,M2,M3] **Real-Time Dynamic Programming (RTDP) and asynchronous updates** (§§6.1–6.2): between consecutive decisions, update the estimated cost of the state just visited and optionally those of other states. Act greedily on the latest estimates, giving every tied action continuing opportunities. An all-states convergence result requires continuing updates throughout the state space. Under the unrestricted trial scheme each state starts infinitely many trials with probability one. Interrupt the update at the boundary so a trainer’s reset never contributes to the cost. For the discounted problem this yields convergence with probability one from any initial estimates (theorem 1). Optimal actions can still alternate. The result gives no processor deadline.
- [M1,M2,M3] **Restricted starts in stochastic shortest paths** (§§5.3 and 6.2, theorem 3): an absorbing goal usually prevents all states from remaining mutually accessible. With trials restricted to designated starts, a state is relevant if some optimal policy can reach it from one of them. For the undiscounted result, initialize goal costs to zero and never overestimate initial costs. Every non-goal action must have positive cost and some policy must lead eventually to a goal from every state with probability one. Then optimal values and behavior on the relevant states can emerge with probability one without continuing to update every irrelevant state. The savings depend on how widely the search branches.
- [M1,M3] **Markovian Decision Problems; Discounted Cost**: in the discounted formulation, a policy is assessed by expected accumulated cost with discount factor strictly between zero and one. The recurrence exploits the modeled state structure. Before using its conclusion, establish that the state carries the relevant history and that the objective reflects the task; optimization cannot repair a misframed cost function.

### 4. Basye, Dean, and Kaelbling — Learning dynamics (p. 139)

- [M1,M2,M3] **System Identification; Perceptual Errors**: infer deterministic finite-state dynamics from action/observation sequences while distinguishing errors in observing outputs from errors in knowing which actions occurred. Exploration affects the evidence obtained. A learned deterministic model and noisy observations are compatible; apparent randomness does not alone identify which source of uncertainty is present.

### 5. Beer — A dynamical systems perspective (p. 173)

- [M1,M3,M4] **Coupled Dynamical Systems; Adaptive Fit**: model agent and environment as interacting dynamical systems, and assess whether their joint trajectories satisfy a constraint. The walking example locates behavior in their coupling. An agent's isolated dynamics do not by themselves establish performance after a change in body, terrain, or coupling.

### 6. Donald — On information invariants in robotics (p. 217)

- [M1,M3,M4] **Information Invariants; Sensor Reductions**: compare task requirements across internal state, collaborating agents and communication, environmental modifications, sensing, and computation. A reduction relates sensor systems under specified transformations of these resources. Intelligence can be redistributed across the arrangement; replacing one resource is not necessarily a free saving.

### 7. Hammond, Converse, and Grass — Stabilization of environments (p. 305)

- [M1,M3,M4] **Stabilization; FIXPOINT**: agents can modify environments so that useful conditions recur, rather than only adapting themselves to a given world. Examine the acts that establish and preserve those conditions and the cues that trigger them. A supposedly robust mechanism may actually rely on a stabilized workspace; performance should include the work of producing that workspace.

### 8. Hayes-Roth — Adaptive intelligent systems (p. 329)

- [M1,M3,M4] **AIS Niches; Dynamic Control Plans; Meta-control**: tasks, resources, context, and performance criteria vary within a niche. Adapt perception, reasoning tasks, methods, and global control accordingly. Explicit control plans guide choices among situation-triggered behaviors. This is an important counterweight to any claim that situated approaches uniformly reject plans.

### 9. Horswill — Analysis of adaptation and environment (p. 367)

- [M1,M3] **Conditional Optimizations**: an environmental constraint licenses a transformation into a more efficient mechanism with equivalent behavior under that constraint. Post-hoc analysis can reveal what a working robot relies on and why it fails elsewhere. A transformation may transfer to another design that meets its condition. This retrospective account does not automatically synthesize an agent for an arbitrary new task.

### 10. Kirsh — The intelligent use of space (p. 397)

- [M1,M3,M4] **Three Uses of Space**: arrangements can simplify choice, simplify perception, or simplify internal computation. Cooking, assembly, packing, and Tetris illustrate spatial action as part of thinking. A movement that seems redundant relative to physical progress may reduce cognitive difficulty. Evaluate the combined cost of action and reasoning before optimizing the movement away.

### 11. Lespérance and Levesque — Indexical knowledge and robot action (p. 435)

- [M1,M3,M4] **Indexical vs. Objective Knowledge**: knowing an object's position relative to oneself can suffice to act without knowing its absolute coordinates. A modal logic can specify these knowledge prerequisites and effects without presupposing a complete detached world model.

### 12. Lyons and Hendriks — Exploiting patterns of interaction (p. 483)

- [M1,M3,M4] **RS Process Algebra; Reaction Construction**: analyze a procedural environment model to derive useful context-sensitive action descriptions, including servo-like ways of exploiting dynamics. These feed an Interval Temporal Logic planning framework. The resulting actions depend on the modeled dynamics and cannot be transferred by retaining their names alone.

### 13. Rosenschein and Kaelbling — Representation and control (p. 515)

- [M1,M2,M3,M4] **Situated-Automata Theory**: describe what computational states indicate about an environment using a rigorous semantic relation, without requiring symbolic interpretation at runtime. The guarantee depends on how the machine is situated and how its states track conditions. Design-time logical justification and runtime symbolic reasoning are separate issues.

### 14. Schoppers — A space-faring rescue controller (p. 541)

- [M1,M3,M4] **Universal Plan; Goal-Directed Active Perception**: the EVAR controller acts on estimates, observes progress, and exploits orbital and subsystem dynamics. Often it is appropriate to wait while dynamics do useful work. The paper analyzes conditions for robustness despite imperfect estimates; its prototype argument is not a flight-certification claim.

### 15. Shoham and Tennenholtz — Social laws, off-line design (p. 597)

- [M1,M3,M4] **Social Laws for Artificial Agent Societies**: constrain individual behavior in advance to make coexistence and goal achievement possible. For each pair of focal states there must be a legal plan under which every execution from the first visits the second (defs. 3.4–3.5, p. 611). The plan selects an action at each state. Different successors can call for different next actions, so a fixed sequence need not suffice. One successful path alone cannot witness this guarantee. The off-line savings depend on stability of the system.

### 16. Webber and colleagues — Instructions, intentions, and expectations (p. 619)

- [M1,M3,M4] **AnimNL; Interpretation During Action**: instructions contribute intentions and expectations that complement environmental information. Their interpretation can develop as action unfolds, so language understanding cannot always be isolated as a completed front-end translation. State how perception updates the meaning of an instruction and how resulting expectations guide activity.

### 17. Whitehead and Lin — Non-Markov decision processes (p. 637)

- [M1,M2,M3] **Hidden State Tasks; Markov Assumption**: the agent's current representation must contain information relevant to predicting action effects for the usual Markov formulation. Limited sensors and controllable sensing can violate that condition even when the underlying environment admits a state model. Distinguish environmental state from current observation.
- [M1,M3,M4] **Consistent Representation (CR) Method**: first choose perceptual actions to obtain an adequate representation, then choose overt action. It unifies approaches including Lion, G-algorithm, and CS-QL. The perceptual controller adapts when a monitor detects that its representation loses predictive distinctions. A distinction between external states may safely disappear if the resulting representation still suffices to predict future rewards (fig. 8 and §4.4, pp. 656–657). This does not rescue a strategy limited to immediate sensing when the crucial evidence occurred earlier. The G-algorithm can also miss bits whose relevance appears only in combination.
- [M1,M3] **Stored-State Algorithms** (§5.1, fig. 10, pp. 658–659): when a cue has disappeared, two situations that look identical now may still demand different actions. Window-Q adds the last *N* sensations and actions to the current sensation. A short window can lose the cue. A long one burdens training with irrelevant differences. Recurrent-Q and recurrent-model instead retain contextual features. In principle a feature can preserve a much older distinction. Learning which distinction matters remains difficult.

## Worked Example

[M1,M3,M4] **Kirsh, external rotation in Tetris (figs. 10–11 and §6, pp. 428–431).** Players often rotate pieces while still deciding where to put them. On one hypothesis the movement supplies a view of a possible orientation sooner than a mental rotation would. Physical rotation can then aid the search even if the player chooses a different orientation. The timing matters. A view that arrives after the placement comparison contributes nothing to that comparison. The computation has moved into the coordinated sequence of motor action and perception. The observed burst of rotations alone does not show that every turn has this function.

## Decision Rules & Judgment

- [M1,M3] If a mechanism looks unexpectedly simple, inspect the environmental constraints supporting it.
- [M1,M2] If learning fails, distinguish stochastic transitions, noisy observations, unknown actions, and inadequate state representation.
- [M3,M4] If an agent changes its environment, include the setup and maintenance work when assessing performance.
- [M1,M3] If a formal guarantee is transferred, carry its objective, state definition, environment constraints, and execution assumptions with it.
- [M1,M4] A logical analysis can justify a controller whose operation requires no symbolic deduction. Locate the inference in the design process or in the running agent before classifying the system.

## Key Takeaways

1. [M1,M4] The explanatory unit often includes the environment.
2. [M3] Specialization is defensible when its conditions are explicit.
3. [M1,M3] Situated action admits several competing formal approaches.
