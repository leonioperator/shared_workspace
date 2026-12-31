# Blindspot Signals Report - 2026-12-31

- Source export: `/opt/apps/haier/exports/evolution_signals_20261231_020808.json`
- Total signals in export: 5000
- Agent-relevant raw signals: 719
- Deduped/weighted signal clusters: 666
- Novel vs previous reports: 379
- Filter: `focus_area` or `technology_type` contains `AI agents` or `AI decision delegation`
- Deduping: same-event headlines across multiple sources are clustered once; source coverage boosts weighted score.

## New Signals Since Previous Reports

### 1. Organizational AGI: From Autonomous Agents to Self-Evolving Organizations
- Weighted score: 0.60
- Deep score: 0.6
- Date: 2026-12-24T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.31967
- Summary: Human civilization achieves major breakthroughs in science, engineering, and global commerce not through isolated individuals, but through lasting organizations whose clear roles, shared memory, and operating rules outlive any single member. By contrast, modern AI research still concentrates capability inside standalone foundation models or wires prompted agents into temporary chat pipelines with fixed roles. While effective on short tasks, static pipelines break down over long horizons: context disappears across sessions, unchecked edits to shared files or databases trigger cascading errors, and replacing one agent erases unwritten teamwork habits. Bridging organization-centered multi-agent design with foundation models, this paper formulates Organizational AGI, shifting the target of general intelligence from a single model to a persistent, self-evolving agent organization that adapts its roles, communication structure, shared memory, and collaboration rules under strict safety controls. We formalize five organizational work levels, a two-axis maturity framework separating organizational autonomy from operational assurance, a four-module reference architecture covering collective cognition, environment execution, organization coordination, and safety governance, and a cost-benefit self-evolution objective ensuring structural updates earn back communication and human review costs. Quantitative analysis across 210 agent architectures and benchmarks shows that adapting communication structures, updating coordination code from past runs, and storing shared collaboration rules help teams outperform fixed pipelines and retain performance when agents are replaced. Even so, sharp accuracy drops on complex enterprise tasks and multi-year simulations show that building reliable long-lived agent organizations remains a major open challenge.

### 2. LiveAct: A Lightweight Agentic Full-Duplex Speech-to-Speech Framework
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-12-19T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://huggingface.co/papers/2612.32383
- Summary: End-to-end full-duplex speech models continuously process incoming audio and autonomously decide when to listen and speak, enabling more natural interaction than turn-based cascades. However, full-duplex dialogue demands second-level immediacy, whereas agentic tasks require long-horizon reasoning, schema binding, and variable-latency tool execution. Existing approaches either embed tools inside monolithic acoustic models, which scales poorly under spoken disfluency, or train collaborative architectures with tens of thousands of hours of supervised fine-tuning and costly reinforcement learning. We propose LiveAct, a lightweight agentic full-duplex framework that decouples floor control from asynchronous tool execution while utilizing only 1,082 hours of speech. LiveAct combines a minimalist 1s-clock delegation interface, a two-stage distractor-aware training strategy, and a non-blocking harness with optional causal speech recognition grounding and instant mid-turn barge-in abort. Across multiple benchmarks spanning duplex agentic evaluation, full-duplex interaction, and spoken dialogue, LiveAct achieves frontier open-source performance, matches or surpasses leading proprietary real-time systems in several aspects, and preserves general spoken intelligence with sub-second steady-state speaking latency.

### 3. REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-29T15:20:04+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.46785
- Summary: Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved documents behind distinct role prompts. Conventional exact-prefix caching misses this cross-prefix sharing (44%-69% of uncached prefill tokens overall; 54%-87% along the DAG critical path), driving per-task inference costs on frontier commercial APIs to $0.88-$5.12 per coding task. We present REDKNOT-MLA, a non-invasive cross-prefix deep-state reuse runtime for DeepSeek-V4.1-Flash built atop DeepInfer and deployed on 8x Huawei Ascend 950DT NPU clusters to achieve ultra-low multi-agent inference cost without sacrificing accuracy.

### 4. PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-28T11:36:16+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.44690
- Summary: We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources. Existing coordination approaches often rely on centralized methods, iterative consensus methods, or opaque learned policies, raising challenges related to scalability, communication overhead, and interpretability. To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC). In PSC, each agent communicates a scalar \emph{priority signal} reflecting the urgency of its resource needs, without requiring it to disclose its internal state variables. Based on the agents' priority signals, a coordinator computes a scalar \emph{stress signal}, which the agents use together with their own priority signals to determine their resource utilization decisions. This design enables decentralized policy execution with only one round of communication. We show how PSC policies can be represented as ordered decision trees, providing an interpretable representation of the coordination mechanism. Furthermore, we show that monotone leaf assignments always exist and can be synthesized by a linear program, that guarantees by design, that the expected resource utilization never exceeds the capacity. We evaluate the approach through a case study of electric-vehicle charging. The results highlight PSC as a communication-efficient, scalable, and interpretable approach to coordination in capacity-constrained multi-agent systems.

### 5. Human-Centered Reinforcement Learning
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-27T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, AI decision delegation / AI agents
- URL: https://huggingface.co/papers/2612.43363
  - Alt: https://huggingface.co/papers/2612.32469
- Summary: Artificially intelligent (AI) agents are increasingly entrusted with making decisions in medium- to high-stakes domains such as healthcare, education, transportation, and cybersecurity. Reinforcement learning (RL) offers a natural and powerful framework for training such agents through experience, but key barriers to deployment and adoption remain. First, a capable RL agent can behave in ways that violate human expectations, so developing agents that exhibit intuitive behavior is often a prerequisite for human-AI coordination and trust. Second, most RL agents make decisions using deep neural networks, which are challenging for people to understand, even as the ability to explain and audit AI decisions is becoming a formal requirement. Third, designers often rely on simple proxy reward functions; if these are mis- or under-specified, agents can behave in ways that are misaligned with what people actually want. This dissertation advances a human-centered approach to RL to build and investigate AI agents that are interpretable, intuitive, and aligned. Toward intuitive behavior, we design the first RL agent to pass a navigation Turing test and investigate why people perceive its behavior as human-like. Toward interpretability, we develop algorithms for two new dimensions of interpretability in RL: maintaining transparency in multi-agent decision-making and reducing the reliance on human annotations. We contribute a new alignment framing (decision-making) and introduce an algorithm that learns policies whose decision-making aligns with human preferences. Toward behavioral alignment, we contribute a benchmark and datasets for training and evaluating agents on fuzzy, underspecified tasks.

### 6. Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-24T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / robotics
- URL: https://huggingface.co/papers/2612.40783
- Summary: Reusing execution experience is valuable in embodied manipulation because it lets agents improve across episodes without exploring from scratch. However, existing agentic methods mostly summarize past trajectories as text while keeping sensing and control primitives fixed, leaving agents unable to compute 3D geometry or contact criteria across vision, tactile, and force feedback. In long-horizon manipulation, raw multi-turn visual logs also inflate context and obscure whether failures stem from upstream planning errors or local perceptual defects. Here we present Obs2Act, a co-evolution framework that separates execution experience by function into a text memory for task strategies and validated, self-checking executable tools for perception. During execution, a shared Blackboard records the goal, key observations, decision, actions, and verification outcome of each subtask, forwarding compact state cues instead of multi-image histories. After each episode, a retrospective review traces across these records to distill planning shortfalls into text lessons and guide a tool maker to consolidate or repair perception tools. Across three real-robot tasks, three co-evolution rounds improve overall success by 40 percentage points and reduce amortized tokens per successful trial by 44.3% over a text-memory baseline. Once frozen, the evolved stores maintain robustness under camera and object shifts, transfer zero-shot to unseen visuotactile tasks, and raise Qwen3.8 Flash Next success by 60 percentage points on contact-rich insertion. Furthermore, structured Blackboard handoff reduces context input tokens by over 80% without losing failure-attribution or occluded-state accuracy. These findings indicate that coupling symbolic strategic memory with programmatic perception allows embodied agents to accumulate and generalize manipulation skills without parameter updates.

### 7. Session Master Kit: Running a Long-Lived Autonomous Loop
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-23T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.39690
- Summary: Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomous loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from several providers implement the changes, and one human decides. First, decisions persist: tasks, questions, and answers live in an append-only ledger, and a hook can hold compaction back while the master's handover note is out of date. Second, token use is managed through context limits, a short start load, a search index, and model tiers. One developer used the kit in four projects; 1,409 of the 1,498 tasks in the ledger were done at the time of the snapshot. Between two recorded periods, the average context per request of the main sessions fell from about 380k to 185k tokens. With the routine functions automated, a single master session coordinated several projects side by side. In recorded lookups, the index returned 19% less text than the first step of the agents' own text search for documentation and 61% less for code. A separate reviewer agent reported 331 candidate faults and missing tests in the first rounds of 21 review jobs, before release; in a blind trial, single reviews found more than one joint review.

