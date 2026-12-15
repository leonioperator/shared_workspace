# Blindspot Signals Report - 2026-12-15

- Source export: `/opt/apps/haier/exports/evolution_signals_20261215_020526.json`
- Total signals in export: 5000
- Agent-relevant raw signals: 562
- Deduped/weighted signal clusters: 528
- Novel vs previous reports: 43
- Filter: `focus_area` or `technology_type` contains `AI agents` or `AI decision delegation`
- Deduping: same-event headlines across multiple sources are clustered once; source coverage boosts weighted score.

## New Signals Since Previous Reports

### 1. Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning
- Weighted score: 0.50
- Deep score: 0.5
- Date: 2026-12-10T23:05:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.17761
  - Alt: https://arxiv.org/abs/2611.06523
- Summary: Deploying heterogeneous multi-agent systems in dynamic, unknown environments poses significant coordination challenges, particularly when global state information is unavailable and communication is intermittent. Traditional map-based and synchronous coordination methods are inherently fragile in these settings, often failing when moving obstacles corrupt occupancy grids or variable task execution times disrupt step-by-step planning. To bridge this gap, we introduce the Memory-augmented Asynchronous Class-based Multi-Agent Transformer (MACMAT) framework, a decentralized architecture for mapless, target-driven navigation of heterogeneous robotic teams via multi-agent reinforcement learning (MARL). To balance sample efficiency with specialized behavior, MACMAT uses a hybrid parameter-sharing paradigm, pairing a shared neural network backbone for state estimation with class-specific action heads for heterogeneous decision-making. Agents achieve asynchronous coordination by learning to select high-level, temporally extended macro-actions (egocentric navigational waypoints) that advance the team objective. Within this framework, we investigate two primary MARL strategies: decentralized training, where agents act as independent learners optimizing local policies, and centralized training, which uses a transformer-based graph attention network to integrate peer state estimates. We also evaluate different memory architectures--Continuous-Time, Discrete-Time, and Mixed-Memory Recurrent Neural Networks (RNNs)--for handling the variable temporal gaps inherent in asynchronous execution. Evaluated in simulated search and rescue missions with severe communication loss, localization failures, and dynamic obstacles, our framework demonstrates high task reliability, temporal efficiency, and zero-shot adaptability to novel environment scales and team compositions.

### 2. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-11T15:17:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.18668
- Summary: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

### 3. Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-10T06:10:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.16188
- Summary: Large language model-based multi-agent systems (LLM-MAS) improve reasoning through structured exchanges of answers, critiques, and revisions, with communication topologies determining how information flows among agents. Final-answer accuracy remains the ultimate task objective, but it is a coarse signal for topology discovery: topologies with similar accuracy can differ in their tendencies to preserve correct upstream group decisions and recover from erroneous ones during inter-agent communication, revealing complementary strengths that accuracy alone obscures. To quantify these behaviors along LLM-MAS communication trajectories, we introduce two fine-grained process metrics: Truth Retention (TR) and Error Correction (EC). Bi-objective optimization over TR and EC yields an empirical Pareto-frontier set of communication directed acyclic graphs (DAGs) with distinct retention--correction profiles. We theoretically show that selecting from a complementary DAG set can yield higher final accuracy than any individual topology. We then introduce four paradigms for using these complementary topologies under increasing observation and computation budgets. Experiments on 12 datasets demonstrate state-of-the-art performance, with our best strategy improving overall accuracy by up to 36.4% over general baselines. These findings demonstrate the utility of TR and EC as fine-grained process signals for identifying complementary communication topologies, whose diversity can improve final-answer accuracy.

### 4. Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-11T18:59:17+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.19032
- Summary: Powerful general-purpose video foundation models offer a promising source of transferable manipulation knowledge beyond costly robot demonstrations. Yet visual instruction following does not directly translate into effective closed-loop robot control. We introduce Visual Thought Action (VTA), an agentic framework that grounds pretrained video priors in robot manipulation through visual thought, a dense spatiotemporal representation capturing both what to accomplish and how to accomplish it. VTA organizes manipulation into agent-defined semantic subtasks, each imagined as a coherent visual event, preserving the native joint generation paradigm of pretrained video models. An inverse dynamics model compiles each visual plan into compact, action-grounded memory, which a vision-language-action expert reuses for high-frequency feedback control. This design decouples the semantic horizon of visual planning from the frequency of physical execution. With only approximately 20 hours of target-embodiment adaptation data, the MiniMax H3 video expert achieves 88.13% visual instruction following on RoboDojo-Open. VTA achieves 83.8% success on RoboTwin Clean2Random and 81% across five unseen real-world tasks without task-specific fine-tuning. Compared with GPT-6 Astra direct control, VTA achieves comparable success (81% vs. 84%) with an approximately 36x speedup, reducing average task completion time from approximately 15 minutes to 25 seconds. Beyond execution, visual thought serves as a reusable interface for multimodal in-context learning, dense reward guidance, and synthetic demonstration generation. These results suggest that broad manipulation knowledge can be acquired through large-scale video pretraining and grounded in efficient robot control with limited embodiment-specific data.

### 5. Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-11T07:56:48+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.18117
- Summary: Existing agent-memory benchmarks test factual recall from text, while multimodal benchmarks place visual evidence in a single turn or short context. They rarely distribute multimodal evidence across sessions occurring at different times, and their broad task categories make it difficult to evaluate specific memory abilities. We introduce Beyond Recall, a fine-grained benchmark for long-term agent memory containing 1,865 unique images, 85 multi-page PDF documents, and 314 videos. We organize the benchmark into 11 tasks across three dimensions: retrieval, reasoning, and management. Its questions require task-relevant multimodal evidence, reducing the chance of answering them from text alone. We construct the benchmark through a human-in-the-loop pipeline. Human experts create evidence, distractors, questions, and answers from real-world multimodal materials, while language models summarize topics and adapt context from open-source datasets into multi-session conversations. Human reviewers then check the resulting examples for evidence grounding, consistency, ambiguity, and answer leakage. Beyond Recall contains 1,163 long-term conversation trajectories, 1,269 question-answer pairs, and 23,775 timestamped sessions. We evaluate agent-memory frameworks, retrieval-augmented pipelines, and full-context baselines under a unified protocol. Performance varies greatly across memory abilities, and no single method performs best on all tasks. Across the evaluated retrieval and memory systems, complete evidence access averages 70.0%, yet average answer accuracy on these cases is only 40.7%. Together with our error analysis, this gap shows that current systems still struggle to use multimodal evidence effectively and combine information across sessions.

### 6. Nash Equilibrium Realization in Nonlinear Multi-Agent Systems: A Unified Decision and Control Framework
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-11T07:48:38+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.18109
- Summary: Nash equilibrium seeking provides a distributed computational mechanism for determining rational operating points in multi-agent systems with competing objectives. In physical multi-agent systems, however, these computed equilibria cannot be imposed directly: agents evolve according to nonlinear dynamics and must realize the strategic solution through feedback control. This paper develops a unified decision-and-control framework that integrates Nash equilibrium seeking with physical equilibrium realization for nonlinear multi-agent systems via fully actuated representations. For static games, we propose a Nash equilibrium realization protocol in which gradient-based game dynamics continuously compute the equilibrium, while command-filtered feedback control drives the physical states to track and realize the computed solution. Under nonsingular actuation, the resulting coupled computation--control dynamics guarantee exponential convergence of the physical system to the Nash equilibrium. When the state-dependent control matrix may become singular, a high-order control-barrier-function quadratic-programming safety filter is incorporated into the control layer to maintain forward invariance of a singularity-free safe set while preserving practical equilibrium realization; exact asymptotic realization is recovered when the safety intervention vanishes asymptotically. The framework is further extended to time-varying games, where equilibrium computation and physical tracking evolve jointly through a dynamic Nash equilibrium realization protocol. Its closed-loop performance is quantified by dynamic regret, with explicit bounds governed by the variation of the moving Nash equilibrium and, under singularity constraints, the cumulative safety intervention.

