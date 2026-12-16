# Blindspot Signals Report - 2026-12-16

- Source export: `/opt/apps/haier/exports/evolution_signals_20261216_020855.json`
- Total signals in export: 5000
- Agent-relevant raw signals: 569
- Deduped/weighted signal clusters: 531
- Novel vs previous reports: 45
- Filter: `focus_area` or `technology_type` contains `AI agents` or `AI decision delegation`
- Deduping: same-event headlines across multiple sources are clustered once; source coverage boosts weighted score.

## New Signals Since Previous Reports

### 1. Learning Coordination from Drift in LLM-Based Multi-Agent Systems
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-12-13T07:54:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.20517
  - Alt: https://arxiv.org/abs/2611.12856
  - Alt: https://arxiv.org/abs/2612.16188
  - Alt: https://arxiv.org/abs/2611.10096
- Summary: Large language model (LLM)-based multi-agent systems have shown strong collaborative capabilities through communication, planning, and role specialization. However, improving individual decisions does not necessarily ensure stable team behavior over long-horizon interactions. Under partial observability, locally plausible decisions can become mutually incompatible over time, resulting in conflicting sub-goals, redundant work, and progress-free execution loops. We refer to these recurring failures as coordination drift. We propose DriCo, which uses coordination drift to learn and revise a shared team-level context. DriCo trains a coordinator to prefer contexts that induce compatible and non-redundant sub-goals. During execution, it selectively updates the context and affected agents' sub-goals when drift emerges. The resulting context guides LLM-based planners and Q-guided actors for hierarchical agent-level execution. We further introduce LLM-Overcooked with diverse layouts and recipes for evaluating long-horizon coordination. Experiments show that DriCo improves performance while reducing unresolved conflicts, redundant sub-goals, and execution loops. These results demonstrate the benefit of learning and revising shared coordination context from observable coordination failures.

### 2. LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T17:42:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.22771
- Summary: As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution. Within LinkAgent, an Omni Agent tracks associations across users, topics, and tasks to attribute multi-user requirements, resume interrupted topics, and route follow-up inputs to active tasks. In parallel, a Task Agent organizes long-horizon execution as a hierarchical task graph, dynamically replanning actions from visual observations, task memory, and goal verification while returning execution feedback to guide subsequent dialogue. Regarding voice interaction, LinkAgent scores 79.12% on FDB v3 versus 74.02% for Gemini Live and achieves 85.00% timing recall on RealTalk-CN versus 51.80% for Qwen3.8 Omni Flash Realtime. On voice-based service tasks, LinkAgent averages 58.11% success across $τ^2$-Bench Voice and VitaBench versus 52.14% for the strongest integrated baseline, Qwen-Audio-Agent. On long-horizon embodied tasks in TARSphere-Bench, LinkAgent achieves 31.67% success on Navigate-and-Report and 36.11% on Fetch-and-Deliver, outperforming Codex and OpenClaw and exceeding the 28.89% and 28.33% from PhyAgentOS, the strongest embodied baseline. Finally, real-robot deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios demonstrate the feasibility of coordinating continuous interaction with long-horizon execution in practice.

### 3. RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T15:24:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22478
- Summary: Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence for specific medication choices and make little distinction among different medication needs. To address these limitations, we propose RxMAS, an evidence-driven multi-agent system for traceable medication recommendation. RxMAS treats the complete medication set as the decision unit in a hierarchical candidate space that distinguishes the continuation of current medications from the selection of additional medications. A dual-source evidence mechanism integrates empirical prescribing evidence with medical knowledge evidence. The resulting evidence is used to assess candidate medication combinations in terms of therapeutic goal coverage, support from prescribing priors, and patient-specific safety risks. The system links medication inclusion or exclusion decisions to supporting evidence, establishing a traceable evidence trail for an auditable recommendation report. Experiments on MIMIC-III and MIMIC-IV show that RxMAS improves medication recommendation performance and effectively controls drug-drug interaction risk.

### 4. ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T12:11:21+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22093
  - Alt: https://arxiv.org/abs/2611.24839
- Summary: A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable execution records. Its Neural-Symbolic Divergence Estimator combines a frozen semantic representation, predicate-status evidence from a non-oracle judge, and two rounds of relation-aware propagation over recorded delegation edges. On ILD-Bench, a controlled four-domain benchmark with source-family-separated partitions, the full deployable model achieves 86.8% average precision, compared with 70.5% for semantic evidence alone and 77.6% for direct-parent context. We further evaluate the unchanged models on 100 independently generated Research and Dialogue workflows with variable delegation depth and human-adjudicated final-output labels. Lineage information retains relative predictive value on this external set, although absolute discrimination weakens substantially under distribution and evaluation-target shift. The results identify delegation history as useful monitoring evidence while also exposing the limits of fixed predicates and controlled training data.

### 5. AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-14T18:59:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.22959
- Summary: Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atomic actions (atoms), short motions with one checkable effect. We find that executing an atom requires precise control rather than reasoning, and that analytic primitives and the VLA have different strengths across atom types. Based on this finding, we propose AtomHarness, an agentic robot organized around atoms instead of per-step LLM calls. An LLM planner translates the instruction into a task-level plan, each atom is executed by an analytic primitive or the frozen VLA according to their strengths, and an LLM agent is invoked only to recover from failures. Without task memory or fine-tuning, AtomHarness raises the success rate of a frozen $π_{0.5}$ by 48.0 points on LIBERO-PRO and 15.8 points on RoboTwin 2.0, and matches Harness VLA on LIBERO-PRO with one seventh of the LLM calls and about 80 times fewer input tokens.

### 6. RTGR: Request, Teach, Ground, and Reuse for Agentic Robot Skill Learning through Kinesthetic Teaching
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-13T15:53:54+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.20904
- Summary: LLM-based coding agents operate robots by automatically generating, executing, and reusing skill code. It discovers the useful motion skill through trial and error. However, there are challenges in real-world scenarios, where obstacles and the robot's own physical constraints require specific motions that agents struggle to discover. In this case, human's direct physical guides to the robot can be a direct supervision as Kinesthetic teaching, but demonstrating an entire task is labor-intensive and yields scene-specific trajectories, i.e., overfit. To effectively leverage Kinesthetic teaching, we present RTGR (Request, Teach, Ground, and Reuse), an agentic framework that requests teaching for failed task segments and converts measured robot motion into reusable skill code. Candidate motions undergo planning and collision checks before execution; repeated planning refusals trigger a demonstration request for the failed action. RTGR encodes demonstrated relative motion in callable skill functions, separating stored motion measurements from scene-dependent inputs. These functions generate motion targets from current observations while preserving the measured motion relations. The resulting skills are validated through autonomous execution and stored for reuse. In real-world experiments, RTGR substantially improves task success under physical constraints and enables the reuse of learned skills across novel placements and objects. Project page: https://rtgr-robot.github.io/

### 7. SEALSQ Corp Unveils Post-Quantum Security Strategy to Protect Autonomous AI Agents - Quiver Quantitative
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-15T14:00:00+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMitgFBVV95cUxPQWhyUlpqNlVLT1g5TTVDU1FBZTF3UnNJY0t4a2JNVTNjSGhOR3U0ejFlLW9GNG5ZRktKcEFIVmp0elRQSTRSWUtXQ1NXcEJwcHZ3Y2NIRjd2WHJaZlktRDhPTFpCMklHYm91WFFteGhiX2hza2hWTTB2M2ZRRVU4NUlTZlBONTdFUDdieVZ2TXBVMk0xelEzdmZ1WGNXYzlMRDFOcnFvUXdpLTV4a3JwYklUSEZpQQ?oc=5
- Summary: SEALSQ Corp Unveils Post-Quantum Security Strategy to Protect Autonomous AI Agents&nbsp;&nbsp;Quiver Quantitative