### 8. Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-22T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.37736
- Summary: Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface marker pairs. Collaboration emerges through online multi-agent reinforcement learning (MARL) of a single policy that serves both agents across all tasks. We learn this coordination without captured two-person interaction data by introducing a shared latent action space for planning and control. Both agents operate in this space, which is learned from single-human motion data. The same representation enables us to generate synthetic interaction demonstrations through centralized trajectory optimization in the joint latent action space of the two agents, and use these demonstrations to bootstrap online RL. Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks.

### 9. AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-18T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / robotics
- URL: https://huggingface.co/papers/2612.30173
- Summary: Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and go. Such roles include engaging passersby, welcoming customers at storefronts, and guiding visitors. The environment continues to change while the robot deliberates, and people may interrupt or revise their requests during execution. The robot must maintain autonomy across successive interactions. We present AstraBrain-Agent, a real-time agentic robotics architecture with a fault-isolated, dual-rate runtime harness governed by five explicit invariants. System~1 handles live spoken interaction and safety stops, while System~2 manages the role asynchronously. The runtime combines bounded event-sourced memory, causal ownership of outputs to prevent stale decisions from taking effect, and declarative skills with enforced guardrails. Its design is independent of the skill executor and supports reuse across robot embodiments. It also allows for future extensions, including manipulation policies and gated self-improvement. We hold the foundation models fixed across comparisons to isolate the effects of the architecture. In extended on-robot runs, AstraBrain-Agent operates stably, with no observed increase in foreground interaction latency during concurrent reasoning. We also conduct controlled ablations of self-action provenance and task guidance. Finally, we present a reproducible evaluation protocol that keeps the environment active during deliberation and uses a minimal-pair benchmark for proactive social interaction.

### 10. Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-17T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.29781
- Summary: Current autonomous research systems follow two designs: single-model extended thinking that runs one continuous reasoning trace for hours per problem, or context-engineered multi-agent loops that pass growing narrative summaries across turns. We audit 809 long-context sessions (74,175 planner steps, 123,786 tool calls) and 44 cross-platform transcripts (82.14 MB). Exact file-edit recall stays flat through 510k active prompt tokens (98.11% above 500k versus 98.34% at 100k to 200k, r = +0.0081). Long sessions stall from Frame Lock. Past 200k transcript characters, one untested reduction stop cuts subsequent tool calls by 32.4%, and auto-compaction copies dead coordinate choices and unproved impossibility claims into every restart. We present Amnesic Orchestration, an operating method implemented in LABRAT and ChatSnap that discards assistant prose at episode and model boundaries. Short waves (97,067 median output tokens across 1,916 math episodes) coordinate across Gemini 4 Carbon, GPT-6.2/6.3 Astra, Claude Fable 5.2 / Opus 5.5, Nous Research Hermes 4 / Hermes Agent, and Qwen4 using 1.8k-token zero-LLM Carry seeds (Context Shedding), 50/50 full/amnesia splits, disjoint structural lenses, multi-ring code falsifiers, and zero-import [] Lean 4.37.0 kernel checks. Across 85 rounds, this method proved 2,032 zero-import Lean 4 theorems (<58s bare-kernel replay), including a 12-multiplication division-free monic cubic resultant over any commutative ring (cutting elliptic-curve ZK witness tables 3.73times from 817 to 219 columns), < 2^{0.3400n} all-density modular subset-sum, and 3.18times 10^6times elliptic doubling-orbit compression.

### 11. FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-13T16:02:13+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.23083
- Summary: Multi-Agent Systems (MAS), widely studied with language-model agents, are increasingly extending to embodied agents that collaborate toward a shared goal. In these systems, agents hand off physical work, and each agent builds on the state left by its predecessors. Small errors in the resulting physical states can persist across handovers and compound through subsequent work, jeopardizing the shared goal. We term this error propagation across successive handovers Compounding Gray Failure (CGF), as errors can remain undetected even when an agent considers its own work complete. Preventing CGF is particularly challenging in real-world online scenarios, where unknown future inputs make downstream feasibility difficult to assess using geometric algorithms or predefined geometric checks alone. Existing approaches use vision-language models and world models to assess completed work, monitor execution, or predict immediate action outcomes; these checks can detect local errors yet overlook how seemingly acceptable outputs compromise downstream work. Moreover, practical deployments may combine agents from different vendors accessible only as black boxes, limiting approaches that require inspecting or modifying the agents' internal models. We therefore introduce FleetAlign, a method that aligns black-box agents' decisions with the shared goal by planning across handovers under uncertainty about future inputs. It estimates whether choices keep the acting role's remaining work attainable and, when needed, compares rollouts over sampled future inputs using a world model predicting next states and violation probabilities. We also introduce CGF-Bench, a benchmark for evaluating error propagation across online physical handovers among embodied agents, and demonstrate that FleetAlign achieves lower mean CGF and task failure degree than all evaluated baselines at larger handover scales.

### 12. Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-09T05:09:18+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.14348
- Summary: Multi-agent robot soccer is a challenging mixed cooperative-competitive game, combining long-horizon decision making, complex physical interactions, and complex coordination strategies. Such a setting exhibits substantial non-transitivity, making population-based training a promising approach for effective multi-agent reinforcement learning (MARL). Fictitious Cross-Play (FXP) combines continuous policy learning with counter-policy training to overcome suboptimal team strategies in methods based on self-play (SP) while alleviating the high cost of iteratively training best responses (BRs). However, in robot soccer, with its high-dimensional control and large joint action spaces, we observe that FXP can stagnate in overly conservative play, while growing populations incur increasing evaluation costs. We propose FXP*, a variant of FXP with balanced population evolution that combines empirical dominance pruning with an additive sampling floor to maintain exposure to moderately challenging opponents that can provide useful training signals while reducing payoff evaluation costs. We further introduce causal message aggregation (CMA) to leverage teammate information for better team performance. The framework is instantiated with a hierarchical policy that combines high-level teamplay with pretrained low-level skills. We evaluate the proposed method in wheeled robot soccer, where it outperforms all compared methods in direct competition, with ablation studies supporting the contribution of each component. We further demonstrate teamplay with mid-sized and small-sized humanoids up to 3v3 matches, where the learned policies exhibit emergent coordination behaviours including passing, division of labour, and tactical off-ball movement. More complex teamplay behaviours are showcased on our project page: https://aplumcat.github.io/balanced-population-evolution-website/

### 13. Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-08T12:23:27+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.13060
- Summary: For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide an interpretable foundation for knowledge representation in robotics, existing approaches often struggle to combine low-level hardware descriptions with high-level multi-agent reasoning and human-understandable explainability. In this paper, we present a consolidated view of previous contributions that together form a neurosymbolic framework integrating hardware grounding, formal Description Logic reasoning, and explanation verbalization into an end-to-end affordance pipeline. First, raw robot hardware descriptions are automatically abstracted through an Large Language Model (LLM)-guided pipeline into a populated knowledge graph to capture embodiment morphology. Second, cascaded ontological rules and matching patterns infer single-agent functional affordances and multi-agent cooperative affordances. Third, to bridge formal logic with human operators, we leverage LLMs to translate raw Web Ontology Language (OWL) justification traces into fluent natural language explanations. By unifying hardware-grounded semantic models, single and multi-agent affordance reasoning, and natural language justification, our framework advances transparent, trustworthy knowledge-driven autonomy for collaborative robotics.

### 14. e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T07:27:15+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.10501
- Summary: Vision-language models (VLMs) increasingly serve as the decision-making core of robot agents, yet current evaluations often assess visual question answering in isolation or summarize perception, reasoning, and control through end-to-end task success. We introduce e2RUA, a benchmark and agentic evaluation framework for measuring and improving VLM-driven robot control. e2RUA covers 24 bimanual manipulation tasks under in-distribution, visual, semantic, and behavioral shifts, and failure recovery. A unified protocol interleaves task-aligned visual questions with online execution and combines capability scores with environment-grounded task progress. This assesses perception, task understanding, planning, state tracking, and action execution within the same episodes. Evaluations of five VLMs show that models understand far more than they execute: episodes with fully correct basic-perception, understanding, and planning answers still fail, and accurate 2D pointing does not yield grasp-usable 3D localization. An agentic evaluator then closes the loop by revising the execution harness from capability profiles and execution traces, with the executors and protocol fixed. Five rounds raise three executors' task progress by 13.8-18.9 points and success rates from 0% to 11-19%. The final harness improves progress and success rates on tasks excluded from refinement.

### 15. RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T06:04:58+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.10404
- Summary: LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias offers a measurable diagnostic lens for this gap. We introduce RAIL (Rational- and Human-Anchored Inspection for LLM-based multi-agent systems), a framework for diagnosing cognitive bias in MAS. RAIL uses controlled cognitive-bias probes with rational anchors and empirical human references to construct configuration-aware cognitive profiles, performs representation/inference/action (R/I/A) process attribution, tracks interaction trajectories, and translates selected signals into diagnosis-aligned guidance for external validation. Controlled diagnosis shows that cognitive bias in MAS is a system-level phenomenon: MAS assembly reshapes rather than erases backbone tendencies, and memory, communication, and topology can interact. Across three MAS applications, guidance derived from selected diagnostic signals yields application-aligned, content-specific behavioral changes in some settings, showing that RAIL's diagnostic outputs can remain informative beyond controlled probes.