### 7. PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-10T17:37:58+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.17172
- Summary: Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization. We observe that the need for explicit reasoning is intrinsically tied to text-based action representation. Things become different when it comes to code-based action representation. While conventional end-effector (EEF) actions encode isolated motions, executable code inherently captures spatial relationships, temporal dependencies, and compositional logic, making much of the explicit chain-of-thought redundant. This motivates Residual Contextual Reasoning (RCR), which replaces standalone reasoning with line-level semantic annotations that preserve task-relevant context beyond what executable code expresses. By unifying direct EEF control and high-level function calls with residual contextual semantics, code becomes a shared representation for action, reasoning, and memory. Building on this principle, we introduce PyRUA-Coder 1.0, an open 27B robot-use agent trained exclusively in simulation through Residual Context Distillation and reinforcement learning. Across five simulation benchmarks, PyRUA-Coder outperforms an equally sized reasoning agent with 18-45x lower token consumption and achieves approximately 1 s per inference turn. RCR further improves zero-shot task success over code-only generation by 6.6 and 12.1 percentage points on two unseen benchmarks. On RoboTwin 2.0, involving an unseen robot and physics engine, PyRUA-Coder achieves 57.1% success, 3.8x that of the strongest evaluated vision-language-action or world action model. The same policy operates zero-shot and in real time on an unseen physical dual-arm robot. These results suggest that effective open-world robot use requires not more explicit reasoning, but a more expressive action representation complemented by task-relevant residual context.

### 8. RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-10T17:09:35+00:00
- Primary source: arxiv
- Focus/tech: AI agents, human augmentation / AI agents
- URL: https://arxiv.org/abs/2612.17124
- Summary: LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly shared, role-aware, or decentralized, yet many still organize memory around task- or episode-level histories. This creates a structural mismatch with how MAS collaborative experience is generated: it emerges from agent-owned structured records connected by communication, handoffs, feedback, and dependencies. We propose RoMem, a role-owned memory framework that aligns memory organization with this collaborative generation process. RoMem stores agent-produced records in owner-specific raw memory pools, represents collaboration traces with a SegmentGraph, and evolves recurring patterns into private, pairwise, and subteam insights. During retrieval, complete raw records remain directly accessible only to their owners, while graph-hop retrieval exposes controlled graph views and scoped insights for role-aware memory augmentation. Experiments on MARBLE/MultiAgentBench and G-Memory show that RoMem achieves the highest overall average score of 67.94, outperforming the strongest baseline by 5.69 points. Across nine framework-task settings under AutoGen, DyLAN, and MacNet, RoMem obtains the best result in eight cases while maintaining favorable runtime-token trade-offs. These results suggest that MAS memory should preserve record ownership, collaboration structure, and evidence-grounded reusable experience.

### 9. Jamming in Multi-agent Systems: A Necessary and Sufficient Condition and Minimum Repair
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-10T11:50:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.16591
- Summary: Consensus is a fundamental prerequisite for coordinated operation in networked multi-agent systems, in which agents rely on local interactions to achieve agreement. Stronger coupling between interacting agents is generally expected to accelerate consensus convergence. In directed multi-agent systems, however, strengthening selected interactions can slow consensus or even drive its convergence rate to zero, a failure mode called jamming. Indiscriminate coupling increases can therefore render coordination unattainable. The key issue is not whether coupling helps but when it becomes counterproductive. In this paper, we establish a necessary and sufficient condition for jamming: a set of strengthened interactions induces jamming if and only if its maximum actual receiver count is insufficient to match the potential receiver count associated with those interactions. Building on this condition, we develop two edge-addition control strategies and constructive algorithms for minimum repair. Numerical simulations confirm our theoretical predictions and, notably, show that strengthening a single interaction can induce jamming in an empirical network, whereas adding one new interaction eliminates it. The proposed condition and repair strategies provide rigorous tools for diagnosing and eliminating jamming, enabling reliable coordination in multi-agent systems.

### 10. AgentsOS: A Bare-Metal Rust OS Kernel for Multi-Agent Systems
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-09T19:03:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.15688
- Summary: AI agents are evolving from single assistants into large teams of cooperating workers sharing one machine. Hosting them requires managing hundreds to thousands of event-driven agents efficiently and running agent-generated code inside task environments composed on the fly. Conventional kernels assume the opposite: pre-built programs and environments configured ahead of execution. Agents therefore run as user-space processes, fragmenting each agent's state and generated code across processes, interpreters, and sandboxes. We present AgentsOS, an operating system kernel rebuilt around AI agents. AgentsOS centers the kernel on agents and combines three abstractions under one execution model, where an active agent runs a live program stream inside a runtime-composed environment. (1) Long-lived agents and transient activities coordinate through a kernel-wide subscription index. (2) Live program streams splice newly generated assembly-level fragments directly into native execution and let agents revise upcoming fragments on the fly. (3) Runtime-composed environments act as task-specific on-demand kernels that bind a task's memory regions and callable interfaces at runtime without a restart. Across 128-way Terminal-Bench tasks, AgentsOS cuts peak memory by 3.4-9.9x and CPU by 1.7-5.4x over Codex and Claude Code (widening to 5.0-14.5x and 3.1-8.6x without model latency), and by 22x and 15x over DeepSeek Harness (dsh), which OOMs in the matched 32 GB VM and requires 64 GB. On production-trace replay, AgentsOS scales to 10,000 agents in 643 MB with 9.5-10.6x less CPU than a Linux asyncio VM (10.4-11.9x minus libslirp, 14-22x vs. CLIs).

### 11. How JPMorganChase, Ally, PayPal police autonomous AI agents - American Banker
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-14T19:58:12+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMimAFBVV95cUxQWm1KamN5ZjI2U2p6Z2NsNk1YejhiSndGeF90SUZNbzJtQW93X3NOdkNKZDRRdWFsOEM1b0dZWUhhcGlUVk9sWFZQMjB0ajJ1U1FfV1I0RktoNFh1eEdaNjFBSXBCY19icWtuQmtScnZoUklyLWViWjBCaEMzUklfdi0zbS1NTkFZc0IwMHU5ZVo2anZNU1N2Yw?oc=5
- Summary: How JPMorganChase, Ally, PayPal police autonomous AI agents&nbsp;&nbsp;American Banker

### 12. Google Gives Gemini AI Agent Autonomous Shopping and Calling - The Tech Buzz
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-14T18:04:22+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMimAFBVV95cUxNbE95OFFJaVhocTYwWUpnaFBhdTVFYi1UNU1QTWNOY2h4NGhnV3V6cVBOeHdPaHp2U0lYVFpfRVRxSmZubUR1NWFodExDQVB2elNWZGRSdFVUSjhkd0tDeC1ZN3NjMjhmVTVocVpmRkYzNHlQM2pxM2JzaDlRSkRMbzcxNGlrYWstcUgxdHFGLWxYS0ZqaEUzTw?oc=5
- Summary: Google Gives Gemini AI Agent Autonomous Shopping and Calling&nbsp;&nbsp;The Tech Buzz

### 13. FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-11T03:29:53+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.17924
- Summary: Multi-agent systems solve complex tasks through sustained interaction, yet local errors can propagate through execution and ultimately cause task failure. Most prior work relies on post-hoc failure attribution using complete trajectories, thereby preventing failures from being detected during execution. Recent studies have begun to audit trajectories online during execution. With only a growing prefix available, evidence revealing a decisive error may not emerge until later steps. Existing online approaches to general task failures either identify the alarmed step as the error or return alarm and localization in a single prediction, leaving their temporal gap implicit. To address this gap, we propose FABLoc, a coupled two-stage framework that decomposes online auditing into forward alarm triggering and backward error localization. Based on step representations from a frozen text encoder, the forward stage compares each observed state with its normal prediction and models the first alarm from the increase in evidence over its preceding maximum. The backward stage matches observed deviations to candidate states in the prefix and selectively aggregates their support to localize the decisive error. Selective gradient coupling allows localization supervision to refine the representations used for alarm triggering. On AFTraj-2K, FABLoc improves Exact-F1 by 7.89 points and reduces ASS by about 51% over AgentForesight-7B, while achieving an auditing latency of 0.0147 s/step. It also achieves the best performance on Who&When.

### 14. MemCtrl: Do users have control over their agent's memory?
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-10T15:07:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.16892
- Summary: As everyday tasks are increasingly delegated to AI agents, large amounts of personal information are disclosed and stored in memory to personalize future assistance. This raises a fundamental question: do users actually have control over their agent's memory? Prior work largely focuses on improving memory retention and personalization, implicitly assuming that everything should be memorized whenever capacity permits. We instead start from the premise that users may want some information forgotten while keeping other information in memory. We observe such behavior in the wild: in real-world user--ChatGPT conversations, users explicitly request that specific information be removed or disregarded, which we term Memory Control Instructions. Motivated by this observation, we introduce \textbf{MemCtrl}, a benchmark for evaluating memory control across three common settings: Incognito (do not store newly disclosed information), Forget (remove previously stored information), and Withhold (temporarily disregard stored information). We evaluate six state-of-the-art memory systems and two production chatbots (ChatGPT and Claude). No system reliably follows all three types of instructions: high utility consistently comes at the cost of low control, and even ChatGPT and Claude surface restricted information in 39.4\%--64.7\% of controlled cases on average. Through thorough analysis and targeted interventions, we trace these violations to failure modes at different levels and distill our findings into two design guidelines for faithful memory control.

