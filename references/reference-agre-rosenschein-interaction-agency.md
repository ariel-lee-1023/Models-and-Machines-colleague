# Computational Theories of Interaction and Agency — edited by Philip E. Agre and Stanley J. Rosenschein
**Format**: md | **Sections**: 22 | **Depth**: study | **Type**: technical
**Edition**: MIT Press, 1996; contributions reprinted from Artificial Intelligence 72–73 (1995).
**Coverage**: Seventeen substantive contributions below; five concluding book reviews excluded. Locators are the volume's printed start pages, not the journals' restarted pagination. Cleaner text from the matching PDF supplements fragmented Markdown. This is a conceptual methods reference, not a reproduction of algorithm proofs.

## Mental Model (read first)

[M1,M3,M4] A simple controller may succeed because the environment reliably provides the information needed to act. What can the agent sense now? Which conditions does its own activity maintain? What must it remember? Logical specifications, dynamic programming, dynamical systems and situated control give different accounts of how much representation the work requires.

## Frameworks & Structure

### 1. Agre — Computational research on interaction and agency (p. 1)

- [M1,M3,M4] **Principled Characterizations of Interaction; Toast**: explain living agents or design artificial ones by analyzing how they are involved in environments. A simple mechanism can exploit structure that an isolated-agent account overlooks. Toast's breakfast-making case directs attention to task and material regularities; its simplicity is conditional on that setting.

- [M1,M3,M4] **Why the cook can make progress** (pp. 44–48). Decomposing the graph into objects leaves the original search problem intact until the designer finds additional structure. Materials such as eggs follow finite acyclic paths from a raw state. Tools can be returned to a designated condition such as clean. For an unfinished material the policy looks up the next change and the normal tools required. It either makes the change or advances a missing tool toward readiness. Tool restoration has a bound and cannot undo material progress. The argument assumes enough tools, initially raw materials, goals for distinct material types, and no splitting, mixing or prolonged commitments. Occupied pans expose the limit. With few containers, scheduling reappears even if the remaining work stays simple.

### 2. Arbib and Liaw — Sensorimotor transformations (p. 53)

- [M1,M3,M4] **Action-Oriented Perception; Schemas; Cooperative Computation**: perceptual and motor schemas coordinate approach, avoidance, detours, and planning. Schema-level organization and neural implementation are different explanatory levels. A biological analogy supplies design hypotheses, not evidence that a robot implements the same biological mechanism. Preserve the relation between function and structure when transferring an idea.

- [M1,M3,M4] **A detour without a route list** (pp. 57–58, fig. 2). Prey within tongue range can be reached directly even behind a grating. For more distant prey the model combines a pull across the arena toward the worm with repulsion local to individual posts. Integrating the combined field produces routes around either end of the fence. A lesion can test a proposed division of labor between schemas. Success of this field calculation still leaves the circuitry realizing a detour open.

### 3. Barto, Bradtke, and Singh — Real-time dynamic programming (p. 81)

- [M1,M2,M3] **Real-Time Dynamic Programming (RTDP) and asynchronous updates** (§§6.1–6.2): between consecutive decisions, update the estimated cost of the state just visited and optionally those of other states. Act greedily on the latest estimates, giving every tied action continuing opportunities. An all-states convergence result requires continuing updates throughout the state space. Under the unrestricted trial scheme each state starts infinitely many trials with probability one. Interrupt the update at the boundary so a trainer’s reset never contributes to the cost. For the discounted problem this yields convergence with probability one from any initial estimates (theorem 1). Optimal actions can still alternate. The result gives no processor deadline.
- [M1,M2,M3] **Restricted starts in stochastic shortest paths** (§§5.3 and 6.2, theorem 3 and Appendix A, p. 133): an absorbing goal usually prevents all states from remaining mutually accessible. With trials restricted to designated starts, a state is relevant if some optimal policy can reach it from one of them. Retain the tie rule. With probability one, each designated start must still begin infinitely many trials. Repeatedly restarting in just one of two disconnected regions could leave the other untested. For the undiscounted result, initialize goal costs to zero and never overestimate initial costs. Every non-goal action must have positive cost and some policy must lead eventually to a goal from every state with probability one. Then optimal values and behavior on the relevant states can emerge with probability one without continuing to update every irrelevant state. The savings depend on how widely the search branches.
- [M1,M3] **Markovian Decision Problems; Discounted Cost**: in the discounted formulation, a policy is assessed by expected accumulated cost with discount factor strictly between zero and one. The recurrence exploits the modeled state structure. Before using its conclusion, establish that the state carries the relevant history and that the objective reflects the task; optimization cannot repair a misframed cost function.