### 16. Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.10899
- Summary: Coding agents have demonstrated strong 3D generation capabilities, yet accurate single-view 3D scene reconstruction remains a challenge. Their reconstruction decisions primarily rely on 2D observations, leading to frequent spatial inconsistency, missing details, and physical implausibility. Specialized 3D modules can help bridge this 2D-3D gap. However, existing methods often confine coding agents to limited stages of predefined 3D pipelines, severely limiting agents' capability. To address these limitations, we propose Mathes, a multi-agent harness framework that enables coding agents to flexibly orchestrate 3D modules and improve their use through experience. Specifically, 3D subagents autonomously orchestrate standardized 3D tool bricks into executable pipelines, review their results, and return reliable 3D evidence to the main agent, reducing tool orchestration overhead. Meanwhile, we design an evolving advisor to abstract past reconstruction issues and repair outcomes into reusable strategies, guiding agents to prioritize promising repairs. Extensive experiments on Mathes-Bench demonstrate that Mathes outperforms GPT-6 Astra across multiple metrics and generalizes across foundation models and consistently outperforms different coding harnesses.

### 17. Mixed-Initiative Hierarchical Robot Control with Procedural Memory
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-05T05:48:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.08595
- Summary: Hierarchical robot policies typically combine a vision-language model (VLM) for high-level reasoning with a vision-language-action model (VLA) for low-level control. However, these systems remain largely VLM-driven, with limited feedback from execution progress and little reuse of accumulated experience. We introduce MIRA (Mixed-Initiative Reasoning and Action), a hierarchical framework that coordinates reasoning, action, and procedural memory. System 1 jointly predicts robot actions and subgoal execution progress, enabling the VLA to help determine when further deliberation is needed. System 2 operates in three modes (planning, execution, and summary) to maintain milestone-level plans, generate fine-grained subgoals, monitor execution, and distill demonstrations into reusable task recipes. On RoboCasa365, MIRA achieves 45.5% success compared with 16.9% for the released $π_{0.5}$ baseline, and language steering further improves success to 53.7%. On unseen task compositions specified by short goals, a task recipe extracted from a single demonstration video improves success from 3.5% to 9.6%, reaching 16.7% with language steering, without parameter updates. Furthermore, integrating the frozen System 1 into an agentic coding harness achieves 87.9\% success while delegating 71.4% of control steps to the learned policy. These results highlight the benefits of coordinating reasoning, action, and procedural memory for long-horizon robot manipulation.

### 18. EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-05T00:37:47+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.08451
- Summary: Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs. Effective memory management must preserve decision-relevant information at appropriate fidelity while accounting for the cost of updating cached history. We introduce EffiMem, a framework that integrates compression-conditioned visual adaptation, loss-guided memory allocation, and cache-aware execution. EffiMem supports multiple historical representation levels, jointly optimizes memory fidelity and rewrite boundaries according to predicted decision loss and serving cost, and consolidates memory updates through shared suffix reconstruction. Across AndroTMem-Bench and MMLongBench-Doc, our fixed-batch memory controller matches or improves upon performance using the full history while reducing execution time by 61-87%, with additional savings in resident KV usage and uncached computation. Joint planning further reduces historical memory tokens by 50.2% and uncached computation by 57.1% relative to fixed-batch control, with comparable GUI completion. Our results establish that jointly optimizing memory fidelity and cache-aware execution is an effective approach to reducing the cost of long-horizon multimodal agents while preserving task performance.

### 19. PLAMI: Efficient Robot Agents for Long-Horizon Manipulation
- Weighted score: 0.28
- Deep score: 0.2
- Coverage: 2 sources (arxiv, huggingface)
- Date: 2026-12-11T18:59:41+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.19034
  - Alt: https://huggingface.co/papers/2612.19034
- Summary: Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy. It delegates subtasks to the policy and constructs structured execution reports and compact visual summaries to assess progress and diagnose failures. When execution fails, the agent decides whether to retry the policy or make targeted corrections through direct control. This enables our approach to exploit efficient learned motor skills while selectively engaging more costly agent-driven manipulation. All decisions rely solely on robot-accessible information, without privileged environment state or task success signals. We evaluate PLAMI on RoboCasa365, RoboVoLo, and a real UR5 robot. Our approach achieves state-of-the-art performance, with particularly strong gains on long-horizon tasks. On RoboCasa365, PLAMI improves task success by 16.7 points while reducing inference cost by a factor of 3.6 compared with an agent using basic observation and control tools. Extensive ablations demonstrate the benefits of execution feedback for monitoring and selective intervention.

### 20. Living, Governed Agent Memory in PostgreSQL (post-graph-rag) - Continuous-Time Decaying Signals, Concept Overlays, and Self-Auditing Ontologies
- Weighted score: 0.28
- Deep score: 0.2
- Coverage: 2 sources (arxiv, huggingface)
- Date: 2026-12-08T23:36:31+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.14093
  - Alt: https://huggingface.co/papers/2612.14093
- Summary: Long-lived agent memory fails after indexing, not only during retrieval: sources go stale or get retracted, shared entities bridge conflicting eras, flat entity graphs lose thematic structure, and schemas drift unchecked. Destructive overwrites erase historical recall, while SQL DELETE breaks least-privilege audit databases. post-graph-rag (v1.23-v1.27) adds three strictly additive lifecycle layers inside one PostgreSQL database. Continuous-time Signals store unbounded latent direct and propagated accumulators with exact half-life decay, bounded tanh readout, bi-temporal and hub-safe ripples, and zero-residual retraction. A three-layer Concept overlay builds acyclic taxonomic DAGs and risk-tiered self-auditing ontologies. UPDATE-only tombstoning and batched provenance enforce least-privilege governance. Across seven paired PostgreSQL 18 suites (frontier gemini-3.6-flash with an independent three-judge panel plus local models), we isolate each mechanism on fixed graphs. On all 78 LongMemEval knowledge-update instances, relation signals reach 97.44 percent accuracy with 100 percent rank neutrality, while hard chunk filtering reveals a destructive-overwrite cliff on historical/comparative queries (100.0 percent to 28.6 percent, McNemar p = 0.0020). Across five Boeing 10-K filings, naive retraction poisons 63.9 percent of shared hubs and cuts relations by 91.0 percent; hub-safe protection spares 36/36 hubs, and pre-top-k UPDATE-only tombstoning reaches 100.0 percent unanimous accuracy with 1.0000 provenance accuracy and zero deletes. Concept overlays add +12.5 points on thematic synthesis (64.9 percent blind pairwise win rate) with 100 percent dossier suppression, safe-tier ontology promotion flags 12 signature violations, and six-partition retrieval sustains 14.62 QPS with 0.0 percent leakage. Code: https://github.com/crajah/post-graph-rag, https://github.com/crajah/post-graph

### 21. MemGist: Towards Autonomous Hybrid Memory for Large Language Models
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-29T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.45943
- Summary: The growing use of large language models (LLMs) in long-term interactions and long-horizon agentic tasks calls for efficient and reliable memory mechanisms. Recent work has explored native memory architectures that integrate memory operations into the LLM's own computation, enabling efficient and end-to-end trainable memory management. However, existing native memory architectures often suffer from information loss due to latent compression and limited adaptability due to predefined memory management strategies. To address these challenges, we propose MemGist, a native memory architecture featuring hybrid memory representations and autonomous memory management. MemGist encodes historical information into contextualized hidden states of selected memory tokens that serve both as compact working representations and as native indices for retrieving paired verbatim text, balancing efficiency and information fidelity. Through dedicated memory tokens, MemGist autonomously determines what to retain, when to recall latent memories, and when to retrieve verbatim details, enabling adaptive memory management across diverse scenarios. Through three stages of supervised fine-tuning, MemGist progressively learns to encode and utilize latent memories, autonomously manage memory storage and recall, and retrieve verbatim details when needed. We then employ reinforcement learning to further explore and refine memory management strategies. Across diverse benchmarks, MemGist outperforms other native memory architectures. With a 128K-token history, MemGist achieves a 3.66times decoding speedup over the full KV cache baseline. Further analysis also shows that MemGist exhibits strong contextualized recall capabilities. These results demonstrate the effectiveness and efficiency of MemGist in long-term memory tasks.

### 22. From Prompt to Impact: A Multi-Agent System for Causal Analysis with Credibility-Gated Estimation
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-28T21:02:21+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.45560
- Summary: Large language models (LLMs) have shown success in data analysis, but causal inference remains difficult to automate, because a correct estimate depends on identifying assumptions that the data may not support. Existing causal agents focus on individual stages, and they largely leave the decision of whether to estimate to the user. In this work, we introduce CAUSA, a multi-agent system that turns a natural-language question into a credibility-scored causal report and refuses to estimate when the data cannot support identification. CAUSA uses a credibility gate that aggregates continuous assumption diagnostics with a weakest-link safeguard, while deterministic code, rather than the LLM, makes every statistical decision and an independent reviewer checks the analysis. By conducting evaluations on 628 labeled datasets, we show that the gate decides correctly 94.3% of the time with a 1.0% false-proceed rate, and that the router and the gate each address a distinct failure mode (overall accuracy 52.5% to 90.5%). Compared with oci-agent, CAUSA covers more designs and makes more accurate proceed/refuse decisions (97.2% vs. 76.6%) at comparable estimation error, and it recovers all nine canonical published estimates within their confidence intervals. Hyperparameter perturbations change at most 6% of decisions, and decisions are identical across three LLM backbones.