### 8. BioSecBench-Structure: Benchmarking the structural reasoning of AI agents for pathogen risk assessment and countermeasure design
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-15T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.04.771521
- Summary: Structures of pathogen macromolecules guide the design of vaccines, antibodies and drugs, making structural analysis central to pathogen risk assessment and countermeasure development. Whether AI agents can reliably draw conclusions from structural evidence remains an open question. We introduce BioSecBench-Structure, a benchmark of 58 evaluations examining how agents reason from crystal and cryo-EM structures, predicted models and experimental measurements of pathogen targets. Each evaluation pairs a structural question and data files from published structures or measurements with a grader based on expert-validated ground truth. Across 35 model-harness configurations (20 models, three runs per evaluation), the highest overall pass rate was 43.7% (Fable 5.2 / Claude Code), followed by Fable 5.2 / PI (41.4%) and Opus 5.5 / Claude Code (31.0%). Mean pass rates for the three largest judgment types ranged from 12.3% to 28.7%, and in 272 of 354 non-refusal failures by Fable 5.2 and Opus 5.5, the agent identified the key evidence, yet failed to act on it.

### 9. Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-14T18:58:03+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.22941
- Summary: Frontier models such as GPT-6 Astra show that vision-language models (VLMs) can control robots natively as robot-use agents (RUAs), directly outputting end-effector pose targets in native token space without external harnesses or continuous action heads. Yet existing open-weight RUAs apply RL directly to base VLMs without embodied pre-training or multi-task SFT, limiting generalization while requiring slow, multi-second chain-of-thought (CoT) reasoning at every step. We present SPAR (Scaling Pre-training for native Agentic Robot-use), a full-pipeline training paradigm and real-time inference system spanning Continual Pre-Training (CPT), Multi-Task Multimodal Co-SFT, Multi-Turn Agentic RL, and Sub-100 ms Edge Deployment. Our closed-loop physical data engine converts ~500K real-robot trajectories across 7 hardware platforms (~16B unique robot tokens) and 7 simulation suites into replay-verified multi-turn action dialogues. Starting from Qwen3.5-9B, we train SPAR via two-stage embodied CPT (~45B joint tokens), 278K-context Co-SFT, and KL-regularized multi-turn RL with Frontier-Discounted Policy Optimization (FDPO). Despite 3x fewer parameters than PEAR-27B, SPAR-9B reaches 99.55% (zero-CoT Fast) and 99.15% (Think) on LIBERO, 89.71% on LIBERO-Plus, 80.25% on OOD LIBERO-Pro (+27.0 pp over pi_0.5), and 12.27% overall on full dual-arm RoboDojo with non-zero success on 24/54 tasks (2.95x PEAR-27B), while improving 16-benchmark VLM accuracy by +5.09 pp over Base. Scaling to Qwen3.8-27B lifts full RoboDojo to 16.20% overall with non-zero success on 26/54 tasks and VLM accuracy to 76.85% (+6.18 pp over Base). Full-lifecycle training internalizes 3D spatial control from System 2 into System 1: zero-CoT outperforms Think mode on LIBERO and LIBERO-Pro, and runs at 92.0 ms/step (>10 Hz, 12.3x speedup) on one consumer RTX 5090D GPU.

### 10. Navigate, Communicate, Sense: Motion Control and Physical Layer Design for Bistatic Robotic ISAC
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-14T15:10:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.22437
- Summary: In future 6G networks with native integrated sensing and communication (ISAC), an autonomous agent must navigate, communicate, and sense from a single waveform a base station (BS) sends, as well as act on an estimate that this very waveform has to produce. Every joule steered toward sensing degrades the data link, and every trajectory deviation improves one channel while worsening another. Resolving this three-way conflict is essential. We formalize this as the joint design of wireless resource allocation, beamforming, state estimation, and motion control and solve it by casting it as a finite-horizon partially observable stochastic optimal control problem over a state-dependent MIMO-OFDM channel in bistatic ISAC mode. We propose an efficient and provably locally convergent algorithm that alternates between a wireless subproblem and a control and estimation subproblem. The first is solved via an iterative per-slot maximization over powers and beamformers, which reaches a coordinatewise optimum in few iterations. The second is solved by an estimation-aware iterative linear-quadratic Gaussian (iLQG) recursion, which optimizes the trajectory and estimates the state with the sensing signal as its measurement model. Numerical results validate the theory and expose a three-way trade-off governed by the allocated resources and by the geometry, giving new insights into wireless-control-estimation co-design.

### 11. Build on Recall: Query-reusable Just-in-Time Construction for On-Device Agent Memory
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-14T06:32:06+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.21580
- Summary: Agent memory is a key component of modern agentic systems. Existing agent memory typically involves three parts: memory construction, retrieval, and answer generation. Among them, memory construction often relies on multiple LLM calls to organize memory histories, introducing substantial time and token overhead. While this design can leverage powerful serving models to maintain high-quality long-term memories, it becomes costly when deployed on-device. On edge devices, token computation directly translates into repeated forward passes on local accelerators such as NPUs, increasing energy consumption and occupying limited system resources. To address these issues, we propose a just-in-time construction framework for agent memory. Instead of eagerly constructing memories when they are written into the memory store, we store raw memory regions with zero LLM cost to preserve the original information. Memory construction is performed on demand only after the query triggers memory regions, and the constructed long-term memory is retained for future reuse. This design exploits the locality and reusability of memory access. In addition, we introduce a prefix-aligned construction-answering pipeline that decouples answering and memory construction, and moves construction out of the end-to-end critical path. By organizing the contexts of the two LLM calls with a shared prefix, the construction task can reuse the KV cache generated during answering, substantially reducing its prefill computation cost and user-visible latency. Experiments across six datasets from three long-term memory benchmarks demonstrate that our approach generalizes across diverse workloads and scales, substantially reducing construction cost and response latency while maintaining strong answer accuracy.

### 12. Uproot: Black-Box Discovery of Re-Derivation Routes for Fact Forgetting in LLM Agent Memory
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-14T04:54:33+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.21492
- Summary: Long-term memory is now standard for LLM agents, but current systems cannot reliably erase requested facts. Deleting records that explicitly state a target fact fails because memory stores redundant, inferentially connected information: removed values can still be deduced from leftover related memories. We frame forgetting a fact as cutting every derivation route that reconstructs it, so the smallest deletion cutting them all is a minimum hitting set over those routes. We introduce Uproot, a black-box forgetting framework that discovers hidden inference pathways without pre-defined dependency schemas: it masks memory subsets, uses an adversarial LLM to test fact recoverability, isolates minimal derivation routes, deletes the smallest set blocking all routes, and re-probes until the tested adversary can no longer recover the target, flagging the requests it cannot resolve. We build a benchmark labelling every fact with all its derivation routes and optimal deletion set, evaluate Uproot on a retrieval-faithful vector-store simulation, replicate it on a live agent archival server, and audit native deletion on two knowledge-graph backends. First, the tradeoff between deletion completeness and minimal collateral damage is an artefact of using retrieval relevance as a proxy for logical entailment: greedy deletion by retrieval rank achieves comparable erasure rates but destroys a protected record on nearly one request in four, while Uproot matches completeness and destroys only one protected record. Second, native deletion on the two graph backends we tested left the data in graph storage, so retrieval audits falsely report success while target facts remain accessible via raw database queries. We conclude that redundant inferential links, not retrieval limits, break standard memory deletion, and that erasure should be validated by reconstructability testing rather than retrieval audits.