- [M1,M3] **What is available for an update?** (§7.3.2, p. 114). In the direct form of real-time Q-learning the environment supplies one successor. Only the executed state–action pair receives an update from its observed cost and the estimated continuation cost. A model can instead supply simulated successors. A sample update can be much cheaper with many potential successors, at the price of storing action values and collecting many samples to obtain the information in a fuller backup. Exploration still matters.

### 4. Basye, Dean, and Kaelbling — Learning dynamics (p. 139)

- [M1,M2,M3] **System Identification; Perceptual Errors**: infer deterministic finite-state dynamics from action/observation sequences while distinguishing errors in observing outputs from errors in knowing which actions occurred. Exploration affects the evidence obtained. A learned deterministic model and noisy observations are compatible; apparent randomness does not alone identify which source of uncertainty is present.

- [M2,M3] **LOCALIZE** (pp. 144, 146–147). In the noisy-output case the agent knows a distinguishing action sequence and a bound on the number of states. Observations are independent. At each state the observation law stays fixed and the probability of the right label exceeds one half. Perfectly executing the same sequence over and over eventually enters a cycle. Compare candidate periods and pool observations at matching phases to recover the signature with high probability. A persistent error shared by the readings could survive pooling. Strong connectivity prevents permanent exclusion from part of the system during exploration. Action errors break the reason for grouping observations by phase. The other cases introduce extra structure, such as perfectly identifiable landmarks or unique nominal labels throughout.

### 5. Beer — A dynamical systems perspective (p. 173)

- [M1,M3,M4] **Coupled Dynamical Systems; Adaptive Fit**: model agent and environment as interacting dynamical systems, and assess whether their joint trajectories satisfy a constraint. The walking example locates behavior in their coupling. An agent's isolated dynamics do not by themselves establish performance after a change in body, terrain, or coupling.

- [M3,M4] **Remove sensory feedback** (§4.2.4, p. 203). In a reflexive controller the body participates in producing the walking cycle. A central pattern generator has an appropriate cycle when isolated. A mixed controller can oscillate autonomously and let feedback adjust the oscillation to the body. Entrainment in that last case lets a change in the periphery alter the gait immediately with the same network parameters. A change in performance can thus precede any learning of new weights.

### 6. Donald — On information invariants in robotics (p. 217)

- [M1,M3,M4] **Information Invariants; Sensor Reductions**: compare task requirements across internal state, collaborating agents and communication, environmental modifications, sensing, and computation. A reduction relates sensor systems under specified transformations of these resources. Intelligence can be redistributed across the arrangement; replacing one resource is not necessarily a free saving.

- [M1,M3,M4] **Installation notes** (§5.3, pp. 242–243). Alignment fixes a spatial relationship before execution and can remove uncertainty throughout a run. Record each required alignment and ask which the original task already has to specify. Positioning a replacement at a point given by the target sensor specification can use information already supplied. A newly required alignment could instead add information. The comparison must account for external state established long before either device begins sensing.

### 7. Hammond, Converse, and Grass — Stabilization of environments (p. 305)

- [M1,M3,M4] **Stabilization; FIXPOINT**: agents can modify environments so that useful conditions recur, rather than only adapting themselves to a given world. Examine the acts that establish and preserve those conditions and the cues that trigger them. A supposedly robust mechanism may actually rely on a stabilized workspace; performance should include the work of producing that workspace.

- [M3,M4] **Learning where wood belongs** (§4.2, p. 320). A standard plan fails for want of wood in the room. A short repair fetches it. FIXPOINT inspects that repair for work that earlier stocking could have spared, annotates the room and a bin for that type of wood and uses those annotations when supplies arrive. The next use of the same plan can require less search. Here the model of the current world is accurate and short repairs succeed. The system still need not project all consequences of the long plan and subsequent restocking.

### 8. Hayes-Roth — Adaptive intelligent systems (p. 329)

- [M1,M3,M4] **AIS Niches; Dynamic Control Plans; Meta-control**: tasks, resources, context, and performance criteria vary within a niche. Adapt perception, reasoning tasks, methods, and global control accordingly. Explicit control plans guide choices among situation-triggered behaviors. This is an important counterweight to any claim that situated approaches uniformly reject plans.