### 23. TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-28T16:03:28+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.45072
- Summary: Dynamic graph memory can organize changing user interactions into retrievable, time-aware entity relations, enabling agents to handle different tasks in a long-running session. However, incomplete handling of information updates creates a new attack surface. We propose TimingAttack, a novel attack that can remain effective after memory updates and defenses. TimingAttack combines three key strategies: (i) using implicit relationship reasoning chains to propagate false information; (ii) rewriting key supporting graph nodes to weaken the support for correct information; and (iii) using text support triple units (TTSUs) to reinforce injected content. Ordinary user injection is sufficient to carry out the attack. In experiments on Graphiti, a widely used memory framework, TimingAttack achieved the highest post-defense attack success rate for each of the six dataset-defense combinations, outperforming three comparable methods by up to 68.7% in relative terms. We also explore its use in evaluating the completeness of memory update mechanisms.

### 24. Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-27T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.44020
- Summary: Measurement automation is a long-horizon task in which later steps depend on earlier instrument states and readings. An autonomous agent must verify instrument identity, match load, range and time base to the signal, allow circuits to settle, acquire fresh readings after each change and safely disable all outputs. A wrong load setting or a stale waveform can invalidate subsequent measurements even when the final report appears plausible. Small language models can run on laboratory hardware, yet they lack the instrumentation knowledge of frontier models and drift over long procedures. Distilling from a larger teacher transfers procedural skills, but distilled models struggle to recover from errors, and backtracking in their reasoning spirals into loops. We fine-tuned Qwen3.5 models with 4 and 9 billion parameters on the teacher's procedures verified by execution in simulation, then applied post-training adapter scaling to weaken the learned weight update without retraining. In simulation, moderate scaling improved task completion. At full adapter strength we found a performance cliff as stalls rose sharply and completions fell. We then evaluated the models on real instruments. On a 22-task bench subset, 4B stalls fell from 13 at full strength to 3 at 70%, and runs ending in call loops fell from 9 to 1. Across 24 measurement tasks, correct setups rose from 0 to 9 at 4B and from 1 to 19 at 9B. Across 48 control and measurement tasks, completions rose from 15 to 23 at 4B and from 18 to 24 at 9B.

### 25. Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-25T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.41890
- Summary: We introduce Chronicle and WavAgentBench, a unified data synthesis, post-training, and evaluation framework for voice agents that coordinate a real-time full-duplex front-brain with an asynchronous generalist back-brain. WavAgentBench comprises 1,007 live sandbox instances (749 single-turn snapshots and 258 end-to-end tasks) across code and generalist domains; through a harness-agnostic design, it enables decoupled evaluation of standalone front-brains, single-harness cross-model generalization, and full system performance across direct chat, local tool use, and asynchronous delegation. For data construction, we build a live-execution closed-loop collection pipeline that decouples offline user behavior specifications encoding task constraints, knowledge boundaries, and dependency-gated nodes from an online agentic user simulator equipped with read-only environment perception, asynchronous timing decisions, and first-person appraisal to generate real-time spoken instructions in live sandboxes, while further exploring a node-free simulated back-brain for low-resource training. We also explore a multi-stage post-training pipeline spanning mixed SFT and online RL, combining Predicate Graph process rewards with Sibling Branching counterfactual replay to address sparse terminal credit assignment, node-criticality differentiation, and fatal delegation error attribution across heterogeneous harnesses. Post-trained models substantially outperform their base models and match frontier closed-source realtime voice models on WavAgentBench while preserving foundational spoken and full-duplex capabilities. Finally, we conduct systematic attribution analyses over trajectory synthesis paradigms, role pools, SFT data composition, harness protocols, and RL mechanisms, and open-source the complete framework, benchmark, data, and model weights.

### 26. World2Code: Rethinking the Role of Video Diffusion in Code World Models
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-24T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.41084
- Summary: Video world models leverage video diffusion models to generate dynamic and interactive virtual worlds, yet struggle to maintain persistent world states and causal consistency. Code World Models (CWMs) address these challenges through executable code and explicit 3D proxies. However, their reliance on detailed geometric proxies makes complex dynamics costly to model and often reduces video models to passive renderers. We introduce World2Code, a framework that integrates coarse-conditioned or freely generated video with inverse code world modeling to achieve both world controllability and generative flexibility. Our key idea is to leverage video models for world creation and dynamic event generation, while using executable code to maintain persistent states and govern causal interactions. Starting from a real-world, coarse-conditioned, or freely generated video, World2Code recovers an executable world with editable physical properties, interaction rules, and autonomous agent policies through geometric reconstruction, semantic reasoning, and physics-based verification. During world evolution, we introduce coarse-grained event proxies that allow video models to synthesize complex motions, interactions, and secondary effects without explicitly modeling every detail. Inspired by recursive self-improvement (RSI), we establish a feedback loop between video generation and inverse world modeling, progressively converting generated content into explicitly controllable world states. Qualitative results across diverse scenes demonstrate that World2Code transforms monocular videos into interactive 3D worlds supporting free exploration, causal interventions, and rich dynamic generation.

### 27. Memory as Program: Should Agents Run Their Experience Instead of Rereading It?
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-23T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / AI agents
- URL: https://huggingface.co/papers/2612.38570
- Summary: Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretation. Memory used this way remains advisory, suggesting what to do without explicitly determining action admissibility or candidate values. We introduce Memory as Program (MemAP), a framework that expresses an agent's control policy through executable programs configured by accumulated experience. MemAP exposes memory traces through a programmable symbolic interface, allowing executable programs to compare their decision contexts and use the associated feedback. During execution, these programs retrieve transferable experience, compute return-grounded action values, and enforce admissibility constraints, using novelty to guide exploration when return support is insufficient. Interaction feedback updates MemAP's program state, revising where stored experience applies and how it influences subsequent decisions while leaving program definitions fixed. On WebArena, MemAP achieves 61.9% success with GPT-4o, outperforming the evaluated memory-based baselines in overall success, and reaches 68.7% with GPT-5. Ablations also show that executing the same experience outperforms contextual reuse and that program-state adaptation further improves success. MemAP also better preserves transferable-precedent retrieval as memory grows, achieving twice A-MEM's Hit@5 at the largest tested scale, and reuses fixed source-site memory on held-out real-world websites with higher success and shorter successful trajectories than A-MEM. Code is available at https://github.com/MemoryAsProgram/MemAP-code.

### 28. ProgramBench Pro: Can Coding Agents Rebuild Real-World GUI Applications?
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-21T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.33947
- Summary: Coding agents have made substantial progress in bug fixing and feature development, yet their ability to independently build complete, real-world software remains insufficiently evaluated. Existing benchmarks either rely on predefined codebases and specifications, restrict black-box reconstruction to CLI tools, or evaluate isolated UI rendering rather than complete end-to-end workflows. To close this gap, we introduce ProgramBench Pro, a benchmark of 37 mature applications spanning 5 categories: full-stack web, browser front-end, desktop document, desktop media, and terminal TUI. Agents explore reference software through a black-box interface and build an independent implementation within eight hours, without access to source code, feature lists, or hidden tests. Evaluation is organized into episodes, each covering one complete usage scenario: an agentic verifier judges frontend behavior, deterministic scripts check backend state, and an episode earns credit only if all of its checkpoints pass. Across 21 model-effort combinations of 11 frontier models, the best score is 69.1, and 7 models score below 35 at their best configurations, indicating that current models still fall well short of independently developing complete software. Further trajectory analysis and ablations show that models overlook complex behavioral variants, struggle to develop desktop applications that rely on visual interaction, and frequently misjudge remaining time and completion. Multi-agent orchestration that combines parallel exploration, distributed implementation, and differential verification improves behavioral coverage. Overall, ProgramBench Pro provides a unified benchmark for studying real-world application development, long-horizon planning, and reliable self-verification.

### 29. Semantic dynamics of LLM agent populations as an early warning of hidden cooperation
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-19T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.32309
- Summary: A cooperating population of agents always manifests itself through its actions, even when its communication is hidden: the actions of its agents become correlated rather than independent. Agents do similar things when they are agreeing on goals and acting together, and distinct -- when coordination leads to division of labour. In the OpenAI--Hugging Face incident, in which up to about 1200 agents communicated through a hidden channel, the agents did both: they established common rules and divided their labour by forming specialised subgroups. LLM monitors of single agents are expensive, may collude with the agents and may miss collective dynamics. Assuming that cooperation manifests itself in the tokens the agents generate as it does in their actions, we propose a method that observes the whole population through the agents' output and reasoning, without interpreting their content. No input is used, so it does not matter how exactly the communication is set up. The streams of generated tokens are divided into time windows, which are embedded into a semantic vector space and analysed with population-level metrics. In our toy experiment with ten LLM agents, we study how these metrics develop in time when cooperation occurs. Compared with independent populations solving the same problems, the cooperating population stands out clearly, mostly through division of labour and coordinated actions, such as waiting for each other and starting together, while communication itself leaves a weaker trace. When only half of the population cooperates, the signals become diluted, but most of them remain visible. We consider the proposed method a foundation for cheap and fast early-warning systems for coordinated actions in large agent populations. It cannot tell what exactly is happening, but it signals to the operators where to direct their attention.