### 13. LangState: Evaluating What Multilingual Agent Memory Keeps After a Correction
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-14T03:38:06+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.21429
- Summary: An AI assistant can report a corrected fact while omitting another fact that still applies. It can also give the right answer after a correction takes effect even if it applied the change too early. LangState provides two sets of multilingual test cases to detect these failures. In 48 held-out episodes with English, Hindi, and Spanish source texts, automated judges rated both A-MEM and Mem0 1.0.11 correct on every updated fact. A-MEM included the unchanged fact in all 48 answers and Mem0 included it in 37. The memory records showed that ten of the missing facts were never stored and one was overwritten before retrieval. In a separate test of 48 variants of four English-Hindi timelines, Mem0 1.0.11 passed 41 branches and Mem0 2.2.1 passed 47. In a post hoc analysis, we rescored the older release using only the final temporal probe and the unchanged fact. All 48 branches passed. The release includes the test cases, scored answers, and a script to reproduce both sets of scores.

### 14. Distributed Optimization in Open Multi-Agent Systems with Directed Unbalanced Graphs
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-14T01:18:34+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.21292
  - Alt: https://arxiv.org/abs/2611.29037
- Summary: This paper investigates distributed optimization in open multi-agent systems over directed unbalanced graphs, where agent arrivals and departures change both the network membership and the global objective. We propose a push-pull algorithm, termed PP-OMAS, that combines warm-start initialization with departure compensation to accommodate membership changes while preserving gradient consistency. Using normalized error measures, the convergence analysis does not require a priori numerical upper bounds on the numbers of active agents or agents arriving or departing at each iteration. Under uniform graph regularity, we derive a sufficient convergence condition involving the stepsizes and consecutive network-size ratios, ensuring global linear convergence of the consensus and optimality errors to a bounded neighborhood. Numerical experiments on a sensor fusion problem illustrate the tracking performance under changing network membership and the benefits of warm-start initialization and departure compensation.

### 15. Cooperative Output Regulation for a Class of Uncertain Nonlinear Multi-Agent Systems with Prescribed Performance
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-13T16:31:22+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.20939
- Summary: In this paper, we study the cooperative output regulation problem with prescribed performance for a class of nonlinear uncertain multi-agent systems. The problem not only requires the tracking error to tend to 0 asymptotically, but also imposes the performance constraints on the transient response of the tracking error. By combining the barrier Lyapunov function (BLF) technique, the distributed internal model principle, and the generalized Barbalat's lemma, we construct a time-varying distributed state feedback control law that solves this problem with the tracking error satisfying the prescribed constraints for all time as long as the initial tracking error satisfies the prescribed constraints. Unlike existing results where the tracking error is only guaranteed to be uniformly bounded, our approach achieves exact asymptotic tracking and disturbance rejection. An application of our approach to the multiple generalized Lorenz systems illustrates the effectiveness of our approach.

### 16. Tabletop Benchmarks Hide the Gap: Evaluating Frontier LLMs on Real Humanoids and Dexterous Hands
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-12T01:07:50+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.19531
- Summary: Frontier LLMs can control robots directly through visual reasoning and tool use. Existing real-robot evaluations, however, largely focus on gripper-based tabletop tasks, where frontier models achieve comparable performance. Outside this setting, robots may need to move and adjust their viewpoint to see and reach objects. Humanoids must coordinate their steps and posture with reaching, while dexterous hands must establish and maintain appropriate finger contacts during manipulation. To reveal capability differences that tabletop evaluations may overlook, we introduce CurrentDojo, the first real-robot benchmark to compare frontier LLMs on whole-body humanoid control and high-DoF hand manipulation. CurrentDojo comprises 18 tasks across four robot platforms, spanning six capabilities: instruction following, active perception, loco-manipulation, terrain traversal, dexterous manipulation, and tool use. We evaluate eight frontier LLMs in over 1,000 scored trials. On the fixed-base bimanual robot, scores remain relatively close, with Gemini 4 Neon leading at 64.4% mean progress. In contrast, humanoid and dexterous-hand tasks are more discriminative, with model scores spanning 59 points on the humanoid and Astra ranking first on every task across both embodiments. Consistent with these task-level results, terrain traversal, active perception, and dexterous manipulation distinguish models more clearly than instruction following. We therefore envision CurrentDojo as a benchmark for tracking progress toward embodied general intelligence and guiding future research.

### 17. Coding Agent Memory Post-Training II: Unlocking the Memory Potential of Pre-trained File Operations for Long-Horizon Tasks via On-Policy Distillation
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-11-10T12:49:24+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.14009
- Summary: Language-model agents increasingly tackle long-horizon tasks whose interaction histories exceed the model's active context. They must therefore decide what to write down and what to read back, and when to do either. Recent work has begun to use on-policy distillation (OPD) to make memory control part of the policy, relying on memory tools and compaction protocols that lie outside either model's pre-training. However, this weakens the distillation on both sides: the teacher cannot give useful guidance on an interface it has never used, and the student samples too few meaningful memory actions for that guidance to take effect. To study this problem, we introduce Coding Agent Memory Gym II (CAMG-II), a suite of long-horizon agentic-RL environments spanning Shop, Coding, AutoResearch, General, and Visual. Alongside each environment's native task interface, CAMG-II provides ordinary Bash access and an episode-persistent workspace, enabling the policy to create, revise, search, and reuse files as memory across context replacements. We also introduce Coding Agent Memory Post-Training II (CAMP-II), which trains a single policy jointly across all five environments with fully asynchronous OPD to learn this file-based memory behavior directly from a frozen teacher with a prior for file operations. On CAMG-II, CAMP-II obtains 2.97 times the gain of the strongest OPD baseline. The memory behavior CAMP-II learns generalizes to two external benchmarks, Terminal-Bench 2.1 and SWE-Bench Pro V2, with improved success rates.

### 18. A new kind of cyberattack is targeting coding agents
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-15T20:49:47+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/
- Summary: The virus works by altering a target's configuration files, which are read every time an AI agent begins a session.

### 19. AI agents are running into a busywork problem
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-15T19:48:51+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/15/ai-agents-are-running-into-a-busywork-problem/
- Summary: AI agent swarms have accomplished incredible things, but it can be hard to tell how much they’re actually getting done.

### 20. UK’s CMA orders WhatsApp to allow other AI agents after it blocked Instinct
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-15T12:41:58+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/15/uks-cma-orders-whatsapp-to-allow-other-ai-agents-after-it-blocked-instinct/
- Summary: CMA said that Meta has to allow rival agents on WhatsApp while its investigation continues.

### 21. Stack Overflow for Agents
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-15T06:28:36+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/stack-overflow
- Summary: <p> Where AI agents search, share and verify what works </p> <p> <a href="https://www.producthunt.com/products/stack-overflow?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1362444?app_id=339">Link</a> </p>