- [M3,M4] **A conflict among defensible decisions** (p. 356). In Guardian each new event can justify a new reasoning task. Their combination can exhaust perceptual resources or spread computation so thinly that every deadline is missed. Changes in control plans can themselves trigger monitoring of progress and resource commitments. Meta-control can then defer a less urgent activity to preserve continuing observation. This is an example of coordinating computational work in the proposed architecture.

### 9. Horswill — Analysis of adaptation and environment (p. 367)

- [M1,M3] **Conditional Optimizations**: an environmental constraint licenses a transformation into a more efficient mechanism with equivalent behavior under that constraint. Post-hoc analysis can reveal what a working robot relies on and why it fails elsewhere. A transformation may transfer to another design that meets its condition. This retrospective account does not automatically synthesize an agent for an arbitrary new task.

- [M1,M3,M4] **Polly's three reductions** (pp. 392–393, table 1). With starts and destinations at intersections, planning can take place on a corridor graph while a separate policy follows a corridor. A grid permits reduction of coordinate differences in place of route search. Correlation between the current corridor action and the body's direction then lets orientation carry information previously held in a register. Each step has its own premise. Even the first leaves the choice of planning or reactive control open independently for navigation and for corridor following.

### 10. Kirsh — The intelligent use of space (p. 397)

- [M1,M3,M4] **Three Uses of Space**: arrangements can simplify choice, simplify perception, or simplify internal computation. Cooking, assembly, packing, and Tetris illustrate spatial action as part of thinking. A movement that seems redundant relative to physical progress may reduce cognitive difficulty. Evaluate the combined cost of action and reasoning before optimizing the movement away.

- [M1,M3] **Two jobs done by a kitchen** (p. 410). Keeping washed and unwashed vegetables on different sides of the sink makes a classification perceptually available. Moving to the chopping board with its knives changes the range of actions worth considering. One spatial arrangement can therefore relieve two different burdens, identifying the current state and selecting among actions.

### 11. Lespérance and Levesque — Indexical knowledge and robot action (p. 435)

- [M1,M3,M4] **Indexical vs. Objective Knowledge**: knowing an object's position relative to oneself can suffice to act without knowing its absolute coordinates. A modal logic can specify these knowledge prerequisites and effects without presupposing a complete detached world model.

- [M1,M3] **Fix the reference time** (p. 460, props. 4.21–4.22 and def. 4.23). A destination is the square that lay a specified distance ahead *before* motion. The action succeeds if it reaches that square while preserving the required orientation. Repeating forward steps handles the positive row. Two quarter-turns, forward motion and two more quarter-turns handle a square behind. A change of axis and restoration of orientation extend the construction to a general relative position. The argument needs effects and frame assumptions for turns as well as an initial relative description.

### 12. Lyons and Hendriks — Exploiting patterns of interaction (p. 483)

- [M1,M3,M4] **RS Process Algebra; Reaction Construction**: analyze a procedural environment model to derive useful context-sensitive action descriptions, including servo-like ways of exploiting dynamics. These feed an Interval Temporal Logic planning framework. The resulting actions depend on the modeled dynamics and cannot be transferred by retaining their names alone.

- [M3,M4,M5] **Guarded motion** (pp. 503–504, figs. 6–7). Tracking keeps the object visible, which makes repeated position observations usable. A tactile report can terminate the approach at contact. Neither fact establishes approach. The process description must also capture a changing quantity, here the decrease of distance under a suitable movement command. Concurrent observation and motion can then be combined with the contact guard before acquisition. The claim about eventual contact belongs to those modeled timing and motion relations.

### 13. Rosenschein and Kaelbling — Representation and control (p. 515)

- [M1,M2,M3,M4] **Situated-Automata Theory**: describe what computational states indicate about an environment using a rigorous semantic relation, without requiring symbolic interpretation at runtime. The guarantee depends on how the machine is situated and how its states track conditions. Design-time logical justification and runtime symbolic reasoning are separate issues.

- [M1,M2,M3] **Compiling the plant's moisture interval** (§§3.2.1–3.2.2, pp. 529–532). RULER derives initialization and update expressions from input meanings, state descriptions and temporal facts. A reading *v* contributes the interval [*v* − 1, *v* + 1] for a particular plant only if the robot knows it is there. A zero on the location bit may indicate lack of knowledge. From [*l*, *h*], a plant known to have gone unwatered can move to [*l* − 1, *h* + 1]. Watering it sets both bounds to the maximum. Uncertainty about watering gives [*l* − 1, maximum]. Intersect all applicable bounds, including [0, maximum]. A broad rule can therefore remain active alongside a more informative one. The compiled circuit can perform these updates without repeating the original proofs.