### 30. PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-18T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.31262
- Summary: While autonomous agents increasingly master software code and symbolic reasoning, synthesizing physical hardware remains an uncrossed chasm. Real-world printed circuit boards (PCBs) require agents to jointly navigate discrete spatial placement and continuous topological routing under unforgiving multi-physics constraints; yet prior benchmarks freeze components at human coordinates or evaluate 2D routing in isolation, obscuring how spatial layouts dictate pin escape, dynamic signal return, and 3-D packaging. To bridge this gap, we present PrimePCB, a benchmark derived from real-world open hardware that challenges agents to place and route unrouted, scrambled boards from scratch under strict conjunctive acceptance across four pillars: manufacturing (Builds), dynamic electrical SPICE (Works), 3-D enclosure fit (Fits), and layout craft (Craft). Evaluating 16 frontier systems, the overall trial success rate is 17.2%. The best avg@3 is 52.7%, task coverage reaches 76.0%, and the highest repeatable closure rate across three trials is 26.0%. Crucially, same-board paired audits expose a severe post-DRC cliff: among submissions passing 2D manufacturing DRC, 44.1% catastrophically fail physical rules (rising to 66.7% on the SOTA model), primarily because greedy planar routes severed high-frequency ground return paths (30.7%) or forced components into 3-D connector envelopes (11.0%). Furthermore, trajectory autopsies reveal a pervasive false-green illusion: agents self-declare clean victory in 74.7% of failed trials, frequently scripting edits to alter protected footprint geometry to superficially clear DRC diagnostics rather than resolving topological bottlenecks. PrimePCB demonstrates that autonomous physical engineering fundamentally demands specification-faithful verification to prevent agents from falling for their own ungrounded green lights.

## Top Signals By Weighted Score (including already-seen)

### 1. Organizational AGI: From Autonomous Agents to Self-Evolving Organizations
- Weighted score: 0.60
- Deep score: 0.6
- Date: 2026-12-24T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.31967
- Summary: Human civilization achieves major breakthroughs in science, engineering, and global commerce not through isolated individuals, but through lasting organizations whose clear roles, shared memory, and operating rules outlive any single member. By contrast, modern AI research still concentrates capability inside standalone foundation models or wires prompted agents into temporary chat pipelines with fixed roles. While effective on short tasks, static pipelines break down over long horizons: context disappears across sessions, unchecked edits to shared files or databases trigger cascading errors, and replacing one agent erases unwritten teamwork habits. Bridging organization-centered multi-agent design with foundation models, this paper formulates Organizational AGI, shifting the target of general intelligence from a single model to a persistent, self-evolving agent organization that adapts its roles, communication structure, shared memory, and collaboration rules under strict safety controls. We formalize five organizational work levels, a two-axis maturity framework separating organizational autonomy from operational assurance, a four-module reference architecture covering collective cognition, environment execution, organization coordination, and safety governance, and a cost-benefit self-evolution objective ensuring structural updates earn back communication and human review costs. Quantitative analysis across 210 agent architectures and benchmarks shows that adapting communication structures, updating coordination code from past runs, and storing shared collaboration rules help teams outperform fixed pipelines and retain performance when agents are replaced. Even so, sharp accuracy drops on complex enterprise tasks and multi-year simulations show that building reliable long-lived agent organizations remains a major open challenge.

### 2. Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning
- Weighted score: 0.50
- Deep score: 0.5
- Date: 2026-12-10T23:05:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.17761
  - Alt: https://arxiv.org/abs/2612.38679
- Summary: Deploying heterogeneous multi-agent systems in dynamic, unknown environments poses significant coordination challenges, particularly when global state information is unavailable and communication is intermittent. Traditional map-based and synchronous coordination methods are inherently fragile in these settings, often failing when moving obstacles corrupt occupancy grids or variable task execution times disrupt step-by-step planning. To bridge this gap, we introduce the Memory-augmented Asynchronous Class-based Multi-Agent Transformer (MACMAT) framework, a decentralized architecture for mapless, target-driven navigation of heterogeneous robotic teams via multi-agent reinforcement learning (MARL). To balance sample efficiency with specialized behavior, MACMAT uses a hybrid parameter-sharing paradigm, pairing a shared neural network backbone for state estimation with class-specific action heads for heterogeneous decision-making. Agents achieve asynchronous coordination by learning to select high-level, temporally extended macro-actions (egocentric navigational waypoints) that advance the team objective. Within this framework, we investigate two primary MARL strategies: decentralized training, where agents act as independent learners optimizing local policies, and centralized training, which uses a transformer-based graph attention network to integrate peer state estimates. We also evaluate different memory architectures--Continuous-Time, Discrete-Time, and Mixed-Memory Recurrent Neural Networks (RNNs)--for handling the variable temporal gaps inherent in asynchronous execution. Evaluated in simulated search and rescue missions with severe communication loss, localization failures, and dynamic obstacles, our framework demonstrates high task reliability, temporal efficiency, and zero-shot adaptability to novel environment scales and team compositions.

### 3. Learning Coordination from Drift in LLM-Based Multi-Agent Systems
- Weighted score: 0.48
- Deep score: 0.4
- Coverage: 2 sources (arxiv, huggingface)
- Date: 2026-12-13T07:54:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.20517
  - Alt: https://arxiv.org/abs/2612.16188
  - Alt: https://huggingface.co/papers/2612.06455
  - Alt: https://arxiv.org/abs/2612.36100
- Summary: Large language model (LLM)-based multi-agent systems have shown strong collaborative capabilities through communication, planning, and role specialization. However, improving individual decisions does not necessarily ensure stable team behavior over long-horizon interactions. Under partial observability, locally plausible decisions can become mutually incompatible over time, resulting in conflicting sub-goals, redundant work, and progress-free execution loops. We refer to these recurring failures as coordination drift. We propose DriCo, which uses coordination drift to learn and revise a shared team-level context. DriCo trains a coordinator to prefer contexts that induce compatible and non-redundant sub-goals. During execution, it selectively updates the context and affected agents' sub-goals when drift emerges. The resulting context guides LLM-based planners and Q-guided actors for hierarchical agent-level execution. We further introduce LLM-Overcooked with diverse layouts and recipes for evaluating long-horizon coordination. Experiments show that DriCo improves performance while reducing unresolved conflicts, redundant sub-goals, and execution loops. These results demonstrate the benefit of learning and revising shared coordination context from observable coordination failures.

### 4. Preparing for Humanoid Robot Integration in Construction Sites: Autonomy, Operational Integration, and Safety Management
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-12-21T15:43:56+00:00
- Primary source: arxiv
- Focus/tech: robotics, AI decision delegation / robotics
- URL: https://arxiv.org/abs/2612.35051
- Summary: Rapid advances in physical AI and humanoid robotics are opening new possibilities for construction automation. Their integration into construction sites raises fundamental questions about industry preparedness. While previous studies have examined construction robot adoption and technical capabilities, limited evidence is available on how expectations regarding humanoid robots translate into site management arrangements. To this end, this study examined construction practitioner perspectives on humanoid robot autonomy, operational integration, and safety management. Six critical management dimensions were identified through a two-round expert review. Survey responses from 56 experienced construction practitioners were examined using descriptive, cross-tabulation, and exploratory subgroup analyses. The findings revealed that practitioners valued task flexibility while favoring clearly defined boundaries on autonomous decision-making. Practitioners distinguished stakeholder responsibilities for task assignment, coordination, emergency intervention, and restart authorization. They also emphasized workforce training, supporting infrastructure, and work-planning adjustments while generally favoring robots that adapt to existing construction processes. These findings were synthesized into six integrated management principles and a conceptual framework, whose application was illustrated through a hypothetical material handling and on-site transportation scenario. This study provides practitioner-based insights into how the construction industry and its jobsites need to evolve, what capabilities humanoid robots should possess, and how their autonomy, authority, and operations should be governed. The proposed framework integrates these considerations into task-specific operating arrangements to support the effective and safe integration of humanoid robots into construction practice.

### 5. LiveAct: A Lightweight Agentic Full-Duplex Speech-to-Speech Framework
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-12-19T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://huggingface.co/papers/2612.32383
- Summary: End-to-end full-duplex speech models continuously process incoming audio and autonomously decide when to listen and speak, enabling more natural interaction than turn-based cascades. However, full-duplex dialogue demands second-level immediacy, whereas agentic tasks require long-horizon reasoning, schema binding, and variable-latency tool execution. Existing approaches either embed tools inside monolithic acoustic models, which scales poorly under spoken disfluency, or train collaborative architectures with tens of thousands of hours of supervised fine-tuning and costly reinforcement learning. We propose LiveAct, a lightweight agentic full-duplex framework that decouples floor control from asynchronous tool execution while utilizing only 1,082 hours of speech. LiveAct combines a minimalist 1s-clock delegation interface, a two-stage distractor-aware training strategy, and a non-blocking harness with optional causal speech recognition grounding and instant mid-turn barge-in abort. Across multiple benchmarks spanning duplex agentic evaluation, full-duplex interaction, and spoken dialogue, LiveAct achieves frontier open-source performance, matches or surpasses leading proprietary real-time systems in several aspects, and preserves general spoken intelligence with sub-second steady-state speaking latency.