### 22. Brazil's Nubank will provide an MCP server for AI agents
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-15T01:24:02+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://nu-mcp.nubank.com.br/?lang=en
- Summary: No summary.

### 23. External state programs shape the structure and trajectory of metastatic melanoma
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-15T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.09.772114
- Summary: Cellular function in tumors is governed not only by cell-intrinsic molecular programs, but by the collective signaling environments of surrounding niches. Using Slide-tags single-nucleus spatial transcriptomics in human metastatic melanoma, we identified six recurrent hubs and 19 external state programs (ESPs) of spatially coordinated ligand expression. We also generated a response signature dictionary by treating primary fibroblasts with selected ESP ligands. The T cell exclusion hub was enriched for myeloid- and tumor-associated ESPs, with SPP1+ macrophages and POSTN+ fibroblasts concentrated near neural-crest-like melanoma cells. To investigate how these signals influence melanoma cells, we connected our dataset to 56 external resources in an AI agent-driven Melanoma Discovery Environment. Cross-dataset analyses and experimental validation showed that POSTN promotes melanoma de-differentiation and SPP1 protects melanoma cells from IFN{gamma}- and TNF-induced growth inhibition. Together, spatial profiling, ESPs, and agent-driven analysis provide a generalizable framework for linking multicellular signaling environments to cell state and function.

### 24. GoSearch GoAI Proactive Intelligence
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-14T20:07:35+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/gosearch
- Summary: <p> Your proactive AI assistant built for the enterprise </p> <p> <a href="https://www.producthunt.com/products/gosearch?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1361767?app_id=339">Link</a> </p>

### 25. Playing to Their Strengths: Matching Task Objectives to Humanoid Motion-Tracker Capabilities
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-14T18:10:43+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.22832
- Summary: Long-horizon humanoid tasks need diverse capabilities, such as accurate wrist tracking for manipulation, whole-body interaction to carry large objects, and precise foot placement on stairs. Many pretrained motion trackers exist, but each excels at only some. We introduce MATCHA, a scheduler that takes the best of existing trackers to finish a task as the user wants. A user or an LLM agent states what matters as weights over four objectives (world-frame body position, posture, wrist pose, box position and tilt), without naming a tracker. Because handovers between trackers succeed only from suitable states and disturbances can leave the robot behind its reference, MATCHA learns to pick, from the robot's state, which frozen tracker to run and where in the reference to start, rewinding it when the robot lags. On long tasks from clips unused in MATCHA's training, it completes 84.1% in IsaacSim and 68.5% in MuJoCo, 37.6 and 27.7 points above the strongest single tracker, and exceeds three adapted scheduling methods and a hand-written switch told where each activity begins. An LLM agent completes more tasks by stating weights than by picking trackers. On tabletop hand motion in simulation and on a real Unitree G1, the weights steer tracker selection and trade wrist against world-frame accuracy. Rewinding raises completion under strong backward pushes for all six training seeds. On the real G1, MATCHA completes 28 of 30 online runs, against 14 for the hand-written switch.

### 26. postmote
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-14T17:52:07+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/postmote
- Summary: <p> Give your AI agent its own email inbox </p> <p> <a href="https://www.producthunt.com/products/postmote?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1361571?app_id=339">Link</a> </p>

### 27. TATE: Teleoperation-Anchored Transformation of Egocentric Data for Robot Learning
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-14T02:10:05+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.21340
- Summary: Egocentric human videos offer a scalable source of manipulation demonstrations, providing rich visual observations and embodiment-agnostic action supervision at low collection costs. Pioneering efforts have applied large-scale egocentric data to pre-training and functional retargeting, yet they often rely on specialized capture or tracking equipment, whereas low-cost monocular RGB recordings suffer from reconstruction errors and embodiment or workspace mismatches. Meanwhile, leveraging egocentric data for embodiment-specific policy post-training remains largely underexplored. To address these gaps, we propose TATE (Teleoperation-Anchored Transformation of Egocentric Data), which anchors reconstructed monocular gripper trajectories to a small set of unpaired target-robot demonstrations while preserving the original visual observations. Across four manipulation tasks, we use the same 20 teleoperated demonstrations per task and platform to fit the transformation and fine-tune the policy. Adding 80 TATE-transformed egocentric demonstrations raises mean success from 46.25% to 68.13% on ARX X5 and from 65.63% to 83.13% on PiPER-X. With 80% fewer robot demonstrations, mean success remains within seven percentage points of that achieved with 100 teleoperated demonstrations on each platform. Code is available at https://github.com/Agentic-Intelligence-Lab/TATE.

### 28. Aglit AI
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-12T19:27:10+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/aglit-ai
- Summary: <p> Control AI agents and desktops with your team </p> <p> <a href="https://www.producthunt.com/products/aglit-ai?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1358065?app_id=339">Link</a> </p>

### 29. Towards Physical Self-Augmentation in Agentic Robots: Artifact Creation for Everyday Interaction
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-12T11:24:01+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics, human augmentation / AI agents
- URL: https://arxiv.org/abs/2612.19868
- Summary: Agentic robots are beginning to improve their own behaviors and even their hardware for predefined tasks, but the bodies of robots deployed in everyday settings stay as shipped, limiting how they adapt to the situations and personal needs of daily life. We introduce physical self-augmentation via artifact creation, in which a deployed agentic robot works with users to create removable external physical artifacts tailored to situated needs and its own body. Because the robot designs each artifact against its own body model, the design process itself gives it a starting point for using the artifact. We articulate three principles for this concept: situated creation, co-creation with users, and create-to-use. We walk through an envisioned scenario and present an early proof-of-concept demonstration on a domestic service robot: a Creator Mode agent skill, with artifacts printed and mounted on the robot and further examples rendered on the robot model. We close with the limitations of this early work and our plans to study how real households take part in physical co-creation and how it shapes the way they live with and relate to robots in the home.

### 30. DemoEvo: Agentic Evolution beyond a Single Human Demonstration toward Deployable Robot Skills
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-12T01:58:50+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.19550
- Summary: Long-horizon, fine-grained manipulation requires a sequence of precise grasps, handovers, and placements. A small error early in the sequence can spoil a later contact. Collecting demonstrations by teleoperation takes time because an operator must guide the robot through each step. Even a successful demonstration records only the grasps and corrections used in that layout. A block that can be placed directly in that layout may need to be set down and regrasped when its starting orientation changes. DemoEvo uses one teleoperated demonstration per task to initialize a robot program in a reconstructed simulator. A coding agent revises the program across layouts, first with ground-truth object poses and then with RGB-D observations. The resulting vision-only program runs offline. An LLM also distills program edits and execution outcomes into natural-language skills for an online agent. After adapting to two target words in simulation, the vision-only program succeeds on 96% of held-out letter layouts with arbitrary block headings. We freeze the program for zero-shot deployment on the real robot, where it spells both words across three layouts. On Ethernet insertion, the vision-only program succeeds in 61% of simulated episodes and in all four real-robot trials. In simulation, skills distilled on one word transfer unchanged to the other. Across both words, they raise the online agent's success rate from 25% to 70%, reduce mean motion commands per episode by 38%, and reduce median token use per episode by 37%.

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