### 15. Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-10T08:44:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.16356
- Summary: Robot-use agents (RUAs) let general-purpose vision-language models (VLMs) operate physical robots. Many RUAs express motion through tool calls or generate target poses one token at a time. These interfaces make it difficult to update motion quickly from visual feedback. We introduce Unified-RUA, a pretrained VLM that combines multimodal reasoning, tool use, and continuous trajectory generation without a separate action head or an external 3D perception or inverse kinematics pipeline. Its unified output interface decodes a trajectory chunk in one forward pass through a dedicated sub-vocabulary of the frozen language head. The model masks these action tokens when generating text or tool calls. In the unified generation stream, greedy decoding of the first token determines whether the model acts immediately or deliberates. When deliberation is needed, the model reuses the cached prefix to reason and call tools before generating the next trajectory. After a single stage of offline supervised fine-tuning, Unified-RUA-4B achieves higher manipulation success and lower latency than the evaluated tool-augmented and text-action RUAs. It also performs interactive pick-and-place zero-shot in unseen scenes and retains visual question answering and tool use across 4,933 evaluation items, with no action-token leakage.

### 16. Analytic policy gradients for contact-rich loco-manipulation in soft robots
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-09T22:29:06+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.15864
- Summary: Analytic policy gradients are widely considered impractical for contact-rich manipulation, where contact discontinuities induce bias and stiff or chaotic dynamics can produce high-variance estimates and exploding gradients over long horizons. Contrary to this view, we demonstrate contact-rich, soccer-inspired loco-manipulation in soft robots with up to 2,420 actuated springs, trained end-to-end with first-order gradients through simulation and control. On one commodity GPU, a single agent learned to locate, pursue, dribble, and kick the ball through the goal in 100 gradient steps---less than a minute of wall-clock time. In multi-agent settings, cooperative "passing" emerged strictly from task loss without explicit behavioral shaping, and in a competitive setting a defender---tasked with preventing goals---reduced its opponents' scoring rate by up to 60%. Gradient analysis reveals that sustained contact events inflate gradient energy by up to two orders of magnitude and leave per-window gradients largely misaligned, yet sufficient gradient aggregation yields a reliable signal. We also find that gradient energy is skewed away from the wide output layer that drives spring actuation, starving it of the sparse contact-mediated learning signal under plain stochastic gradient descent (SGD). With per-layer rescaling, SGD nearly matches Adam without per-coordinate adaptation. We release our simulator and task environment as a scalable, fully differentiable foundation for contact-rich, multi-agent learning.

### 17. OPSDM: On-policy self-distillation for personalized agent memory via dual-perspective supervision
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-09T13:45:50+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.14993
- Summary: Personalized agents are designed to support users over extended horizons by maintaining coherent memories of user preferences and behaviors that align with users' evolving goals. Existing learning-based approaches predominantly cast memory management as a long-horizon reinforcement learning (RL) problem driven by sparse terminal rewards. However, trajectory-level feedback suffers from severe temporal credit assignment across dozens of dialogue chunks, provides insufficient fine-grained operational guidance on whether to create or update entries, and incurs prohibitive query-time latency or off-policy state drift. We propose OPSDM, a framework that reformulates long-horizon personalized memory construction into chunk-wise on-policy self-distillation with dense, token-level supervision. Since intermediate memory operations lack ground-truth labels, we design a dual-perspective privileged information constructor: forward consistency analysis audits semantic overlaps against retrieved historical memories to arbitrate between targeted updates and new creations, while backward utility forecasting anticipates future user queries to retain downstream-critical details. Synthesized via closed-loop draft verification, this guidance conditions a frozen privileged teacher to supervise the student's on-policy rollouts at the token level. Furthermore, to eliminate prefix covariate shift induced by evolving memory states, we introduce online student replay, which dynamically reconstructs causal prefix memory banks under the current student policy. Experiments on the personalized memory benchmarks show that OPSDM outperforms retrieval-based methods and existing memory systems, thereby validating the effectiveness of on-policy self-distillation for agent memory.

### 18. EL4CTEO / blender skills
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-15T02:01:47.044601+00:00
- Primary source: github_trending
- Focus/tech: AI agents / AI agents
- URL: https://github.com/EL4CTEO/blender-skills
- Summary: Professional Blender 5.3 workflows as Agent Skills for Claude Code, Codex, Gemini CLI, Copilot and Cursor: modeling, UVs, PBR, baking, rigging, animation, export and QA.