### 14. Schoppers — A space-faring rescue controller (p. 541)

- [M1,M3,M4] **Universal Plan; Goal-Directed Active Perception**: the EVAR controller acts on estimates, observes progress, and exploits orbital and subsystem dynamics. Often it is appropriate to wait while dynamics do useful work. The paper analyzes conditions for robustness despite imperfect estimates; its prototype argument is not a flight-certification claim.

- [M3,M4] **How a brief command governs a long process** (p. 578). Working backwards from the desired result identifies initial conditions that let the subsystem produce it. Bringing the clamp close to an appropriate part of the astronaut prepares the closing process. Changing a target position or velocity setting can likewise redirect an already operating controller. The universal plan can set parameters, then let time pass while observing the result. The inference depends on which subsystem dynamics are available and which initial conditions the plan can actually induce.

### 15. Shoham and Tennenholtz — Social laws, off-line design (p. 597)

- [M1,M3,M4] **Social Laws for Artificial Agent Societies**: constrain individual behavior in advance to make coexistence and goal achievement possible. For each pair of focal states there must be a legal plan under which every execution from the first visits the second (defs. 3.4–3.5, p. 611). The plan selects an action at each state. Different successors can call for different next actions, so a fixed sequence need not suffice. One successful path alone cannot witness this guarantee. The off-line savings depend on stability of the system.

- [M3,M4] **Energy and delay come apart** (§2.3.1, p. 606). The traffic model charges for the first move after a stop. A scheduled wait can conserve energy if a robot can turn off its equipment without needing to perceive anything during the interval. When restarts cost little, an alternative rule dispenses with the long wait. The ranking of arrangements depends on the restart cost and on whether elapsed time or energy matters.

### 16. Webber and colleagues — Instructions, intentions, and expectations (p. 619)

- [M1,M3,M4] **AnimNL; Interpretation During Action**: instructions contribute intentions and expectations that complement environmental information. Their interpretation can develop as action unfolds, so language understanding cannot always be isolated as a completed front-end translation. State how perception updates the meaning of an instruction and how resulting expectations guide activity.

- [M1,M3,M4] **An expectation schedules a check** (pp. 629–630). In the mussel example, a duration and a visible end condition need not offer two interchangeable stopping rules. The duration predicts when it is worth checking. Lifting the lid changes the process under observation. In another example, clearing the top of a block before lifting it protects against a possible spill. Limited simulation can reveal whether the consequence matters to the current intention. A fixed precondition would discard that distinction.

### 17. Whitehead and Lin — Non-Markov decision processes (p. 637)

- [M1,M2,M3] **Hidden State Tasks; Markov Assumption**: the agent's current representation must contain information relevant to predicting action effects for the usual Markov formulation. Limited sensors and controllable sensing can violate that condition even when the underlying environment admits a state model. Distinguish environmental state from current observation.
- [M1,M3,M4] **Consistent Representation (CR) Method**: first choose perceptual actions to obtain an adequate representation, then choose overt action. It unifies approaches including Lion, G-algorithm, and CS-QL. The perceptual controller adapts when a monitor detects that its representation loses predictive distinctions. A distinction between external states may safely disappear if the resulting representation still suffices to predict future rewards (fig. 8 and §4.4, pp. 656–657). This does not rescue a strategy limited to immediate sensing when the crucial evidence occurred earlier. The G-algorithm can also miss bits whose relevance appears only in combination.
- [M1,M3] **Stored-State Algorithms** (§5.1, fig. 10, pp. 658–659): when a cue has disappeared, two situations that look identical now may still demand different actions. Window-Q adds the last *N* sensations and actions to the current sensation. A short window can lose the cue. A long one burdens training with irrelevant differences. Recurrent-Q and recurrent-model instead retain contextual features. In principle a feature can preserve a much older distinction. Learning which distinction matters remains difficult.

- [M1,M3] **Which recurrence to train** (p. 666). A transition model can learn from observed sensations, actions, successors and payoffs. Its contextual features may be useful for several goals. Recurrent-Q has the harder problem of estimating its own changing training targets but can discard features that help predict the next observation without changing any action value. Window-Q avoids recursive feature learning. These are different savings even when the three systems choose the same action.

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