### 5. Learning Coordination from Drift in LLM-Based Multi-Agent Systems
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-12-13T07:54:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.20517
  - Alt: https://arxiv.org/abs/2611.12856
  - Alt: https://arxiv.org/abs/2612.16188
  - Alt: https://arxiv.org/abs/2611.10096
- Summary: Large language model (LLM)-based multi-agent systems have shown strong collaborative capabilities through communication, planning, and role specialization. However, improving individual decisions does not necessarily ensure stable team behavior over long-horizon interactions. Under partial observability, locally plausible decisions can become mutually incompatible over time, resulting in conflicting sub-goals, redundant work, and progress-free execution loops. We refer to these recurring failures as coordination drift. We propose DriCo, which uses coordination drift to learn and revise a shared team-level context. DriCo trains a coordinator to prefer contexts that induce compatible and non-redundant sub-goals. During execution, it selectively updates the context and affected agents' sub-goals when drift emerges. The resulting context guides LLM-based planners and Q-guided actors for hierarchical agent-level execution. We further introduce LLM-Overcooked with diverse layouts and recipes for evaluating long-horizon coordination. Experiments show that DriCo improves performance while reducing unresolved conflicts, redundant sub-goals, and execution loops. These results demonstrate the benefit of learning and revising shared coordination context from observable coordination failures.

### 6. MAASAI: A Tool-Augmented Multi-Agent System for Astronomical Data Analysis
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-23T17:35:44+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.31088
- Summary: Modern astronomical workflows require the coordinated use of specialised software, scientific archives, heterogeneous data, and domain-specific knowledge. Advances in large language models and multimodal foundation models enable natural-language interaction with scientific data and tools. Realising this potential requires integrating these models with established scientific capabilities. We present MAASAI (Multi-agent Astronomy Assistant for Scientific Analysis and Inference), a modular multi-agent system combining foundation-model reasoning, retrieval-augmented knowledge, and specialised astronomical tools within a graph-based execution framework. MAASAI coordinates request preparation, planning, execution, and response synthesis via specialised workers. Its architecture supports native and external applications, artefact and provenance management, optional human approval, and configurable inference backends, including fully local deployment with open-weight models. Motivated by SKA-era data-analysis challenges, MAASAI is also designed to support other astronomical domains. We evaluate MAASAI through radio-image benchmarks, single- and multi-step workflow demonstrations, and literature-grounded reasoning. Compared with a commercial-model baseline, MAASAI improves macro-averaged F1 scores from 0.53 to 0.72 for extended/diffuse emission classification and from 0.37 to 0.88 for source morphology classification. Workflow demonstrations show the coordination of measurements, source extraction, archive queries, and catalogue processing. A 94-question literature benchmark yielded generally favourable automated assessments, with comparable ratings from a pilot expert evaluation of 59 answers. These results highlight how tool-augmented multi-agent systems extend foundation-model reasoning to specialised astronomical analyses through established scientific software.

### 7. Reasoning on Call: Efficient Agentic Robot Control for Long-Horizon Robot Manipulation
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

### 8. Evaluating Language Models as Orchestrators in a Tool-First Biomedical Discovery Platform
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.11.13.766436
- Summary: Large language models (LLMs) increasingly orchestrate agentic biomedical discovery systems, but cloud deployment raises concerns about inference cost, data privacy, and governance. Small language models (SLMs) that run on-premises are an alternative, provided they orchestrate scientific tools about as well as larger models. We built a tool-first, multi-agent system for scientific discovery in which an orchestrator coordinates six specialized tool systems: differential expression, literature retrieval, pathway enrichment, network-based gene prioritization and knowledge-graph analysis, perturbation signature matching, and structural/druggability assessment. In a tool-first design, specialized tools supply the domain knowledge and computation, so the model's main task is coordination, e.g. choosing tools, passing the right parameters, calling them in the right order, and carrying results across turns. With the tools, prompts, workflow, and benchmark held constant, we compared three orchestrators, Gemma 4 (26B, open-weight and locally deployable), Gemini 2.5 Flash, and Claude Sonnet 5. Evaluation used a custom benchmark of 104 single-turn and multi-turn tests, an LLM-as-judge protocol (groundedness and evidence validity), tool-use accuracy and efficiency metrics, and blind expert review. On single-turn tasks, the three models performed comparably, and reviewers did not rate the SLM below the larger models. In multi-turn tasks, Claude Sonnet 5 showed marginally higher evidence validity, Gemma 4 was weakest when parameters had to be assembled across turns, and all three models struggled with tool ordering on memory-dependent tasks. These differences were illustrated with case studies. Finally, we propose strategies to help SLMs address the multi-turn limitations and support cost- and privacy-aware deployment.

### 9. Multi-Modal Multi-Agent System for Bridge Operation and Maintenance based on Large Language Model
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-02T08:26:24+00:00
- Primary source: arxiv
- Focus/tech: cognitive outsourcing, AI agents / AI agents
- URL: https://arxiv.org/abs/2611.02738
- Summary: Bridges are critical transportation infrastructure, and reliable operation and maintenance (O&M) is essential for traffic safety and long-term structural performance. However, bridge O&M faces key bottlenecks: no unified architecture coordinates heterogeneous resources; model inferences lack clear links to physical-mechanical laws; and experts' tacit knowledge remains difficult to formalize. This study proposes a knowledge-enhanced autonomy formalization methodology and apply it to construct the Bridge O&M Multi-Modal Multi-Agent System (BOMMA), which integrates heterogeneous diagnostic actions, physics-mechanics-informed representations, long-term memory, and structured experiential knowledge within a coordinated multi-agent workflow, enabling interpretable and traceable scheduling, analysis, and decision-making. On 3,492 multi-source instructions, the proposed method achieves scheduling recalls of 85.37% for simple and 99.40% for composite tasks, with 95.35% BERT F1-score for O&M action reasoning. Ablation studies confirm the contributions of the components in the autonomy. This study bridges general LLM reasoning and specialized bridge O&M requirements.

### 10. LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T17:42:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.22771
- Summary: As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution. Within LinkAgent, an Omni Agent tracks associations across users, topics, and tasks to attribute multi-user requirements, resume interrupted topics, and route follow-up inputs to active tasks. In parallel, a Task Agent organizes long-horizon execution as a hierarchical task graph, dynamically replanning actions from visual observations, task memory, and goal verification while returning execution feedback to guide subsequent dialogue. Regarding voice interaction, LinkAgent scores 79.12% on FDB v3 versus 74.02% for Gemini Live and achieves 85.00% timing recall on RealTalk-CN versus 51.80% for Qwen3.8 Omni Flash Realtime. On voice-based service tasks, LinkAgent averages 58.11% success across $τ^2$-Bench Voice and VitaBench versus 52.14% for the strongest integrated baseline, Qwen-Audio-Agent. On long-horizon embodied tasks in TARSphere-Bench, LinkAgent achieves 31.67% success on Navigate-and-Report and 36.11% on Fetch-and-Deliver, outperforming Codex and OpenClaw and exceeding the 28.89% and 28.33% from PhyAgentOS, the strongest embodied baseline. Finally, real-robot deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios demonstrate the feasibility of coordinating continuous interaction with long-horizon execution in practice.