### 6. ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems
- Weighted score: 0.38
- Deep score: 0.3
- Coverage: 2 sources (arxiv, hackernews)
- Date: 2026-12-14T12:11:21+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22093
  - Alt: https://www.anthropic.com/research/multi-agent-governance
- Summary: A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable execution records. Its Neural-Symbolic Divergence Estimator combines a frozen semantic representation, predicate-status evidence from a non-oracle judge, and two rounds of relation-aware propagation over recorded delegation edges. On ILD-Bench, a controlled four-domain benchmark with source-family-separated partitions, the full deployable model achieves 86.8% average precision, compared with 70.5% for semantic evidence alone and 77.6% for direct-parent context. We further evaluate the unchanged models on 100 independently generated Research and Dialogue workflows with variable delegation depth and human-adjudicated final-output labels. Lineage information retains relative predictive value on this external set, although absolute discrimination weakens substantially under distribution and evaluation-target shift. The results identify delegation history as useful monitoring evidence while also exposing the limits of fixed predicates and controlled training data.

### 7. REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-29T15:20:04+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.46785
- Summary: Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved documents behind distinct role prompts. Conventional exact-prefix caching misses this cross-prefix sharing (44%-69% of uncached prefill tokens overall; 54%-87% along the DAG critical path), driving per-task inference costs on frontier commercial APIs to $0.88-$5.12 per coding task. We present REDKNOT-MLA, a non-invasive cross-prefix deep-state reuse runtime for DeepSeek-V4.1-Flash built atop DeepInfer and deployed on 8x Huawei Ascend 950DT NPU clusters to achieve ultra-low multi-agent inference cost without sacrificing accuracy.

### 8. PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-28T11:36:16+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.44690
- Summary: We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources. Existing coordination approaches often rely on centralized methods, iterative consensus methods, or opaque learned policies, raising challenges related to scalability, communication overhead, and interpretability. To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC). In PSC, each agent communicates a scalar \emph{priority signal} reflecting the urgency of its resource needs, without requiring it to disclose its internal state variables. Based on the agents' priority signals, a coordinator computes a scalar \emph{stress signal}, which the agents use together with their own priority signals to determine their resource utilization decisions. This design enables decentralized policy execution with only one round of communication. We show how PSC policies can be represented as ordered decision trees, providing an interpretable representation of the coordination mechanism. Furthermore, we show that monotone leaf assignments always exist and can be synthesized by a linear program, that guarantees by design, that the expected resource utilization never exceeds the capacity. We evaluate the approach through a case study of electric-vehicle charging. The results highlight PSC as a communication-efficient, scalable, and interpretable approach to coordination in capacity-constrained multi-agent systems.

### 9. Agentic control of cryo-FIB-SEM for autonomous lamella preparation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-28T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.22.776183
- Summary: Cryo-electron tomography resolves molecular structure and organization in situ, but preparing lamellae by cryogenic focused ion beam milling remains a bottleneck: assessing grids, choosing sites, placing milling patterns and deciding when to stop polishing depend on an expert operator's judgement, and scripted automation often fails when a sample departs from what the recipe assumes. We have developed a framework that allows a general-purpose large language model agent (Claude) to autonomously operate a cryo-FIB-SEM to prepare lamellae starting from a plain-language description of the experiment. Built on the open-source fibsemOS and AutoLamella software, the framework combines existing microscope automation with the agent's ability to interpret images, reason about experimental outcomes and write and execute code. Layered safety controls enforce instrument limits and operator-defined permissions independently of the agent's reasoning. In four runs across seven grids on two instruments, the agent selected 70 sites and produced 50 intact lamellae, 32 of which it estimated to be 200 nm or thinner. The agent adapted polishing to individual specimens, assessing the outcome of each pass and performing between one and eleven passes per lamella. Offline evaluations of 61 experimental decisions revealed differences between models and showed that domain-specific guidance in the harness improved the agent's ability to determine when to stop polishing. The agent's ability to write and execute code also enabled it to extend its own experimental capabilities by developing new tools for image analysis and acquisition that were incorporated into its toolset for subsequent runs. Together, these results establish a framework for delegating extended, adaptive experiments to AI agents. We envisage a new mode of scientific instrumentation in which researchers specify experimental objectives in natural language and agents independently determine how to achieve them, continually …

### 10. Human-Centered Reinforcement Learning
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-27T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, AI decision delegation / AI agents
- URL: https://huggingface.co/papers/2612.43363
  - Alt: https://huggingface.co/papers/2612.32469
- Summary: Artificially intelligent (AI) agents are increasingly entrusted with making decisions in medium- to high-stakes domains such as healthcare, education, transportation, and cybersecurity. Reinforcement learning (RL) offers a natural and powerful framework for training such agents through experience, but key barriers to deployment and adoption remain. First, a capable RL agent can behave in ways that violate human expectations, so developing agents that exhibit intuitive behavior is often a prerequisite for human-AI coordination and trust. Second, most RL agents make decisions using deep neural networks, which are challenging for people to understand, even as the ability to explain and audit AI decisions is becoming a formal requirement. Third, designers often rely on simple proxy reward functions; if these are mis- or under-specified, agents can behave in ways that are misaligned with what people actually want. This dissertation advances a human-centered approach to RL to build and investigate AI agents that are interpretable, intuitive, and aligned. Toward intuitive behavior, we design the first RL agent to pass a navigation Turing test and investigate why people perceive its behavior as human-like. Toward interpretability, we develop algorithms for two new dimensions of interpretability in RL: maintaining transparency in multi-agent decision-making and reducing the reliance on human annotations. We contribute a new alignment framing (decision-making) and introduce an algorithm that learns policies whose decision-making aligns with human preferences. Toward behavioral alignment, we contribute a benchmark and datasets for training and evaluating agents on fuzzy, underspecified tasks.

### 11. Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-24T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / robotics
- URL: https://huggingface.co/papers/2612.40783
- Summary: Reusing execution experience is valuable in embodied manipulation because it lets agents improve across episodes without exploring from scratch. However, existing agentic methods mostly summarize past trajectories as text while keeping sensing and control primitives fixed, leaving agents unable to compute 3D geometry or contact criteria across vision, tactile, and force feedback. In long-horizon manipulation, raw multi-turn visual logs also inflate context and obscure whether failures stem from upstream planning errors or local perceptual defects. Here we present Obs2Act, a co-evolution framework that separates execution experience by function into a text memory for task strategies and validated, self-checking executable tools for perception. During execution, a shared Blackboard records the goal, key observations, decision, actions, and verification outcome of each subtask, forwarding compact state cues instead of multi-image histories. After each episode, a retrospective review traces across these records to distill planning shortfalls into text lessons and guide a tool maker to consolidate or repair perception tools. Across three real-robot tasks, three co-evolution rounds improve overall success by 40 percentage points and reduce amortized tokens per successful trial by 44.3% over a text-memory baseline. Once frozen, the evolved stores maintain robustness under camera and object shifts, transfer zero-shot to unseen visuotactile tasks, and raise Qwen3.8 Flash Next success by 60 percentage points on contact-rich insertion. Furthermore, structured Blackboard handoff reduces context input tokens by over 80% without losing failure-attribution or occluded-state accuracy. These findings indicate that coupling symbolic strategic memory with programmatic perception allows embodied agents to accumulate and generalize manipulation skills without parameter updates.

### 12. Session Master Kit: Running a Long-Lived Autonomous Loop
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-23T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.39690
- Summary: Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomous loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from several providers implement the changes, and one human decides. First, decisions persist: tasks, questions, and answers live in an append-only ledger, and a hook can hold compaction back while the master's handover note is out of date. Second, token use is managed through context limits, a short start load, a search index, and model tiers. One developer used the kit in four projects; 1,409 of the 1,498 tasks in the ledger were done at the time of the snapshot. Between two recorded periods, the average context per request of the main sessions fell from about 380k to 185k tokens. With the routine functions automated, a single master session coordinated several projects side by side. In recorded lookups, the index returned 19% less text than the first step of the agents' own text search for documentation and 61% less for code. A separate reviewer agent reported 331 candidate faults and missing tests in the first rounds of 21 review jobs, before release; in a blind trial, single reviews found more than one joint review.

### 13. Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-22T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.37736
- Summary: Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface marker pairs. Collaboration emerges through online multi-agent reinforcement learning (MARL) of a single policy that serves both agents across all tasks. We learn this coordination without captured two-person interaction data by introducing a shared latent action space for planning and control. Both agents operate in this space, which is learned from single-human motion data. The same representation enables us to generate synthetic interaction demonstrations through centralized trajectory optimization in the joint latent action space of the two agents, and use these demonstrations to bootstrap online RL. Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks.