### 19. Ask HN: What word to use for "old" agents now?
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-14T21:55:17+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://news.ycombinator.com/item?id=50897772
- Summary: An &quot;agent&quot; used to be a small piece of software that acts on behalf of something else, or as Wikipedia has it (https:&#x2F;&#x2F;en.wikipedia.org&#x2F;wiki&#x2F;Software_agent): &quot;a computer program that acts for a user or another program in a relationship of agency&quot;. But the common use of the word agent has changed and now usually refers to AI agent, and it seems very confusing now to some people when we talk about agents in the old sense of the word.<p>So my question is simple: what should we call those old agents now?<p>&quot;Daemon&quot; is close but misleading because a daemon is usually a system tool started on boot.<p>&quot;Software agent&quot; doesn&#x27;t seem differentiating enough.<p>&quot;Worker&quot; gives the wrong impression of the program doing a lot of work and using resources -- which agents specifically do not do.<p>&quot;Runner&quot; similarly seems to imply a notion of on-going task-execution, not something that persists.<p>I&#x27;d appreciate suggestions.

### 20. Enio
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-14T02:34:25+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/enio
- Summary: <p> A local AI agent that does things on your computer </p> <p> <a href="https://www.producthunt.com/products/enio?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1360081?app_id=339">Link</a> </p>

### 21. AI agents can edit a simulated biological brain connectome
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-14T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.08.772413
- Summary: Complete wiring diagrams (connectomes) of biological brains are becoming available, and they can be turned into computer simulations. We built a method in which a general-purpose large language model edits such a wiring diagram directly. Without any training, and with only a few test simulations, it changes connections so that one function of the simulated brain changes while other functions are left unharmed. To test whether this works, we used a simulation of a complete nervous system, that of the adult male fruit fly, one of the largest complete connectomes available (164,506 neurons and 5.9 million connections in our simulation). AI agents received the connection strengths, the activity of the neurons, a goal written in plain language, and a small number of test simulations. Training and automatic search were not allowed, and every edit was scored on tests the agents never saw. Repair. Simulations of this kind have a known fault in which every smell produces the same runaway activity; other groups have corrected it by hand. All five agents that were given neuron labels, and two of three that were given none, fixed it for eight smells they had never seen, by changing 0.14 to 0.38% of the connections after 5 to 9 test simulations. Responses to four stimuli of other kinds (touch, a visual threat and two movement commands) were unchanged wherever the unedited simulation behaved normally. The same number of random changes never fixed it (0 of 8). The agents agreed on the cause but repaired it in two different ways, and only one of these removed the fault itself. Rewrite. Asked to make one attractive smell aversive, 11 of 13 agents succeeded on new trials by changing 0.11 to 0.67% of connections, and 7 of 13 did so without disturbing other smells. No agent succeeded without test simulations (0 of 3), and random changes never worked (0 of 16). A standard learning rule also solved this task, with about three times as many changes; a standard optimiser failed. Read. …

### 22. Ralio
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-11T17:21:57+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/ralio
- Summary: <p> Guardrails, identity and audit for AI agent payments </p> <p> <a href="https://www.producthunt.com/products/ralio?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1356396?app_id=339">Link</a> </p>

### 23. Instinct app
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-11T13:47:06+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/instinct-3
- Summary: <p> Message-first personal AI agent, now with its own app </p> <p> <a href="https://www.producthunt.com/products/instinct-3?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1356085?app_id=339">Link</a> </p>

### 24. Lumier
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-11T01:44:15+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/lumier
- Summary: <p> Agentic Video Studio to Create and Edit studio-quality video </p> <p> <a href="https://www.producthunt.com/products/lumier?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1355061?app_id=339">Link</a> </p>

### 25. Instinct brings its AI agent to Google Messages with RCS support
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-10T16:39:55+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/
- Summary: The AI assistant is expanding its reach through a Google partnership that lets users interact with it via RCS, with no new app to download.

### 26. RobotArena$\infty$ 360: Open-World Robot Evaluation with Simulation-Native Agentic Scoring
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-09T18:55:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.15479
- Summary: Evaluating robot policies at scale remains a fundamental bottleneck: real-world testing is costly and difficult to reproduce, while simulation benchmarks require substantial environment engineering and manually designed task evaluators. We introduce RobotArena$\infty$ 360, a framework for scalable, simulation-native evaluation of robot policies. Given a single image of a real manipulation environment, RobotArena$\infty$ 360 constructs a fully 3D interactive digital twin by combining generative Gaussian reconstruction with metric alignment and collision-aware geometry, supporting arbitrary camera viewpoints including wrist cameras and exposing privileged physical state for evaluation. RobotArena$\infty$ 360 further introduces agentic scoring: rather than using foundation models to evaluate rollout videos directly, we harness a coding agent to translate natural-language tasks into deterministic programs over simulator state. These programs decompose tasks into interpretable physical milestones and measure both binary success and continuous progress without model inference at evaluation time. We instantiate 20 environments from DROID and benchmark six state-of-the-art policies spanning diverse architectures. Our experiments uncover substantial performance differences obscured by binary success alone and show that agent-generated evaluators align more closely with human judgment than VLM-based scoring does. We also pinpoint key sources of simulation-evaluation mismatch, including shadows, controller dynamics, and inference latency. Together, RobotArena$\infty$ 360 turns existing robot datasets into programmable evaluation platforms even under limited camera views or lack of complete environment or object scans, while substantially reducing human effort and cost.

### 27. RoboLive: Real-Time Robot Manipulation with Vision Language Models through Latent Grounding
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-09T14:50:48+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.15093
- Summary: General-purpose vision-language models (VLMs) enable robots to follow novel instructions without task-specific policy training, yet existing VLM-based agentic robots frameworks or robot use agents are too slow for dynamic environments, because they pause to generate code or invoke tools. Motivated by the hypothesis that the frozen VLM's internal attention already encodes rich spatial and action information, we present Latent2Target, a control interface that reads continuous action targets directly from VLM latents. The lightweight probe extracts these targets from attention maps after the prefill, requiring neither token decoding nor external perception models. The trained probe with Latent2Target localizes targets more accurately than decoded bounding boxes, decoded points, and VLM-assisted SAM~3, while running 17 times faster than decoded boxes. Built around Latent2Target, we develop RoboLive to leverage the VLM to compose compact motion blocks into task-specific plans, executed by a multi-rate harness that decouples event-driven composition, continuous latent grounding, and 20\,Hz control. On LIBERO-PRO evaluated without pausing the simulator, \SystemName{} succeeds 6 times faster than the strongest robot use agent baseline, and achieves the highest success rate at every time budget. On a real-time benchmark for grasping moving objects, RoboLive succeeds where all baselines fail, and it transfers zero-shot to a real robot without retraining.

### 28. OCBC blocks AI agents like Muse from transacting on users’ behalf; other banks discourage use - The Straits Times
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-06T08:00:00+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMiwwFBVV95cUxOTEx0SE9MTHYxWGx4dzRDZktYdlBBUE5jSzQ3TzgzV2U3OUNWRlRLcnpGb3BtUjNOUURiODQ3LU5hTHViXzQ3Q2d6T1hqUE03Uk1NVE4tb2NGMnREV3RJMjZHVWxROTdlS1otZ3BFQnZLSGcwNThBRHlFSl85YmZ1anRoUlBEbVpvS25ZRmR5c1p0UlU3RFJlVVVFVXBud3plWGpXMklGVE9sSXV0YU1maWpKbW9DR1Vkd0t0QW1zc0JyNEU?oc=5
- Summary: OCBC blocks AI agents like Muse from transacting on users’ behalf; other banks discourage use&nbsp;&nbsp;The Straits Times

### 29. Infisical / infisical
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-05T02:01:39.977819+00:00
- Primary source: github_trending
- Focus/tech: AI agents / AI agents
- URL: https://github.com/Infisical/infisical
- Summary: Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents.

### 30. The biggest obstacle to runaway AI is paying for compute
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-04T13:00:00+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/04/the-biggest-obstacle-to-runaway-ai-is-paying-for-compute/
- Summary: A surprisingly mundane obstacle may be keeping AI agents from spreading unchecked: finding and paying for the computing power they need to survive.

## Top Signals By Weighted Score (including already-seen)

### 1. Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning
- Weighted score: 0.50
- Deep score: 0.5
- Date: 2026-12-10T23:05:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.17761
  - Alt: https://arxiv.org/abs/2611.06523
- Summary: Deploying heterogeneous multi-agent systems in dynamic, unknown environments poses significant coordination challenges, particularly when global state information is unavailable and communication is intermittent. Traditional map-based and synchronous coordination methods are inherently fragile in these settings, often failing when moving obstacles corrupt occupancy grids or variable task execution times disrupt step-by-step planning. To bridge this gap, we introduce the Memory-augmented Asynchronous Class-based Multi-Agent Transformer (MACMAT) framework, a decentralized architecture for mapless, target-driven navigation of heterogeneous robotic teams via multi-agent reinforcement learning (MARL). To balance sample efficiency with specialized behavior, MACMAT uses a hybrid parameter-sharing paradigm, pairing a shared neural network backbone for state estimation with class-specific action heads for heterogeneous decision-making. Agents achieve asynchronous coordination by learning to select high-level, temporally extended macro-actions (egocentric navigational waypoints) that advance the team objective. Within this framework, we investigate two primary MARL strategies: decentralized training, where agents act as independent learners optimizing local policies, and centralized training, which uses a transformer-based graph attention network to integrate peer state estimates. We also evaluate different memory architectures--Continuous-Time, Discrete-Time, and Mixed-Memory Recurrent Neural Networks (RNNs)--for handling the variable temporal gaps inherent in asynchronous execution. Evaluated in simulated search and rescue missions with severe communication loss, localization failures, and dynamic obstacles, our framework demonstrates high task reliability, temporal efficiency, and zero-shot adaptability to novel environment scales and team compositions.

### 2. Attacks and Defenses in Decentralized Multi-Agent Systems with Hop-by-Hop Task Decomposition and Delegation
- Weighted score: 0.50
- Deep score: 0.5
- Date: 2026-11-18T19:06:28+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.25056
  - Alt: https://arxiv.org/abs/2611.17883
- Summary: Decentralized multi-agent LLM systems enable independently administered agents, each with its own operator, model, memory, and configuration, to collaborate on complex tasks without centralized coordination. Agents autonomously decompose tasks, execute subtasks and delegate remaining work to peers, enabling scalability and eliminating single points of failure. However, decentralization also introduces significant security challenges, as no single entity has complete visibility into task execution or the authority to enforce correct behavior across agents. In this paper, we systematize threats from malicious agents in decentralized multi-agent systems and propose mitigation techniques. We first design and evaluate attacks against integrity, availability, and confidentiality, demonstrating that a single malicious agent can cause up to 100% task failure, inflate token consumption and runtime by up to 7.7x and 3.2x, respectively, and exfiltrate up to 94% of relevant prior tasks from benign agents. We then present a cryptographic protocol that produces an irrefutable verified execution trace of every action taken in the system and develop an auditor that analyzes these traces to detect and attribute malicious behavior. Evaluations on HiddenBench using gpt-6.1-sol and Qwen3.8-27B-FP8 show that our protocol incurs negligible latency overhead, while the auditor detects and correctly attributes 98% of attacks, including those that comply with the protocol.

### 3. Cognitive Multi-Agent Search and Rescue: Language-Grounded Hierarchical Reinforcement Learning for Collaborative Robotics
- Weighted score: 0.50
- Deep score: 0.5
- Date: 2026-11-09T19:45:28+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.13161
- Summary: Effective search and rescue (SAR) operations require autonomous systems capable of coordinating multiple heterogeneous agents, adapting to dynamic hazards, and aligning with human mission intent. Existing language-guided reinforcement learning (RL) methods primarily focus on single-agent instruction following and lack mechanisms for team-level coordination in complex, partially observable environments. This paper presents a Cognitive Multi-Agent Framework based on Language-Grounded Hierarchical Reinforcement Learning (LG-HRL) that integrates natural-language understanding, hierarchical policy decomposition, and a shared cognitive workspace to achieve cohesive multi-agent behavior in SAR scenarios. Human instructions are interpreted by a large language model (LLM) and transformed into structured semantic cues that guide high-level strategy selection and role assignment across UAV and UGV agents. A formal Language-Grounded Multi-Agent Hierarchical Decision Process (LG-MAHDP) is introduced to model the interplay between semantic grounding, hierarchical control, and distributed coordination. Comprehensive experiments in a simulated disaster environment show that LG-HRL improves learning speed by 2.3 times, increases coordination coherence by 37%, and enhances subgoal accuracy and hazard avoidance by 46% and 31%, respectively. The system achieves 20-30% higher victim rescue rates, demonstrates emergent role specialization, and adapts immediately to human verbal updates. Ablation studies confirm that both the shared cognitive workspace and language grounding are critical to overall system performance. Overall, this work establishes a new paradigm for language-guided multi-agent SAR robotics, demonstrating that semantic grounding combined with hierarchical reasoning enables safer, more efficient, and more interpretable autonomous rescue operations.

### 4. Agent4Crypto: A Dual-Reflective and Market-Feedback-Aligned LLM-Based Multi-Agent System for Cryptocurrency Trading
- Weighted score: 0.50
- Deep score: 0.5
- Date: 2026-11-09T11:57:33+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.12269
  - Alt: https://arxiv.org/abs/2611.12068
- Summary: Cryptocurrency markets provide a natural testbed for autonomous AI agents because they are digital-native, high-frequency, and machine-speed environments, yet existing methods often struggle with non-stationary market regimes, opaque decisions, and fixed aggregation rules. In this paper, we propose Agent4Crypto, a dual-reflective and market-feedback-aligned multi-agent system. The framework coordinates specialized agents for data collection, analysis, risk assessment, reflection, and trading, synthesizing heterogeneous signals from prices, indicators, news, and charts in an interpretable decision pipeline. Our central design is a trader-centric decision mechanism: three style-specific trader agents, Aggressive, Neutral, and Conservative, generate candidate actions and natural-language rationales from the same market context, while their influence is learned rather than manually fixed. A PPO-based gating policy dynamically allocates trader weights through a dual-reflective feedback process. One reflection stream evaluates post-trade decision quality from realized portfolio outcomes and distills reusable lessons into a Financial ReasoningBank for retrieval in subsequent trader prompts, while the other estimates trader-level counterfactual contribution, indicating which style has recently aligned better with market movements. The PPO state combines Counterfactual Contribution Memory with market features, previous trader weights, and current trader actions, so trader influence adapts across bull, sideways, and bear regimes. Experiments on BTC, ETH, and XRP show that Agent4Crypto improves total return and Sharpe ratio over traditional strategies, machine learning and reinforcement learning baselines, and existing LLM-based trading systems, demonstrating the value of interpretable trader competition and market-feedback-driven adaptation in volatile cryptocurrency markets.

### 5. MAASAI: A Tool-Augmented Multi-Agent System for Astronomical Data Analysis
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-23T17:35:44+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.31088
- Summary: Modern astronomical workflows require the coordinated use of specialised software, scientific archives, heterogeneous data, and domain-specific knowledge. Advances in large language models and multimodal foundation models enable natural-language interaction with scientific data and tools. Realising this potential requires integrating these models with established scientific capabilities. We present MAASAI (Multi-agent Astronomy Assistant for Scientific Analysis and Inference), a modular multi-agent system combining foundation-model reasoning, retrieval-augmented knowledge, and specialised astronomical tools within a graph-based execution framework. MAASAI coordinates request preparation, planning, execution, and response synthesis via specialised workers. Its architecture supports native and external applications, artefact and provenance management, optional human approval, and configurable inference backends, including fully local deployment with open-weight models. Motivated by SKA-era data-analysis challenges, MAASAI is also designed to support other astronomical domains. We evaluate MAASAI through radio-image benchmarks, single- and multi-step workflow demonstrations, and literature-grounded reasoning. Compared with a commercial-model baseline, MAASAI improves macro-averaged F1 scores from 0.53 to 0.72 for extended/diffuse emission classification and from 0.37 to 0.88 for source morphology classification. Workflow demonstrations show the coordination of measurements, source extraction, archive queries, and catalogue processing. A 94-question literature benchmark yielded generally favourable automated assessments, with comparable ratings from a pilot expert evaluation of 59 answers. These results highlight how tool-augmented multi-agent systems extend foundation-model reasoning to specialised astronomical analyses through established scientific software.

### 6. Reasoning on Call: Efficient Agentic Robot Control for Long-Horizon Robot Manipulation
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-19T16:18:14+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.26341
  - Alt: https://arxiv.org/abs/2612.19034
  - Alt: https://arxiv.org/abs/2611.31173
  - Alt: https://arxiv.org/abs/2611.08209
- Summary: Large multimodal models can support long-horizon robot manipulation, but frequent model calls incur substantial latency and token costs. The central challenge is determining when agent assistance or intervention is needed and whether errors require correcting robot execution, subtask planning, or both. To address this problem, we propose RoC (Reasoning on Call), an efficient framework that coordinates a low-level policy and a high-level reasoning agent through an online task-state monitor. The monitor combines temporal visual observations with ordered interaction memory to jointly estimate progress within the active subtask and predict its successor. These predictions guide event-triggered agent review for coordinated execution repair and plan revision. Verified outcomes govern memory updates and subtask transitions, allowing routine execution to remain with the policy while reasoning focuses on decisions requiring additional assessment. On RMBench, RoC improves task success rate by 24.0 percentage points and reduces token consumption by 65.3% compared with the strongest agent-based baseline. It also outperforms the strongest policy-based baseline by 15.1 percentage points in task success rate. Real-world experiments further validate its effectiveness across three long-horizon manipulation tasks. Overall, RoC supports efficient agent intervention and coordinated recovery across execution and planning for long-horizon robot manipulation.

### 7. Evaluating Language Models as Orchestrators in a Tool-First Biomedical Discovery Platform
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.11.13.766436
- Summary: Large language models (LLMs) increasingly orchestrate agentic biomedical discovery systems, but cloud deployment raises concerns about inference cost, data privacy, and governance. Small language models (SLMs) that run on-premises are an alternative, provided they orchestrate scientific tools about as well as larger models. We built a tool-first, multi-agent system for scientific discovery in which an orchestrator coordinates six specialized tool systems: differential expression, literature retrieval, pathway enrichment, network-based gene prioritization and knowledge-graph analysis, perturbation signature matching, and structural/druggability assessment. In a tool-first design, specialized tools supply the domain knowledge and computation, so the model's main task is coordination, e.g. choosing tools, passing the right parameters, calling them in the right order, and carrying results across turns. With the tools, prompts, workflow, and benchmark held constant, we compared three orchestrators, Gemma 4 (26B, open-weight and locally deployable), Gemini 2.5 Flash, and Claude Sonnet 5. Evaluation used a custom benchmark of 104 single-turn and multi-turn tests, an LLM-as-judge protocol (groundedness and evidence validity), tool-use accuracy and efficiency metrics, and blind expert review. On single-turn tasks, the three models performed comparably, and reviewers did not rate the SLM below the larger models. In multi-turn tasks, Claude Sonnet 5 showed marginally higher evidence validity, Gemma 4 was weakest when parameters had to be assembled across turns, and all three models struggled with tool ordering on memory-dependent tasks. These differences were illustrated with case studies. Finally, we propose strategies to help SLMs address the multi-turn limitations and support cost- and privacy-aware deployment.

### 8. WorkflowArena: Benchmarking Executable Workflow Orchestration in LLM-Based Multi-Agent Systems
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-09T18:45:28+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.12856
  - Alt: https://arxiv.org/abs/2611.33242
- Summary: Large language model agents are increasingly deployed as multi-agent systems rather than as a standalone model operating within a single context. Recent agent harnesses allow the model to instantiate worker agents and to author the executable workflow that coordinates them, shifting the design of system structure from developers to the model at run time. The quality of this organization therefore constitutes a distinct capability, yet existing benchmarks either measure end-to-end task completion or evaluate coordination under structures specified in advance. We formalize this capability as workflow orchestration and introduce WorkflowArena, a benchmark of 145 long-horizon tasks spanning 8 professional domains, from software engineering and formal mathematics to legal analysis and 3D production. Each task specifies an initial workspace and an integrated deliverable composed of interdependent components, which is assessed by a hidden verifier. Agents determine autonomously whether and how to delegate, and all delegation is recorded, enabling joint evaluation of deliverable quality and the organization of the underlying work. Experiments with nine models show that no single configuration performs best across all domains and that systems exhibit distinct delegation strategies: at high effort, Claude models in Claude Code invoke workflows less frequently but with larger worker groups, whereas GPT models in Codex delegate more frequently in smaller units. When the executing model is held fixed on a challenging subset of tasks, workflows authored by Claude Opus 5.5 substantially improve weaker executors, indicating that workflow organization is itself a measurable determinant of task performance.

### 9. Multi-Modal Multi-Agent System for Bridge Operation and Maintenance based on Large Language Model
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-02T08:26:24+00:00
- Primary source: arxiv
- Focus/tech: cognitive outsourcing, AI agents / AI agents
- URL: https://arxiv.org/abs/2611.02738
- Summary: Bridges are critical transportation infrastructure, and reliable operation and maintenance (O&M) is essential for traffic safety and long-term structural performance. However, bridge O&M faces key bottlenecks: no unified architecture coordinates heterogeneous resources; model inferences lack clear links to physical-mechanical laws; and experts' tacit knowledge remains difficult to formalize. This study proposes a knowledge-enhanced autonomy formalization methodology and apply it to construct the Bridge O&M Multi-Modal Multi-Agent System (BOMMA), which integrates heterogeneous diagnostic actions, physics-mechanics-informed representations, long-term memory, and structured experiential knowledge within a coordinated multi-agent workflow, enabling interpretable and traceable scheduling, analysis, and decision-making. On 3,492 multi-source instructions, the proposed method achieves scheduling recalls of 85.37% for simple and 99.40% for composite tasks, with 95.35% BERT F1-score for O&M action reasoning. Ablation studies confirm the contributions of the components in the autonomy. This study bridges general LLM reasoning and specialized bridge O&M requirements.

### 10. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-11T15:17:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.18668
- Summary: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

### 11. Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-10T06:10:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.16188
- Summary: Large language model-based multi-agent systems (LLM-MAS) improve reasoning through structured exchanges of answers, critiques, and revisions, with communication topologies determining how information flows among agents. Final-answer accuracy remains the ultimate task objective, but it is a coarse signal for topology discovery: topologies with similar accuracy can differ in their tendencies to preserve correct upstream group decisions and recover from erroneous ones during inter-agent communication, revealing complementary strengths that accuracy alone obscures. To quantify these behaviors along LLM-MAS communication trajectories, we introduce two fine-grained process metrics: Truth Retention (TR) and Error Correction (EC). Bi-objective optimization over TR and EC yields an empirical Pareto-frontier set of communication directed acyclic graphs (DAGs) with distinct retention--correction profiles. We theoretically show that selecting from a complementary DAG set can yield higher final accuracy than any individual topology. We then introduce four paradigms for using these complementary topologies under increasing observation and computation budgets. Experiments on 12 datasets demonstrate state-of-the-art performance, with our best strategy improving overall accuracy by up to 36.4% over general baselines. These findings demonstrate the utility of TR and EC as fine-grained process signals for identifying complementary communication topologies, whose diversity can improve final-answer accuracy.

### 12. Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-02T18:52:12+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.04330
- Summary: Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. StageCraft iteratively reconstructs a task-relevant articulated 3D scene from RGB views, estimated depth, object masks, camera calibration, and robot state, and uses it as a resettable sandbox. After a failed rehearsal, the agent inspects the failure and revises the action or scene before replanning. Before sending a trajectory to the robot, StageCraft reviews it against task-specific criteria, verifies that the source observation is current, and checks velocity limits. Observations from guarded execution inform the next scene update. Rehearsal and execution evidence guides the retention and refinement of reusable scene assets, articulated models, and skills for recurring tasks. Using depth estimated from RGB by Depth Anything 3, StageCraft succeeds on 21 of 46 benchmark instances (45.65%) across 34 task families and achieves an instance-averaged native terminal score of 54.02/100. Rehearsal accounts for 61.6% of all recorded control steps. Compared with Agent-as-Policy on shared successes, StageCraft uses 55.7% fewer arm-movement commands and 12.0% fewer native steps on memory tasks. Code is available at https://github.com/yy-yi/StageCraft

### 13. DC-Bench: Does Agent Memory Keep What Decisions Depend On?
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-01T10:42:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.01503
- Summary: LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.

### 14. ReasModel: An Asynchronous Multi-Agent System for End-to-End Mathematical Modeling
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-26T05:25:01+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.35569
  - Alt: https://arxiv.org/abs/2611.20671
- Summary: Mathematical modeling requires the integration of domain knowledge, mathematical reasoning, data analysis, executable computation, and scientific communication into a coherent solution. We present ReasModel, an end-to-end agent that coordinates specialized modeler, coder, and writer roles through asynchronous multi-type scheduling. Its 3-layer communication and grounding mechanism combines coordinator-mediated information forwarding, indexed per-agent workspaces, and artifact metadata to preserve modeling decisions and computational evidence throughout the workflow. We further introduce MathModeling-Bench, a Chinese-language, report-native benchmark comprising 46 authentic CUMCM problems, their original statements and contest-provided data and supporting files, where supplied, and 282 weighted problem-specific requirements. The benchmark evaluates complete reports in terms of problem-specific fulfillment, general modeling quality, and visual quality. ReasModel outperforms the evaluated base-model and existing-agent baselines on both our newly constructed MathModeling-Bench and the public MM-Bench, gaining 18.25 points over the strongest baseline on MathModeling-Bench. On MM-Bench, it also reduces output-token consumption by 23.7% and runtime by 32.6% compared with the existing LLM-MM-Agent under the same backbone.

### 15. One Ocean, Many Tasks: A Data-Grounded Simulation Suite and Benchmark for Marine Robotics
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-25T18:58:56+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.34925
- Summary: Simulation is essential for marine robotics, yet existing platforms often trade off between visually realistic worlds, high-throughput experimentation, and ocean-condition realism grounded in real data. We present OneOcean, a data-grounded simulation suite and benchmark built around a unified spatiotemporal ocean-environment product that harmonizes bathymetry with data-driven currents and tides, with optional pollution fields for cleanup-related evaluation. On top of this environment representation, OneOcean defines a task ladder spanning navigation and station-keeping under currents, waypoint and route following, depth-profile tracking, area scanning, pipeline inspection, and multi-agent coordination, including formation transit, fish protection and patrol (herding), and surface pollution localization, containment, and cleanup. The suite supports multi-agent settings with 2-10 vehicles. Our simulator supports three to six Degrees of Freedom (DoF) and produces standardized metrics and reproducible run manifests, enabling consistent aggregation across tasks, difficulties, and scaling settings. Experiments across dataset variants and scenes systematically stress planning and control under data-grounded disturbances and reveal trade-offs among heuristic baselines, Behavior Cloning (BC), and a Large Language Model (LLM)-based planner.

### 16. RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-25T16:39:10+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.34675
- Summary: Robots should adapt to unfamiliar environments and acquire new skills through interaction, then execute those skills efficiently with practice. Vision-language-action policies provide efficient control, but often need additional human demonstrations to handle unfamiliar settings; reasoning agents can discover solutions using broad prior knowledge and robot-control APIs, but repeated deliberation and repair are costly. Inspired by human learning through reasoning and practice, we propose RoboEvo$^2$, a framework for recursive harness-policy co-evolution. In Policy-to-Harness (P2H) evolution, policy failures guide a coding agent to search complementary Code, Code+ICL, and Code+Policy routes, consolidating verified solutions into reusable skills, routing strategies, and experience memory. In Harness-to-Policy (H2P) evolution, verified trajectories provide supervised training, while Counterfactual Preference Distillation (CPD) teaches the policy to favor successful corrections over failures from the same starting state. The improved policy provides stronger motor skills for subsequent search, while its remaining failures redirect harness evolution, closing the reciprocal loop. Through recursive co-evolution without additional human demonstrations, RoboEvo$^2$ improves standalone success from 11.0% to 84.1% and hybrid success from 30.4% to 90.5% on LIBERO-PRO, with similar gains and reduced agentic costs on RoboTwin C2R. Further experiments demonstrate autonomous task acquisition, cross-embodiment harness transfer, and 95.0% hybrid success on the Unitree G1-D. Our models and code will be publicly released.

### 17. Digital Twins for Multi-Agent Systems: When to Trust, What to Change
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-21T03:09:42+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.28517
- Summary: Digital twins of agent networks need to flag unreliable forecasts and help users choose interventions. Both decisions depend on what happens over several steps: an error can spread through the network, and an edit whose trajectory is easy to predict may still yield a poor collective outcome. We ask when information about error propagation improves failure detection and whether a learned twin can select effective network edits despite imperfect forecasts. We propose Propagation-Aware Validation for Networked Digital Twins (PAV-Twin). Its monitor combines Jacobian-based propagation features with recent errors and ensemble disagreement to estimate the risk that a forecast exceeds an error threshold. Its planner simulates each candidate edit and ranks the edits by their predicted collective outcomes. In simulations, the monitor gained 0.13 in area under the precision-recall curve on larger oscillator networks with familiar topologies and 0.09 on larger networks with held-out topologies, relative to a graph baseline without propagation features. Gains were small in contractive consensus. Giving the graph baseline the same features narrowed the gap. In a separate planning study, ensemble simulation recovered about 99% of the possible improvement over random intervention selection in oscillators and nearly all of it in consensus. With a simplified oscillator twin, selecting by predicted outcome also gave lower regret than selecting by trajectory fidelity. These results show when propagation features help flag unreliable forecasts and why the quality of intervention choices should be measured directly.

### 18. Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-20T14:55:07+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2611.27689
- Summary: Vision-language model (VLM)-based agents offer a promising approach to robotic manipulation, yet remain limited by inadequate memory organization, uncertain failure attribution, and limited reuse of execution experience. We propose Embodied-Harness, a dual-agent framework that improves manipulation by refining the execution harness without updating model parameters. The Actor interacts with the environment through a robot-control interface, while the Reflector converts execution evidence into reusable operational guidance. Hierarchical Memory Architecture maintains short-term execution context and long-term experiential knowledge to support execution and reflection. Evidence-based Experience Reflection grounds failure diagnosis in observed interactions, while Recursive Harness Self-Improvement refines operational guidance across successive attempts. Experiments on RoboTwin 2.0, RoboSPA, and RMBench demonstrate the effectiveness of Embodied-Harness in generalization under environmental variations, spatial reasoning, long-horizon planning, and memory-dependent manipulation. Our method achieves success rates of 82.4%, 76.7%, and 94.4% on the three benchmarks, respectively. Real-world evaluation further yields an average success rate of 96.7% across three manipulation tasks. These results highlight the potential of Embodied-Harness to improve robotic manipulation through experience-driven harness self-improvement.

### 19. NeuroImgAgent: a multi-agent platform for cross-species fMRI analysis with evidence-gated quality control
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-19T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.11.19.767770
- Summary: Cross-species functional MRI analysis requires coordinating specialized workflows and assessing intermediate outputs. We present NeuroImgAgent, a multi-agent platform driven by large language models that translates natural-language requests into workflows for humans, macaques, rats and mice. Quantitative checks and vision-language model assessments determine whether processing continues, enters bounded recovery or stops. Across 268 paired cases, preprocessing metrics were broadly comparable to those of fMRIPrep, AFNI and RABIES. With GPT-5.5, NeuroImgAgent corrected 111 of 120 induced orientation errors and passed all 52 intent-recognition and planning tasks, 8 of 9 recovery tasks and 11 of 14 tool-construction tasks on NeuroAgentBench. In 120 paired challenge cases, the full configuration increased usability from 76.7% to 92.5%, as assessed by blinded experts, and reduced unusable outputs delivered without warning from 18.3% to 4.2% of cases relative to quality-control ablation.

### 20. Heave-Ho: Decentralized Long-Horizon Multi-Humanoid Collaboration
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T06:21:03+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2611.22275
- Summary: Collaboration promises to extend humanoid capabilities beyond what individual robots can achieve. However, realizing this potential requires coordinated whole-body interactions, coherent long-horizon planning, and precise synchronization across robots. We introduce Heave-Ho, a decentralized framework for long-horizon collaborative multi-humanoid loco-manipulation. At the low level, we develop a multi-agent post-training framework that adapts a humanoid foundation tracking model to physically coupled interactions between humanoids, enabling coordinated decentralized control from local observations alone. At the high level, we train a vision-language planner and design a speech-based leader-follower coordination mechanism to synchronize decentralized execution without network communication. Trained with two identical humanoids, our system scales to teams of up to ten robots and generalizes to heterogeneous teams without retraining. To benchmark these capabilities, we introduce HH-Bench, comprising 12 tasks involving teams of 2 to 10 humanoids, including heterogeneous teams. Systematic evaluations show that Heave-Ho consistently outperforms baseline methods, while real-world experiments demonstrate robust decentralized collaboration across challenging tasks.

### 21. Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T05:47:01+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.22245
- Summary: Multi-agent delegation lets LLM systems distribute evidence collection across workers with separate contexts. This creates a consistency challenge: facts retrieved by workers may be missing from the evidence available to the lead for a joint conclusion. We introduce a benchmark and evidence-flow profiler for studying multi-agent memory inconsistency through controlled factual conflicts in Harvey LAB document-review tasks. Pooled across three models with comparable generation spending, requiring delegation increases retrieval of both conflicting claims from 50.2% to 68.7% relative to single-agent execution, yet conflict detection falls from 16.2% to 13.2%. Within this setting, workers report both claims for only 35.2% of retrieved pairs, and pooled matched comparisons show higher detection than single-agent execution when one worker reads both claims but lower detection when the claims are split across workers. Worker-to-lead handoffs are a central target for improving conflict detection in multi-agent LLMs.

### 22. EvoDisco: Strategy Discovery for Evolving Agent Memory
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T02:37:56+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.22102
- Summary: Large language model agents accumulate experience in memory, and how that memory evolves during interaction is as important as what it stores. Recent methods update memory online, yet both the operators that transform memory and the rules that select them remain fixed by design. We propose EvoDisco, which formulates agent memory evolution as evolutionary strategy discovery: the agent must discover which operator to apply, when to apply it, and how to instantiate it, rather than rewriting memory under a static operator schedule. A learnable policy conditions on the current memory state and recent task history, then selects and instantiates one of four semantic operators---Abstract, Refine, Bridge, and Reframe---which respectively compress related memories, decompose overloaded entries, connect weakly linked experiences, and reorganize retrieved reasoning chains. The policy is updated with a bi-level fitness. An inner signal scores each transformation using a retrieval-quality improvement regularized by memory complexity. An outer signal scores strategic efficacy over a window of past decisions, combining historical operator-utility regret, utility-prediction error, and selection diversity. Under a one-pass online plus frozen-transfer protocol on ALFWorld, WebShop, and LifelongAgentBench (OS and DB), EvoDisco improves over strong memory baselines including MemP and MemRL. The largest gains are on ALFWorld ($+8.8$ online / $+12.9$ frozen-transfer points over MemP; $+16.4$ / $+17.9$ over MemRL). Ablations attribute these gains to both fitness levels and the operator library.

### 23. From AI-Enabled Remote Patient Monitoring Toward Agentic Robotics: Embodiment, Governance, and Care Integration
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-13T17:59:40+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics, AI decision delegation / AI agents
- URL: https://arxiv.org/abs/2611.18484
- Summary: AI-enabled remote patient monitoring is evolving beyond passive data collection toward agentic AI systems that interpret patient states, coordinate care, and initiate action across domestic and clinical settings. This structured scoping review finds that mature agentic care has not yet emerged: Most systems remain human led, while stronger decision-action coupling and embodied AI remain largely confined to prototypes and pilots. Healthcare robotics makes the transition from monitoring to action especially visible by translating AI-generated recommendations and decisions into speech, movement, prompting, physical assistance, escalation, and care coordination, making embodiment, clinical integration, human oversight, and governance fundamental design requirements. Further progress requires safe and interoperable care architectures in which intelligent components operate through clinically validated and accountable workflows. We propose agentic robotics as a future direction for supervised systems embedded in the care ecosystem, connecting AI agents and robots with clinicians, caregivers, and patients through auditable workflows that can be interrupted and remain subject to human oversight and explicit AI governance.

### 24. On Private Knowledge Retrieval and Private Inference for secure multi-agent systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-10T07:43:02+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.13696
- Summary: Multi-agent systems provide a convenient framework for the massive deployment of agents based on Large Language Models (LLMs). It provides a sound framework where agents can interact with existing software to perform actions in an autonomous way. Agentic AI is the new term to denote these AI-based autonomous systems. In real multi-agent systems, agents need to deal with malicious agents some of which can exploit security vulnerabilities to do harm. A memory poisoning attack is an example of exploiting a vulnerability to modify agents knowledge and, thus, affect its behavior. In an agent, there are different types of memory systems (semantic, episodic, and short-term) which have their own characteristics and for which different memory poisoning attacks may be developed. In this paper we focus on semantic memory, we discuss its attack, and mitigation strategies. We introduce private knowledge retrieval and private inference. We propose a signature system in the knowledge base to prevent from undesired manipulation. This should avoid memory poisoning attacks by introducing security by design in the construction of the semantic memory. In our architecture, an agent contains a local Prolog-like inference system (i.e., using Horn clauses to represent knowledge) which accesses an external knowledge base to get the required knowledge. This externally signed knowledge base is accessed privately. We provide different implementations in Python using different privacy levels including k-anonymity and information-theoretical privacy (IT-PIR).

### 25. A Common Recognition Architecture Across Memory Scales
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-09T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / neural interfaces
- URL: https://www.biorxiv.org/content/10.64898/2026.11.04.764437
- Summary: Recognition decisions occur across memory episodes that vary vastly in scale, from compact single-item episodes to extended experiences involving hundreds of items. To test how memory scale shapes the neural mechanisms underlying old/new judgments, we recorded EEG while participants performed a recognition memory task across set sizes ranging from 1 to 128 items (spanning 2 to 256 recognition judgments). Classic electrophysiological signatures of recognition, including frontal and parietal old/new effects, persisted continuously across set sizes. Furthermore, multivariate neural classifiers trained on small memory scales generalized robustly across set sizes. Rather than revealing distinct neural formats, increasing memory scale produced systematic, continuous shifts in the timing and strength of a shared recognition response: signals emerged progressively later and weaker at larger memory scales. Temporal-alignment and cross-correlation analyses demonstrated that responses across scales followed a common waveform trajectory, with timing shifts propagating into motor response preparation. Finally, individual difference analyses revealed that this common recognition format exhibits scale-dependent behavioral relevance, tracking working-memory capacity at smaller scales and long-term memory performance at larger scales. Together, these findings demonstrate that recognition signals share a common neural format across scale while changing dynamically in timing, strength, and behavioral relevance, providing evidence for convergence onto a shared recognition architecture.

### 26. Coordinated Mixed-Precision KV Cache Quantization for Efficient LLM-based Multi-agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-06T17:07:35+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.10096
- Summary: LLM-based multi-agent systems solve complex tasks through collaboration, but their growing, simultaneously resident key-value (KV) caches create a memory bottleneck. Applying single-model quantization policies independently ignores differences in agents' precision needs, potentially degrading collective reasoning. We introduce Coordinated Mixed-Precision KV Cache Quantization (CoMixKV), which combines online sensitivity estimation with joint agent-layer bit-width allocation under a shared memory budget. To our knowledge, CoMixKV is the first mixed-precision KV-cache quantization framework to jointly allocate precision across simultaneously resident agent caches under such a budget. The estimator derives sensitivity from a local attention-error bound using recent queries, keys, and values, without calibration data, trial quantization, or additional model passes. A shared controller combines these scores with remaining quantizable capacity and byte-level storage costs to minimize total estimated error. Allocations are refreshed as agents start or finish and new observations become available. Selected widths apply only to newly quantized blocks; recent states retain native precision and previously quantized blocks remain unchanged. Across four benchmarks and three LLM backbones at average 2-bit, 3-bit, and 4-bit settings, CoMixKV achieves strong accuracy against the evaluated quantization baselines. At the average 3-bit setting on Gemma-4-31B-it, it achieves 68.35% average accuracy, exceeding the strongest quantized baseline by 0.59%. On Qwen3-32B, it reduces peak KV-cache memory by 32.08% and achieves a 1.38x inference speedup over FullKV.

### 27. HomeLoop: A Simulation Framework and Benchmark for Robot-IoT Coordination in Everyday Domestic Assistance and Safety
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-06T02:54:11+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2611.08914
- Summary: Recent progress in embodied robotics is bringing robots closer to deployment in homes, as vision-language models (VLMs) are demonstrating significant advances in reasoning, making VLM-driven robots promising home assistant agents. These agents will often be introduced into homes that already have cameras, Internet of Things (IoT) devices, and residents with wearables. To fulfill their potential, they need to integrate with existing smart infrastructure and reason through ambiguous scenarios: a smoke alarm may come from a pan about to ignite, a pan already on fire, a resident cooking or a faulty sensor, and each calls for a different response. To that end, we introduce HomeLoop, a simulation framework and benchmark built on Isaac Sim that combines robot bodies, networked devices and wearables, simulated residents and visitors, faulty sensors, and hazards that evolve over time. Our benchmark is composed of 20 tasks across five families grounded in real-world household hazards and needs, and designed so that the same alert can have different causes. A runtime monitor scores each episode with temporal-logic checks on the final outcome and the actions along the way, and every action carries a predefined cost. We evaluate six open-weight and proprietary VLMs. The best achieves a family-balanced score of 61.9%, and across models we see a pattern of over-reaction: failed episodes involving prohibited interventions outnumber those involving missed required interventions by more than two to one, with models often shutting off the stove before investigating the alarm's cause. HomeLoop is an extensible foundation intended for use in research on robot-IoT coordination, long-term memory, proactive assistance, and privacy-safety trade-offs. HomeLoop will be released with 2,100 home layouts that can be automatically furnished in diverse configurations, five robot bodies and 20 networked device types.

### 28. ATC: Agent Trajectory Control for Role-Contract Enforcement in Black-Box Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-03T04:57:47+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.04321
- Summary: Multi-agent LLM systems assign different responsibilities to different agents: one plans, another retrieves evidence, another verifies, another executes. This division of labor is only meaningful if each agent stays within the functions it is authorized to perform. Over many turns, however, an agent can produce a locally reasonable message that exercises authority belonging to another role: a verifier that begins planning, a retriever that asserts unsupported conclusions, an executor that changes state no one approved. We formalize this as role drift, a turn-level breach of an agent's role contract. We introduce Agent Trajectory Control (ATC), which makes each role's authority explicit as a contract and enforces it at the point where a message would enter the shared conversation. ATC scores a proposed output for out-of-role deviation, leakage into the functions of other roles, impermissible speech acts, and logical contract breaches, then computes a leakage-regularized target that constrains regeneration; the revised message is re-checked before admission. Enforcement acts on the message rather than the generator, so ATC governs agents whose internal representations are unavailable. Across homogeneous and heterogeneous teams, ATC improves task performance and role consistency while lowering role-drift energy relative to strong baselines spanning prompting, memory, workflow control, and activation editing, with the largest gains under explicit role-confusion stress tests and in larger, more diverse teams.

### 29. Agent Memory as Rate-Limited Filtering: Explicit State Outlasts Long Context Beyond a Reader-Dependent Horizon
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-02T01:09:24+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.02361
- Summary: Can a language model that reads the full history of an access log say whether a service may act now? On an executable benchmark of grants, withdrawals, reinstatements, expiries, groups and change windows under a known policy, scored on pairs of histories that differ only in the order or one field of the deciding events, open models of 7 to 32 billion parameters fall from 72 to 86 percent after eight or sixteen events to 48 to 55 percent after 256, while reasoning-trained 32B models reading the current state reach 96 and 98 percent. A reasoning model of 120 billion parameters trails the state by four and seven points at 256 and 512 events and by about ten at 1,024, so the length beyond which explicit state outlasts long context grows with the reader. We treat agent memory as recursive filtering. The decision depends on the history only through a state whose size is set by the number of tracked keys. A store holding fewer component records than the state forgets on a time scale set by its capacity, and a reader model predicts its accuracy within 0.02 on average in a registered test. Retaining log lines without regard to time order errs with probability approaching one half, a bound that is attained. A filter in which a model parses each line and an explicit rule applies the updates answers 80 to 89 percent at 256 events and beats relevance retrieval, model-kept ledgers, a reimplementation of StateMem and the Mem0 library. A retriever that selects at query time the lines the queried state depends on matches it at 256 events on the first domain, so what decides is selection by the state's dependencies, which the filter performs when writing, without the query. Applying parsed updates themselves, the models fall to 58 and 59 percent. A frozen replication on a second domain with fresh wording reproduces the horizon.

### 30. Head movement allocation in freely-moving macaques learning object-context sequences
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-02T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.1101/2023.12.11.571113
- Summary: Flexible learning and long-term memory are hallmark features of primate cognition that are shaped by interactions with changing environments. A comprehensive understanding of these brain-body-environment interactions requires minimal constraints on behavior, and environments rich with conditional cues that encourage diverse behavioral dynamics. In this study, we introduce a multi-level enclosure (Treehouse) that allows for independent control of spatially distributed touchscreens for studying cognition in freely moving macaques. To test flexible learning, two monkeys completed trials consisting of a regular sequence of conditional object choices (targets) across four distinct spatiotemporal contexts (screens). Both monkeys acquired numerous unique, conditional object-context sequences without detriment to new learning as memoranda accumulated. They also successfully recalled their correct choices after weeks without exposure. To assess how monkeys allocate movement during learning and memory-guided decision making, we tracked their head kinematics and used recurrent neural networks to decode different aspects of their engagement with the environment during the choice epoch of the task. One such model predicted the position of the object about to be touched, including on error trials, tracking overt gaze towards objects. Separate models decoded sequence corner, the ordinal step, and the individual screen stations the monkeys occupied, despite identical stimulus layouts and behavioral demands at each station. Head movements also showed efficiencies that the task did not require: under conditions of uncertainty, monkeys were biased in their initial search locations to the targets that were closest to reach, and across days they made smoother head movements as training progressed, with no change in accuracy. These results demonstrate the potential of immersive 3-D environments, in which body kinematics can shed light on animals' goals, and reveal that situated learning …