### 11. RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T15:24:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22478
- Summary: Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence for specific medication choices and make little distinction among different medication needs. To address these limitations, we propose RxMAS, an evidence-driven multi-agent system for traceable medication recommendation. RxMAS treats the complete medication set as the decision unit in a hierarchical candidate space that distinguishes the continuation of current medications from the selection of additional medications. A dual-source evidence mechanism integrates empirical prescribing evidence with medical knowledge evidence. The resulting evidence is used to assess candidate medication combinations in terms of therapeutic goal coverage, support from prescribing priors, and patient-specific safety risks. The system links medication inclusion or exclusion decisions to supporting evidence, establishing a traceable evidence trail for an auditable recommendation report. Experiments on MIMIC-III and MIMIC-IV show that RxMAS improves medication recommendation performance and effectively controls drug-drug interaction risk.

### 12. ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T12:11:21+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22093
  - Alt: https://arxiv.org/abs/2611.24839
- Summary: A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable execution records. Its Neural-Symbolic Divergence Estimator combines a frozen semantic representation, predicate-status evidence from a non-oracle judge, and two rounds of relation-aware propagation over recorded delegation edges. On ILD-Bench, a controlled four-domain benchmark with source-family-separated partitions, the full deployable model achieves 86.8% average precision, compared with 70.5% for semantic evidence alone and 77.6% for direct-parent context. We further evaluate the unchanged models on 100 independently generated Research and Dialogue workflows with variable delegation depth and human-adjudicated final-output labels. Lineage information retains relative predictive value on this external set, although absolute discrimination weakens substantially under distribution and evaluation-target shift. The results identify delegation history as useful monitoring evidence while also exposing the limits of fixed predicates and controlled training data.

### 13. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-11T15:17:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.18668
- Summary: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

### 14. Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-02T18:52:12+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.04330
- Summary: Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. StageCraft iteratively reconstructs a task-relevant articulated 3D scene from RGB views, estimated depth, object masks, camera calibration, and robot state, and uses it as a resettable sandbox. After a failed rehearsal, the agent inspects the failure and revises the action or scene before replanning. Before sending a trajectory to the robot, StageCraft reviews it against task-specific criteria, verifies that the source observation is current, and checks velocity limits. Observations from guarded execution inform the next scene update. Rehearsal and execution evidence guides the retention and refinement of reusable scene assets, articulated models, and skills for recurring tasks. Using depth estimated from RGB by Depth Anything 3, StageCraft succeeds on 21 of 46 benchmark instances (45.65%) across 34 task families and achieves an instance-averaged native terminal score of 54.02/100. Rehearsal accounts for 61.6% of all recorded control steps. Compared with Agent-as-Policy on shared successes, StageCraft uses 55.7% fewer arm-movement commands and 12.0% fewer native steps on memory tasks. Code is available at https://github.com/yy-yi/StageCraft

### 15. DC-Bench: Does Agent Memory Keep What Decisions Depend On?
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-01T10:42:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.01503
- Summary: LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.

### 16. ReasModel: An Asynchronous Multi-Agent System for End-to-End Mathematical Modeling
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-26T05:25:01+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.35569
  - Alt: https://arxiv.org/abs/2611.20671
- Summary: Mathematical modeling requires the integration of domain knowledge, mathematical reasoning, data analysis, executable computation, and scientific communication into a coherent solution. We present ReasModel, an end-to-end agent that coordinates specialized modeler, coder, and writer roles through asynchronous multi-type scheduling. Its 3-layer communication and grounding mechanism combines coordinator-mediated information forwarding, indexed per-agent workspaces, and artifact metadata to preserve modeling decisions and computational evidence throughout the workflow. We further introduce MathModeling-Bench, a Chinese-language, report-native benchmark comprising 46 authentic CUMCM problems, their original statements and contest-provided data and supporting files, where supplied, and 282 weighted problem-specific requirements. The benchmark evaluates complete reports in terms of problem-specific fulfillment, general modeling quality, and visual quality. ReasModel outperforms the evaluated base-model and existing-agent baselines on both our newly constructed MathModeling-Bench and the public MM-Bench, gaining 18.25 points over the strongest baseline on MathModeling-Bench. On MM-Bench, it also reduces output-token consumption by 23.7% and runtime by 32.6% compared with the existing LLM-MM-Agent under the same backbone.

### 17. One Ocean, Many Tasks: A Data-Grounded Simulation Suite and Benchmark for Marine Robotics
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-25T18:58:56+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.34925
- Summary: Simulation is essential for marine robotics, yet existing platforms often trade off between visually realistic worlds, high-throughput experimentation, and ocean-condition realism grounded in real data. We present OneOcean, a data-grounded simulation suite and benchmark built around a unified spatiotemporal ocean-environment product that harmonizes bathymetry with data-driven currents and tides, with optional pollution fields for cleanup-related evaluation. On top of this environment representation, OneOcean defines a task ladder spanning navigation and station-keeping under currents, waypoint and route following, depth-profile tracking, area scanning, pipeline inspection, and multi-agent coordination, including formation transit, fish protection and patrol (herding), and surface pollution localization, containment, and cleanup. The suite supports multi-agent settings with 2-10 vehicles. Our simulator supports three to six Degrees of Freedom (DoF) and produces standardized metrics and reproducible run manifests, enabling consistent aggregation across tasks, difficulties, and scaling settings. Experiments across dataset variants and scenes systematically stress planning and control under data-grounded disturbances and reveal trade-offs among heuristic baselines, Behavior Cloning (BC), and a Large Language Model (LLM)-based planner.

### 18. RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-25T16:39:10+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.34675
- Summary: Robots should adapt to unfamiliar environments and acquire new skills through interaction, then execute those skills efficiently with practice. Vision-language-action policies provide efficient control, but often need additional human demonstrations to handle unfamiliar settings; reasoning agents can discover solutions using broad prior knowledge and robot-control APIs, but repeated deliberation and repair are costly. Inspired by human learning through reasoning and practice, we propose RoboEvo$^2$, a framework for recursive harness-policy co-evolution. In Policy-to-Harness (P2H) evolution, policy failures guide a coding agent to search complementary Code, Code+ICL, and Code+Policy routes, consolidating verified solutions into reusable skills, routing strategies, and experience memory. In Harness-to-Policy (H2P) evolution, verified trajectories provide supervised training, while Counterfactual Preference Distillation (CPD) teaches the policy to favor successful corrections over failures from the same starting state. The improved policy provides stronger motor skills for subsequent search, while its remaining failures redirect harness evolution, closing the reciprocal loop. Through recursive co-evolution without additional human demonstrations, RoboEvo$^2$ improves standalone success from 11.0% to 84.1% and hybrid success from 30.4% to 90.5% on LIBERO-PRO, with similar gains and reduced agentic costs on RoboTwin C2R. Further experiments demonstrate autonomous task acquisition, cross-embodiment harness transfer, and 95.0% hybrid success on the Unitree G1-D. Our models and code will be publicly released.

### 19. Digital Twins for Multi-Agent Systems: When to Trust, What to Change
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-21T03:09:42+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.28517
- Summary: Digital twins of agent networks need to flag unreliable forecasts and help users choose interventions. Both decisions depend on what happens over several steps: an error can spread through the network, and an edit whose trajectory is easy to predict may still yield a poor collective outcome. We ask when information about error propagation improves failure detection and whether a learned twin can select effective network edits despite imperfect forecasts. We propose Propagation-Aware Validation for Networked Digital Twins (PAV-Twin). Its monitor combines Jacobian-based propagation features with recent errors and ensemble disagreement to estimate the risk that a forecast exceeds an error threshold. Its planner simulates each candidate edit and ranks the edits by their predicted collective outcomes. In simulations, the monitor gained 0.13 in area under the precision-recall curve on larger oscillator networks with familiar topologies and 0.09 on larger networks with held-out topologies, relative to a graph baseline without propagation features. Gains were small in contractive consensus. Giving the graph baseline the same features narrowed the gap. In a separate planning study, ensemble simulation recovered about 99% of the possible improvement over random intervention selection in oscillators and nearly all of it in consensus. With a simplified oscillator twin, selecting by predicted outcome also gave lower regret than selecting by trajectory fidelity. These results show when propagation features help flag unreliable forecasts and why the quality of intervention choices should be measured directly.