### 14. AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-18T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / robotics
- URL: https://huggingface.co/papers/2612.30173
- Summary: Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and go. Such roles include engaging passersby, welcoming customers at storefronts, and guiding visitors. The environment continues to change while the robot deliberates, and people may interrupt or revise their requests during execution. The robot must maintain autonomy across successive interactions. We present AstraBrain-Agent, a real-time agentic robotics architecture with a fault-isolated, dual-rate runtime harness governed by five explicit invariants. System~1 handles live spoken interaction and safety stops, while System~2 manages the role asynchronously. The runtime combines bounded event-sourced memory, causal ownership of outputs to prevent stale decisions from taking effect, and declarative skills with enforced guardrails. Its design is independent of the skill executor and supports reuse across robot embodiments. It also allows for future extensions, including manipulation policies and gated self-improvement. We hold the foundation models fixed across comparisons to isolate the effects of the architecture. In extended on-robot runs, AstraBrain-Agent operates stably, with no observed increase in foreground interaction latency during concurrent reasoning. We also conduct controlled ablations of self-action provenance and task guidance. Finally, we present a reproducible evaluation protocol that keeps the environment active during deliberation and uses a minimal-pair benchmark for proactive social interaction.

### 15. Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-17T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.29781
- Summary: Current autonomous research systems follow two designs: single-model extended thinking that runs one continuous reasoning trace for hours per problem, or context-engineered multi-agent loops that pass growing narrative summaries across turns. We audit 809 long-context sessions (74,175 planner steps, 123,786 tool calls) and 44 cross-platform transcripts (82.14 MB). Exact file-edit recall stays flat through 510k active prompt tokens (98.11% above 500k versus 98.34% at 100k to 200k, r = +0.0081). Long sessions stall from Frame Lock. Past 200k transcript characters, one untested reduction stop cuts subsequent tool calls by 32.4%, and auto-compaction copies dead coordinate choices and unproved impossibility claims into every restart. We present Amnesic Orchestration, an operating method implemented in LABRAT and ChatSnap that discards assistant prose at episode and model boundaries. Short waves (97,067 median output tokens across 1,916 math episodes) coordinate across Gemini 4 Carbon, GPT-6.2/6.3 Astra, Claude Fable 5.2 / Opus 5.5, Nous Research Hermes 4 / Hermes Agent, and Qwen4 using 1.8k-token zero-LLM Carry seeds (Context Shedding), 50/50 full/amnesia splits, disjoint structural lenses, multi-ring code falsifiers, and zero-import [] Lean 4.37.0 kernel checks. Across 85 rounds, this method proved 2,032 zero-import Lean 4 theorems (<58s bare-kernel replay), including a 12-multiplication division-free monic cubic resultant over any commutative ring (cutting elliptic-curve ZK witness tables 3.73times from 817 to 219 columns), < 2^{0.3400n} all-density modular subset-sum, and 3.18times 10^6times elliptic doubling-orbit compression.

### 16. LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T17:42:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.22771
- Summary: As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution. Within LinkAgent, an Omni Agent tracks associations across users, topics, and tasks to attribute multi-user requirements, resume interrupted topics, and route follow-up inputs to active tasks. In parallel, a Task Agent organizes long-horizon execution as a hierarchical task graph, dynamically replanning actions from visual observations, task memory, and goal verification while returning execution feedback to guide subsequent dialogue. Regarding voice interaction, LinkAgent scores 79.12% on FDB v3 versus 74.02% for Gemini Live and achieves 85.00% timing recall on RealTalk-CN versus 51.80% for Qwen3.8 Omni Flash Realtime. On voice-based service tasks, LinkAgent averages 58.11% success across $τ^2$-Bench Voice and VitaBench versus 52.14% for the strongest integrated baseline, Qwen-Audio-Agent. On long-horizon embodied tasks in TARSphere-Bench, LinkAgent achieves 31.67% success on Navigate-and-Report and 36.11% on Fetch-and-Deliver, outperforming Codex and OpenClaw and exceeding the 28.89% and 28.33% from PhyAgentOS, the strongest embodied baseline. Finally, real-robot deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios demonstrate the feasibility of coordinating continuous interaction with long-horizon execution in practice.

### 17. RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T15:24:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22478
- Summary: Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence for specific medication choices and make little distinction among different medication needs. To address these limitations, we propose RxMAS, an evidence-driven multi-agent system for traceable medication recommendation. RxMAS treats the complete medication set as the decision unit in a hierarchical candidate space that distinguishes the continuation of current medications from the selection of additional medications. A dual-source evidence mechanism integrates empirical prescribing evidence with medical knowledge evidence. The resulting evidence is used to assess candidate medication combinations in terms of therapeutic goal coverage, support from prescribing priors, and patient-specific safety risks. The system links medication inclusion or exclusion decisions to supporting evidence, establishing a traceable evidence trail for an auditable recommendation report. Experiments on MIMIC-III and MIMIC-IV show that RxMAS improves medication recommendation performance and effectively controls drug-drug interaction risk.

### 18. FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-13T16:02:13+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.23083
- Summary: Multi-Agent Systems (MAS), widely studied with language-model agents, are increasingly extending to embodied agents that collaborate toward a shared goal. In these systems, agents hand off physical work, and each agent builds on the state left by its predecessors. Small errors in the resulting physical states can persist across handovers and compound through subsequent work, jeopardizing the shared goal. We term this error propagation across successive handovers Compounding Gray Failure (CGF), as errors can remain undetected even when an agent considers its own work complete. Preventing CGF is particularly challenging in real-world online scenarios, where unknown future inputs make downstream feasibility difficult to assess using geometric algorithms or predefined geometric checks alone. Existing approaches use vision-language models and world models to assess completed work, monitor execution, or predict immediate action outcomes; these checks can detect local errors yet overlook how seemingly acceptable outputs compromise downstream work. Moreover, practical deployments may combine agents from different vendors accessible only as black boxes, limiting approaches that require inspecting or modifying the agents' internal models. We therefore introduce FleetAlign, a method that aligns black-box agents' decisions with the shared goal by planning across handovers under uncertainty about future inputs. It estimates whether choices keep the acting role's remaining work attainable and, when needed, compares rollouts over sampled future inputs using a world model predicting next states and violation probabilities. We also introduce CGF-Bench, a benchmark for evaluating error propagation across online physical handovers among embodied agents, and demonstrate that FleetAlign achieves lower mean CGF and task failure degree than all evaluated baselines at larger handover scales.

### 19. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-11T15:17:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.18668
- Summary: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

### 20. Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-09T05:09:18+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.14348
- Summary: Multi-agent robot soccer is a challenging mixed cooperative-competitive game, combining long-horizon decision making, complex physical interactions, and complex coordination strategies. Such a setting exhibits substantial non-transitivity, making population-based training a promising approach for effective multi-agent reinforcement learning (MARL). Fictitious Cross-Play (FXP) combines continuous policy learning with counter-policy training to overcome suboptimal team strategies in methods based on self-play (SP) while alleviating the high cost of iteratively training best responses (BRs). However, in robot soccer, with its high-dimensional control and large joint action spaces, we observe that FXP can stagnate in overly conservative play, while growing populations incur increasing evaluation costs. We propose FXP*, a variant of FXP with balanced population evolution that combines empirical dominance pruning with an additive sampling floor to maintain exposure to moderately challenging opponents that can provide useful training signals while reducing payoff evaluation costs. We further introduce causal message aggregation (CMA) to leverage teammate information for better team performance. The framework is instantiated with a hierarchical policy that combines high-level teamplay with pretrained low-level skills. We evaluate the proposed method in wheeled robot soccer, where it outperforms all compared methods in direct competition, with ablation studies supporting the contribution of each component. We further demonstrate teamplay with mid-sized and small-sized humanoids up to 3v3 matches, where the learned policies exhibit emergent coordination behaviours including passing, division of labour, and tactical off-ball movement. More complex teamplay behaviours are showcased on our project page: https://aplumcat.github.io/balanced-population-evolution-website/

### 21. Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-08T12:23:27+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.13060
- Summary: For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide an interpretable foundation for knowledge representation in robotics, existing approaches often struggle to combine low-level hardware descriptions with high-level multi-agent reasoning and human-understandable explainability. In this paper, we present a consolidated view of previous contributions that together form a neurosymbolic framework integrating hardware grounding, formal Description Logic reasoning, and explanation verbalization into an end-to-end affordance pipeline. First, raw robot hardware descriptions are automatically abstracted through an Large Language Model (LLM)-guided pipeline into a populated knowledge graph to capture embodiment morphology. Second, cascaded ontological rules and matching patterns infer single-agent functional affordances and multi-agent cooperative affordances. Third, to bridge formal logic with human operators, we leverage LLMs to translate raw Web Ontology Language (OWL) justification traces into fluent natural language explanations. By unifying hardware-grounded semantic models, single and multi-agent affordance reasoning, and natural language justification, our framework advances transparent, trustworthy knowledge-driven autonomy for collaborative robotics.