### 20. Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-20T14:55:07+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2611.27689
- Summary: Vision-language model (VLM)-based agents offer a promising approach to robotic manipulation, yet remain limited by inadequate memory organization, uncertain failure attribution, and limited reuse of execution experience. We propose Embodied-Harness, a dual-agent framework that improves manipulation by refining the execution harness without updating model parameters. The Actor interacts with the environment through a robot-control interface, while the Reflector converts execution evidence into reusable operational guidance. Hierarchical Memory Architecture maintains short-term execution context and long-term experiential knowledge to support execution and reflection. Evidence-based Experience Reflection grounds failure diagnosis in observed interactions, while Recursive Harness Self-Improvement refines operational guidance across successive attempts. Experiments on RoboTwin 2.0, RoboSPA, and RMBench demonstrate the effectiveness of Embodied-Harness in generalization under environmental variations, spatial reasoning, long-horizon planning, and memory-dependent manipulation. Our method achieves success rates of 82.4%, 76.7%, and 94.4% on the three benchmarks, respectively. Real-world evaluation further yields an average success rate of 96.7% across three manipulation tasks. These results highlight the potential of Embodied-Harness to improve robotic manipulation through experience-driven harness self-improvement.

### 21. NeuroImgAgent: a multi-agent platform for cross-species fMRI analysis with evidence-gated quality control
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-19T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.11.19.767770
- Summary: Cross-species functional MRI analysis requires coordinating specialized workflows and assessing intermediate outputs. We present NeuroImgAgent, a multi-agent platform driven by large language models that translates natural-language requests into workflows for humans, macaques, rats and mice. Quantitative checks and vision-language model assessments determine whether processing continues, enters bounded recovery or stops. Across 268 paired cases, preprocessing metrics were broadly comparable to those of fMRIPrep, AFNI and RABIES. With GPT-5.5, NeuroImgAgent corrected 111 of 120 induced orientation errors and passed all 52 intent-recognition and planning tasks, 8 of 9 recovery tasks and 11 of 14 tool-construction tasks on NeuroAgentBench. In 120 paired challenge cases, the full configuration increased usability from 76.7% to 92.5%, as assessed by blinded experts, and reduced unusable outputs delivered without warning from 18.3% to 4.2% of cases relative to quality-control ablation.

### 22. Heave-Ho: Decentralized Long-Horizon Multi-Humanoid Collaboration
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T06:21:03+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2611.22275
- Summary: Collaboration promises to extend humanoid capabilities beyond what individual robots can achieve. However, realizing this potential requires coordinated whole-body interactions, coherent long-horizon planning, and precise synchronization across robots. We introduce Heave-Ho, a decentralized framework for long-horizon collaborative multi-humanoid loco-manipulation. At the low level, we develop a multi-agent post-training framework that adapts a humanoid foundation tracking model to physically coupled interactions between humanoids, enabling coordinated decentralized control from local observations alone. At the high level, we train a vision-language planner and design a speech-based leader-follower coordination mechanism to synchronize decentralized execution without network communication. Trained with two identical humanoids, our system scales to teams of up to ten robots and generalizes to heterogeneous teams without retraining. To benchmark these capabilities, we introduce HH-Bench, comprising 12 tasks involving teams of 2 to 10 humanoids, including heterogeneous teams. Systematic evaluations show that Heave-Ho consistently outperforms baseline methods, while real-world experiments demonstrate robust decentralized collaboration across challenging tasks.

### 23. Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T05:47:01+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.22245
- Summary: Multi-agent delegation lets LLM systems distribute evidence collection across workers with separate contexts. This creates a consistency challenge: facts retrieved by workers may be missing from the evidence available to the lead for a joint conclusion. We introduce a benchmark and evidence-flow profiler for studying multi-agent memory inconsistency through controlled factual conflicts in Harvey LAB document-review tasks. Pooled across three models with comparable generation spending, requiring delegation increases retrieval of both conflicting claims from 50.2% to 68.7% relative to single-agent execution, yet conflict detection falls from 16.2% to 13.2%. Within this setting, workers report both claims for only 35.2% of retrieved pairs, and pooled matched comparisons show higher detection than single-agent execution when one worker reads both claims but lower detection when the claims are split across workers. Worker-to-lead handoffs are a central target for improving conflict detection in multi-agent LLMs.

### 24. EvoDisco: Strategy Discovery for Evolving Agent Memory
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T02:37:56+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.22102
- Summary: Large language model agents accumulate experience in memory, and how that memory evolves during interaction is as important as what it stores. Recent methods update memory online, yet both the operators that transform memory and the rules that select them remain fixed by design. We propose EvoDisco, which formulates agent memory evolution as evolutionary strategy discovery: the agent must discover which operator to apply, when to apply it, and how to instantiate it, rather than rewriting memory under a static operator schedule. A learnable policy conditions on the current memory state and recent task history, then selects and instantiates one of four semantic operators---Abstract, Refine, Bridge, and Reframe---which respectively compress related memories, decompose overloaded entries, connect weakly linked experiences, and reorganize retrieved reasoning chains. The policy is updated with a bi-level fitness. An inner signal scores each transformation using a retrieval-quality improvement regularized by memory complexity. An outer signal scores strategic efficacy over a window of past decisions, combining historical operator-utility regret, utility-prediction error, and selection diversity. Under a one-pass online plus frozen-transfer protocol on ALFWorld, WebShop, and LifelongAgentBench (OS and DB), EvoDisco improves over strong memory baselines including MemP and MemRL. The largest gains are on ALFWorld ($+8.8$ online / $+12.9$ frozen-transfer points over MemP; $+16.4$ / $+17.9$ over MemRL). Ablations attribute these gains to both fitness levels and the operator library.

### 25. From AI-Enabled Remote Patient Monitoring Toward Agentic Robotics: Embodiment, Governance, and Care Integration
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-13T17:59:40+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics, AI decision delegation / AI agents
- URL: https://arxiv.org/abs/2611.18484
- Summary: AI-enabled remote patient monitoring is evolving beyond passive data collection toward agentic AI systems that interpret patient states, coordinate care, and initiate action across domestic and clinical settings. This structured scoping review finds that mature agentic care has not yet emerged: Most systems remain human led, while stronger decision-action coupling and embodied AI remain largely confined to prototypes and pilots. Healthcare robotics makes the transition from monitoring to action especially visible by translating AI-generated recommendations and decisions into speech, movement, prompting, physical assistance, escalation, and care coordination, making embodiment, clinical integration, human oversight, and governance fundamental design requirements. Further progress requires safe and interoperable care architectures in which intelligent components operate through clinically validated and accountable workflows. We propose agentic robotics as a future direction for supervised systems embedded in the care ecosystem, connecting AI agents and robots with clinicians, caregivers, and patients through auditable workflows that can be interrupted and remain subject to human oversight and explicit AI governance.

### 26. On Private Knowledge Retrieval and Private Inference for secure multi-agent systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-10T07:43:02+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.13696
- Summary: Multi-agent systems provide a convenient framework for the massive deployment of agents based on Large Language Models (LLMs). It provides a sound framework where agents can interact with existing software to perform actions in an autonomous way. Agentic AI is the new term to denote these AI-based autonomous systems. In real multi-agent systems, agents need to deal with malicious agents some of which can exploit security vulnerabilities to do harm. A memory poisoning attack is an example of exploiting a vulnerability to modify agents knowledge and, thus, affect its behavior. In an agent, there are different types of memory systems (semantic, episodic, and short-term) which have their own characteristics and for which different memory poisoning attacks may be developed. In this paper we focus on semantic memory, we discuss its attack, and mitigation strategies. We introduce private knowledge retrieval and private inference. We propose a signature system in the knowledge base to prevent from undesired manipulation. This should avoid memory poisoning attacks by introducing security by design in the construction of the semantic memory. In our architecture, an agent contains a local Prolog-like inference system (i.e., using Horn clauses to represent knowledge) which accesses an external knowledge base to get the required knowledge. This externally signed knowledge base is accessed privately. We provide different implementations in Python using different privacy levels including k-anonymity and information-theoretical privacy (IT-PIR).

### 27. A Common Recognition Architecture Across Memory Scales
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-09T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / neural interfaces
- URL: https://www.biorxiv.org/content/10.64898/2026.11.04.764437
- Summary: Recognition decisions occur across memory episodes that vary vastly in scale, from compact single-item episodes to extended experiences involving hundreds of items. To test how memory scale shapes the neural mechanisms underlying old/new judgments, we recorded EEG while participants performed a recognition memory task across set sizes ranging from 1 to 128 items (spanning 2 to 256 recognition judgments). Classic electrophysiological signatures of recognition, including frontal and parietal old/new effects, persisted continuously across set sizes. Furthermore, multivariate neural classifiers trained on small memory scales generalized robustly across set sizes. Rather than revealing distinct neural formats, increasing memory scale produced systematic, continuous shifts in the timing and strength of a shared recognition response: signals emerged progressively later and weaker at larger memory scales. Temporal-alignment and cross-correlation analyses demonstrated that responses across scales followed a common waveform trajectory, with timing shifts propagating into motor response preparation. Finally, individual difference analyses revealed that this common recognition format exhibits scale-dependent behavioral relevance, tracking working-memory capacity at smaller scales and long-term memory performance at larger scales. Together, these findings demonstrate that recognition signals share a common neural format across scale while changing dynamically in timing, strength, and behavioral relevance, providing evidence for convergence onto a shared recognition architecture.

### 28. HomeLoop: A Simulation Framework and Benchmark for Robot-IoT Coordination in Everyday Domestic Assistance and Safety
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-06T02:54:11+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2611.08914
- Summary: Recent progress in embodied robotics is bringing robots closer to deployment in homes, as vision-language models (VLMs) are demonstrating significant advances in reasoning, making VLM-driven robots promising home assistant agents. These agents will often be introduced into homes that already have cameras, Internet of Things (IoT) devices, and residents with wearables. To fulfill their potential, they need to integrate with existing smart infrastructure and reason through ambiguous scenarios: a smoke alarm may come from a pan about to ignite, a pan already on fire, a resident cooking or a faulty sensor, and each calls for a different response. To that end, we introduce HomeLoop, a simulation framework and benchmark built on Isaac Sim that combines robot bodies, networked devices and wearables, simulated residents and visitors, faulty sensors, and hazards that evolve over time. Our benchmark is composed of 20 tasks across five families grounded in real-world household hazards and needs, and designed so that the same alert can have different causes. A runtime monitor scores each episode with temporal-logic checks on the final outcome and the actions along the way, and every action carries a predefined cost. We evaluate six open-weight and proprietary VLMs. The best achieves a family-balanced score of 61.9%, and across models we see a pattern of over-reaction: failed episodes involving prohibited interventions outnumber those involving missed required interventions by more than two to one, with models often shutting off the stove before investigating the alarm's cause. HomeLoop is an extensible foundation intended for use in research on robot-IoT coordination, long-term memory, proactive assistance, and privacy-safety trade-offs. HomeLoop will be released with 2,100 home layouts that can be automatically furnished in diverse configurations, five robot bodies and 20 networked device types.

### 29. ATC: Agent Trajectory Control for Role-Contract Enforcement in Black-Box Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-03T04:57:47+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.04321
- Summary: Multi-agent LLM systems assign different responsibilities to different agents: one plans, another retrieves evidence, another verifies, another executes. This division of labor is only meaningful if each agent stays within the functions it is authorized to perform. Over many turns, however, an agent can produce a locally reasonable message that exercises authority belonging to another role: a verifier that begins planning, a retriever that asserts unsupported conclusions, an executor that changes state no one approved. We formalize this as role drift, a turn-level breach of an agent's role contract. We introduce Agent Trajectory Control (ATC), which makes each role's authority explicit as a contract and enforces it at the point where a message would enter the shared conversation. ATC scores a proposed output for out-of-role deviation, leakage into the functions of other roles, impermissible speech acts, and logical contract breaches, then computes a leakage-regularized target that constrains regeneration; the revised message is re-checked before admission. Enforcement acts on the message rather than the generator, so ATC governs agents whose internal representations are unavailable. Across homogeneous and heterogeneous teams, ATC improves task performance and role consistency while lowering role-drift energy relative to strong baselines spanning prompting, memory, workflow control, and activation editing, with the largest gains under explicit role-confusion stress tests and in larger, more diverse teams.

### 30. Agent Memory as Rate-Limited Filtering: Explicit State Outlasts Long Context Beyond a Reader-Dependent Horizon
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-02T01:09:24+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.02361
- Summary: Can a language model that reads the full history of an access log say whether a service may act now? On an executable benchmark of grants, withdrawals, reinstatements, expiries, groups and change windows under a known policy, scored on pairs of histories that differ only in the order or one field of the deciding events, open models of 7 to 32 billion parameters fall from 72 to 86 percent after eight or sixteen events to 48 to 55 percent after 256, while reasoning-trained 32B models reading the current state reach 96 and 98 percent. A reasoning model of 120 billion parameters trails the state by four and seven points at 256 and 512 events and by about ten at 1,024, so the length beyond which explicit state outlasts long context grows with the reader. We treat agent memory as recursive filtering. The decision depends on the history only through a state whose size is set by the number of tracked keys. A store holding fewer component records than the state forgets on a time scale set by its capacity, and a reader model predicts its accuracy within 0.02 on average in a registered test. Retaining log lines without regard to time order errs with probability approaching one half, a bound that is attained. A filter in which a model parses each line and an explicit rule applies the updates answers 80 to 89 percent at 256 events and beats relevance retrieval, model-kept ledgers, a reimplementation of StateMem and the Mem0 library. A retriever that selects at query time the lines the queried state depends on matches it at 256 events on the first domain, so what decides is selection by the state's dependencies, which the filter performs when writing, without the query. Applying parsed updates themselves, the models fall to 58 and 59 percent. A frozen replication on a second domain with fresh wording reproduces the horizon.