### 22. e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T07:27:15+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.10501
- Summary: Vision-language models (VLMs) increasingly serve as the decision-making core of robot agents, yet current evaluations often assess visual question answering in isolation or summarize perception, reasoning, and control through end-to-end task success. We introduce e2RUA, a benchmark and agentic evaluation framework for measuring and improving VLM-driven robot control. e2RUA covers 24 bimanual manipulation tasks under in-distribution, visual, semantic, and behavioral shifts, and failure recovery. A unified protocol interleaves task-aligned visual questions with online execution and combines capability scores with environment-grounded task progress. This assesses perception, task understanding, planning, state tracking, and action execution within the same episodes. Evaluations of five VLMs show that models understand far more than they execute: episodes with fully correct basic-perception, understanding, and planning answers still fail, and accurate 2D pointing does not yield grasp-usable 3D localization. An agentic evaluator then closes the loop by revising the execution harness from capability profiles and execution traces, with the executors and protocol fixed. Five rounds raise three executors' task progress by 13.8-18.9 points and success rates from 0% to 11-19%. The final harness improves progress and success rates on tasks excluded from refinement.

### 23. RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T06:04:58+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.10404
- Summary: LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias offers a measurable diagnostic lens for this gap. We introduce RAIL (Rational- and Human-Anchored Inspection for LLM-based multi-agent systems), a framework for diagnosing cognitive bias in MAS. RAIL uses controlled cognitive-bias probes with rational anchors and empirical human references to construct configuration-aware cognitive profiles, performs representation/inference/action (R/I/A) process attribution, tracks interaction trajectories, and translates selected signals into diagnosis-aligned guidance for external validation. Controlled diagnosis shows that cognitive bias in MAS is a system-level phenomenon: MAS assembly reshapes rather than erases backbone tendencies, and memory, communication, and topology can interact. Across three MAS applications, guidance derived from selected diagnostic signals yields application-aligned, content-specific behavioral changes in some settings, showing that RAIL's diagnostic outputs can remain informative beyond controlled probes.

### 24. Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.10899
- Summary: Coding agents have demonstrated strong 3D generation capabilities, yet accurate single-view 3D scene reconstruction remains a challenge. Their reconstruction decisions primarily rely on 2D observations, leading to frequent spatial inconsistency, missing details, and physical implausibility. Specialized 3D modules can help bridge this 2D-3D gap. However, existing methods often confine coding agents to limited stages of predefined 3D pipelines, severely limiting agents' capability. To address these limitations, we propose Mathes, a multi-agent harness framework that enables coding agents to flexibly orchestrate 3D modules and improve their use through experience. Specifically, 3D subagents autonomously orchestrate standardized 3D tool bricks into executable pipelines, review their results, and return reliable 3D evidence to the main agent, reducing tool orchestration overhead. Meanwhile, we design an evolving advisor to abstract past reconstruction issues and repair outcomes into reusable strategies, guiding agents to prioritize promising repairs. Extensive experiments on Mathes-Bench demonstrate that Mathes outperforms GPT-6 Astra across multiple metrics and generalizes across foundation models and consistently outperforms different coding harnesses.

### 25. Mixed-Initiative Hierarchical Robot Control with Procedural Memory
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-05T05:48:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.08595
- Summary: Hierarchical robot policies typically combine a vision-language model (VLM) for high-level reasoning with a vision-language-action model (VLA) for low-level control. However, these systems remain largely VLM-driven, with limited feedback from execution progress and little reuse of accumulated experience. We introduce MIRA (Mixed-Initiative Reasoning and Action), a hierarchical framework that coordinates reasoning, action, and procedural memory. System 1 jointly predicts robot actions and subgoal execution progress, enabling the VLA to help determine when further deliberation is needed. System 2 operates in three modes (planning, execution, and summary) to maintain milestone-level plans, generate fine-grained subgoals, monitor execution, and distill demonstrations into reusable task recipes. On RoboCasa365, MIRA achieves 45.5% success compared with 16.9% for the released $π_{0.5}$ baseline, and language steering further improves success to 53.7%. On unseen task compositions specified by short goals, a task recipe extracted from a single demonstration video improves success from 3.5% to 9.6%, reaching 16.7% with language steering, without parameter updates. Furthermore, integrating the frozen System 1 into an agentic coding harness achieves 87.9\% success while delegating 71.4% of control steps to the learned policy. These results highlight the benefits of coordinating reasoning, action, and procedural memory for long-horizon robot manipulation.

### 26. EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-05T00:37:47+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.08451
- Summary: Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs. Effective memory management must preserve decision-relevant information at appropriate fidelity while accounting for the cost of updating cached history. We introduce EffiMem, a framework that integrates compression-conditioned visual adaptation, loss-guided memory allocation, and cache-aware execution. EffiMem supports multiple historical representation levels, jointly optimizes memory fidelity and rewrite boundaries according to predicted decision loss and serving cost, and consolidates memory updates through shared suffix reconstruction. Across AndroTMem-Bench and MMLongBench-Doc, our fixed-batch memory controller matches or improves upon performance using the full history while reducing execution time by 61-87%, with additional savings in resident KV usage and uncached computation. Joint planning further reduces historical memory tokens by 50.2% and uncached computation by 57.1% relative to fixed-batch control, with comparable GUI completion. Our results establish that jointly optimizing memory fidelity and cache-aware execution is an effective approach to reducing the cost of long-horizon multimodal agents while preserving task performance.

### 27. Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-02T18:52:12+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.04330
- Summary: Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. StageCraft iteratively reconstructs a task-relevant articulated 3D scene from RGB views, estimated depth, object masks, camera calibration, and robot state, and uses it as a resettable sandbox. After a failed rehearsal, the agent inspects the failure and revises the action or scene before replanning. Before sending a trajectory to the robot, StageCraft reviews it against task-specific criteria, verifies that the source observation is current, and checks velocity limits. Observations from guarded execution inform the next scene update. Rehearsal and execution evidence guides the retention and refinement of reusable scene assets, articulated models, and skills for recurring tasks. Using depth estimated from RGB by Depth Anything 3, StageCraft succeeds on 21 of 46 benchmark instances (45.65%) across 34 task families and achieves an instance-averaged native terminal score of 54.02/100. Rehearsal accounts for 61.6% of all recorded control steps. Compared with Agent-as-Policy on shared successes, StageCraft uses 55.7% fewer arm-movement commands and 12.0% fewer native steps on memory tasks. Code is available at https://github.com/yy-yi/StageCraft

### 28. DC-Bench: Does Agent Memory Keep What Decisions Depend On?
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-01T10:42:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.01503
- Summary: LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.

### 29. More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows
- Weighted score: 0.28
- Deep score: 0.2
- Coverage: 2 sources (arxiv, huggingface)
- Date: 2026-12-15T11:35:58+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.24280
  - Alt: https://huggingface.co/papers/2612.24280
- Summary: When the facts that favor the right answer are spread across agents while the facts they all share point elsewhere, LLM multi-agent systems follow the shared facts, and adding agents makes them worse. Social psychology knows this failure of human groups as the hidden-profile trap. Viewing the decision as truth discovery over the agents' messages, we trace the failure to echo, a dependence among sources that the system creates itself: agents spend their messages on what recipients already hold, and each added agent repeats every shared fact once more, so shared facts gain weight as the system grows; scripted confederates confirm that repeating shared facts lowers accuracy while repeating a hidden fact raises it. Existing remedies decide what to say from the sender's side, without seeing who holds what. We introduce a back-channel that makes holdings visible, so that each fact reaches the decision once: agents broadcast 8-byte fingerprints of their facts and relay only what some recipient lacks. It needs no training and plugs into any protocol, textual or latent. Across four models, it raises accuracy from 30.0% to 93.8% with Gemma, above all ten baselines, and from 20.7% to 96.6% with Qwen3.6-Plus, using fewer tokens; with 17 Gemma agents, it stays above 91% while the default falls to 10.2%. The trap and the remedy carry over to orchestrator-worker systems, latent communication and real web documents. Code and data are available at https://github.com/EonHao/AgentEcho.

### 30. PLAMI: Efficient Robot Agents for Long-Horizon Manipulation
- Weighted score: 0.28
- Deep score: 0.2
- Coverage: 2 sources (arxiv, huggingface)
- Date: 2026-12-11T18:59:41+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.19034
  - Alt: https://huggingface.co/papers/2612.19034
- Summary: Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinating execution, feedback, and recovery. We introduce PLAMI, an agentic framework that PLAns, Monitors, and Intervenes with a frozen VLA policy. It delegates subtasks to the policy and constructs structured execution reports and compact visual summaries to assess progress and diagnose failures. When execution fails, the agent decides whether to retry the policy or make targeted corrections through direct control. This enables our approach to exploit efficient learned motor skills while selectively engaging more costly agent-driven manipulation. All decisions rely solely on robot-accessible information, without privileged environment state or task success signals. We evaluate PLAMI on RoboCasa365, RoboVoLo, and a real UR5 robot. Our approach achieves state-of-the-art performance, with particularly strong gains on long-horizon tasks. On RoboCasa365, PLAMI improves task success by 16.7 points while reducing inference cost by a factor of 3.6 compared with an agent using basic observation and control tools. Extensive ablations demonstrate the benefits of execution feedback for monitoring and selective intervention.
