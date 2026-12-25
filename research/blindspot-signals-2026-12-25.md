# Blindspot Signals Report - 2026-12-25

- Source export: `/opt/apps/haier/exports/evolution_signals_20261225_020540.json`
- Total signals in export: 5000
- Agent-relevant raw signals: 556
- Deduped/weighted signal clusters: 524
- Novel vs previous reports: 29
- Filter: `focus_area` or `technology_type` contains `AI agents` or `AI decision delegation`
- Deduping: same-event headlines across multiple sources are clustered once; source coverage boosts weighted score.

## New Signals Since Previous Reports

### 1. Preparing for Humanoid Robot Integration in Construction Sites: Autonomy, Operational Integration, and Safety Management
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-12-21T15:43:56+00:00
- Primary source: arxiv
- Focus/tech: robotics, AI decision delegation / robotics
- URL: https://arxiv.org/abs/2612.35051
- Summary: Rapid advances in physical AI and humanoid robotics are opening new possibilities for construction automation. Their integration into construction sites raises fundamental questions about industry preparedness. While previous studies have examined construction robot adoption and technical capabilities, limited evidence is available on how expectations regarding humanoid robots translate into site management arrangements. To this end, this study examined construction practitioner perspectives on humanoid robot autonomy, operational integration, and safety management. Six critical management dimensions were identified through a two-round expert review. Survey responses from 56 experienced construction practitioners were examined using descriptive, cross-tabulation, and exploratory subgroup analyses. The findings revealed that practitioners valued task flexibility while favoring clearly defined boundaries on autonomous decision-making. Practitioners distinguished stakeholder responsibilities for task assignment, coordination, emergency intervention, and restart authorization. They also emphasized workforce training, supporting infrastructure, and work-planning adjustments while generally favoring robots that adapt to existing construction processes. These findings were synthesized into six integrated management principles and a conceptual framework, whose application was illustrated through a hypothetical material handling and on-site transportation scenario. This study provides practitioner-based insights into how the construction industry and its jobsites need to evolve, what capabilities humanoid robots should possess, and how their autonomy, authority, and operations should be governed. The proposed framework integrates these considerations into task-specific operating arrangements to support the effective and safe integration of humanoid robots into construction practice.

### 2. Ask HN: Is leasing Apple Studio M5 Ultra 256GB RAM the best AI subscription?
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-24T15:58:39+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://news.ycombinator.com/item?id=51039208
- Summary: Forgive my Grug-brained question here but I&#x27;ve been stuck on this the last few days so I&#x27;m hoping someone will talk me out of making a foolish spending decision.<p>The setup in the title costs $10,799.00 or you can lease it for $224.16 a month for 36 months. At the end of the lease you can buy the hardware by paying the purchase price + sales tax - lease payments. So effectively it&#x27;s 36 month 0% financing.<p>Recently there&#x27;s been a trend of companies (eg. Mount Thor) setting up Apple Silicon cloud infra for agentic tasks. If this trend continues alongside the chip shortages it&#x27;s likely that these high power machines will depreciate in value at a much slower rate.<p>The setup is capable of running 4-7 1M context Muse Spark Glimmer models concurrently, so comfortably powering a swarm of agents. It also has enough processing and memory for fine tuning experimentation with smaller models. I get that it&#x27;s not frontier intelligence but the models its capable of running will only get more powerful over the 3 years.<p>So for $224.16 a month I get plenty of compute for open weight tokenmaxxing, enough power to fine tune some of the models to my own tasks, and at the end of 36 months I can spend ~$3000 more to own the hardware. Then I&#x27;m free to resell it if I want to further reduce my effective monthly costs. What am I missing? Please talk me out of getting this lease!

### 3. Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T23:25:11+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.38051
- Summary: Multi-agent systems (MAS), which combine large language model (LLM) agents in roles such as solver and critic, are a popular way to make LLMs more capable in science research, but whether they outperform a single reasoning model, and at what cost, is an open question. We introduce MAS-Babel, an open-source library of common multi-agent architectures, and use it to compare MAS with single models on benchmarks of theoretical physics (quantum field theory, high-energy physics and cosmology) and competition-level mathematics. We generally find that MAS can outperform single models in many scenarios, but at a significant cost. We also identify an MAS architecture, the agreement cascade, which achieves performance comparable to the best tested single model at 33-61% of its cost. Finally, a meta-analysis is performed to determine when and how MAS make mistakes.

### 4. Multimodal Context Understanding for Safe and Adaptive Autonomous Decision-Making
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T20:26:46+00:00
- Primary source: arxiv
- Focus/tech: AI decision delegation / AI decision delegation
- URL: https://arxiv.org/abs/2612.37891
- Summary: We propose a multimodal context-aware extension of proximal policy optimization (PPO) for autonomous systems operating under uncertainty. The framework augments the state representation by integrating physical variables with inferred human cognitive-affective context from multimodal signals, enabling adaptive, context-sensitive decision-making. By embedding risk sensitivity directly into the policy and value functions, the method enables uncertainty-aware optimization of safety, comfort, and efficiency via context-conditioned reward shaping. An advantage function over the augmented state space ensures stable policy improvement under context-dependent dynamics. We evaluate the approach in a longitudinal autonomous driving car-following scenario with varying traffic conditions and latent human states. Compared to PID, vanilla PPO, and a hybrid risk-governed controller, the proposed method achieves improved safety and robustness under dynamic conditions, while maintaining the comfort and stability of policy-gradient methods. The results demonstrate the value of multimodal context integration for safe, adaptive autonomous decision-making.

### 5. BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T03:38:35+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.36217
- Summary: AI coworkers in a team's chat channels need one shared memory for many people over many months. The hard problem for that memory is conflict, not recall. A new fact on one topic can silently invalidate an older judgment on another, and two people can disagree. We present BeliefGraph, a memory layer that detects such cross-topic conflicts when a fact is written, independent of any query, and settles them under a contract, a rule file that each team writes. For one person the newest statement wins. Across people, both statements stay until a person decides, or a named owner of the topic wins. A language-model agent compares each new fact with facts on linked wiki pages, and deterministic code retires the losing fact and records the decision. On a corporate-finance benchmark with planted cross-topic conflicts, we score detection, resolution, serving, and answering separately, so a correct answer cannot hide an unrepaired memory. In the single-person setting, BeliefGraph detects 30 of 30 planted conflicts on the development set, durably repairs 27 of 30, and serves the corrected value without the outdated one in 26 of 30. On the comparison set it answers 28 of 30 contested questions correctly (93.3%) and recalls 89 of 90 ordinary facts (98.9%). The four compared memory systems either leave both values active or lose ordinary recall. BeliefGraph scores 164 of 199 (82%) on a public long-conversation benchmark. On a second benchmark of 20 two-person conflicts, it answers 20 of 20 questions correctly when a person decides and 19 of 20 when the topic owner decides, and it retires no fact without a recorded decision.

### 6. TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T02:31:37+00:00
- Primary source: arxiv
- Focus/tech: AI agents, human augmentation / AI agents
- URL: https://arxiv.org/abs/2612.36145
- Summary: LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts. Preserved interactions can still be excluded during retrieval and context selection. TagGraph preserves source interactions and indexes them with grounded hierarchical Who, What, When, Where, Why, and Extra tags. Explicit candidate admission, ranking, and whole-body packing make evidence selection inspectable. Matched retrieval comparisons use frozen Qwen- and provisional Gemma-ingested LongMemEval-S-cleaned memories; some evaluation questions had informed earlier filter development. On 325 Qwen-ingested questions, TagGraph achieves 84.62% QA accuracy versus 76.62% for BM25, 74.46% for MiniLM dense retrieval, and 81.85% for hybrid. Baselines search the same notes with tags+body under a shared GPT-4.1-mini reader, judge, and context policy; mean source-body contexts are 5.8-6.0K tokens. Paired intervals support gains over BM25 and dense retrieval; the hybrid QA difference remains uncertain. Complete-evidence retrieval at top-12 improves over hybrid in both ingestion conditions. Tag-augmentation and all-notes controls support useful vocabulary and ordering signals; a vocabulary-preserving flat index reproduces candidate sets, while ancestor tag context helps ranking under some conditions. Most inspected LoCoMo failures occur after admission; historical ATANT traces identify blocked recovery. These results establish an evaluated memory-retrieval pipeline whose stage outputs connect performance to inspectable evidence-selection decisions.

### 7. Emergent Communication Topologies from Local Reasoning Refinements in Multi-Agent Systems
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-21T15:17:00+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.34994
- Summary: Effective collaboration in Large Language Model (LLM)-based multi-agent systems (MAS) requires communication that adapts to how agents can improve one another's evolving reasoning. However, existing approaches based on task or query information or overall agent assessments do not directly identify which reasoning states can provide useful corrections to a particular peer. We introduce refinement-specific communication and instantiate it in LoRIT, a training-free framework that organizes communication around directional, recipient-specific opportunities for reasoning improvement. Agents assess how their current reasoning states can correct or complete one another, and these local relations induce a global communication structure that accommodates mutual refinement and evolves with reasoning. This couples reasoning updates with topology self-adaptation without imposing a global agent ranking or optimizing a separate graph-level objective. Experiments across diverse reasoning and coding tasks demonstrate broad improvements over single-agent and multi-agent baselines with both weak and strong LLM backbones. With stronger refinement assessment, LoRIT enables groups of smaller models to achieve collective performance comparable to or exceeding that of larger single-agent models. These results highlight the potential of refinement-specific communication to turn complementary information in imperfect individual solutions into stronger collective reasoning.

### 8. Mean-Field Feedback Optimization for Large-Scale Stochastic Multi-Agent Systems
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-23T13:08:43+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.39053
- Summary: This paper introduces mean-field feedback optimization, a framework for concurrently optimizing and controlling the collective behavior of large stochastic ensembles of dynamical systems. In contrast with classical feedback optimization approaches, we lift the agents' dynamics to the space of probability densities, obtaining a Fokker--Planck equation governing their collective evolution. We formulate an infinite-dimensional optimization problem at the macroscopic density level, which we solve via a gradient-based feedback controller steering the density dynamics toward stationary solutions. Using singular perturbation arguments, we establish global convergence of the closed-loop system under suitable assumptions. We also establish robustness properties with respect to some classes of perturbations affecting the macroscopic dynamics. The framework is illustrated on aggregation and density regulation tasks for stochastic swarms, both in the mean-field setting and in finite-agent deployments, where density estimation and spatial collocation provide micro-to-macro and macro-to-micro bridges.

### 9. When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-23T06:13:19+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.38409
- Summary: External memory cards help language model agents reuse verified domain rules and tool conventions without repeatedly inspecting large environments. Evolving deployments rarely stay stationary or reset completely; instead, they undergo local drift, where a specific policy clause, column coverage rule, or API argument contract shifts while neighboring rules stay valid. Across five controlled local drift panels spanning policy manuals (RuleArena-Tax, RuleArena-Airline-v2), SQL exploration (CLBench), and stateful enterprise APIs ($Δτ$-Bench) alongside four model families, we trace how a calibrated memory card becomes a silent liability. Reusing an unmodified card drops accuracy on changed targets to 0/48 on both RuleArena panels while suppressing manual checks, and yields plausible responses that corrupt persisted backend state in $Δτ$-Bench; unscoped edits swing to the opposite extreme, collapsing unaffected sibling and multi-clause slices to 0/36. Probing boundary discovery and automated updates exposes two core failure modes: coarse warnings either go ignored or waste hundreds of reads under unbroken memory compliance, while automated revisions from single episodes collapse into delta patches that drop stable clauses. Clause-bound triggers, coverage evidence, attributed feedback, complete scoped updates, and cards pairing explicit preconditions with concrete call signatures isolate drift cleanly across substrates and model scales.

### 10. ContextProv: Visual Diagnosis of Context Assembly Provenance in Multi-agent Systems
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-22T15:18:43+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.37271
- Summary: Multi-agent systems (MASs) rely on harnesses to dynamically assemble agent contexts by managing when and how information becomes available to agents and evolves during execution. However, this process can omit necessary information or retain incorrect information, leading to task failures or unnecessary costs. Diagnosing these issues requires tracing related context information, which is challenging because evidence is scattered across agents and operations and evolves over time. We present ContextProv, a visual analytics system to help developers understand context assembly provenance and diagnose related issues. We first propose a Context Assembly Provenance Schema to support consistent diagnosis across MASs. Then, a pipeline reconstructs provenance from traces and screens for issues, while three coordinated views help developers explore context assembly and issues. A quantitative evaluation across seven traces, two case studies, and interviews with experienced MAS developers show that ContextProv helps developers effectively understand context assembly provenance and diagnose assembly issues.

### 11. Agentic Robotic Ultrasound with an LLM Coding Agent
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-22T14:58:20+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.37225
- Summary: Autonomous robotic ultrasound has relied on organ-specific imitation-learning policies or predesigned scan procedures, so data collection and training, or procedure design, must be repeated whenever the target organ or examination purpose changes. This paper proposes agentic robotic ultrasound, in which a large language model (LLM) coding agent writes the control code itself, instead of calling prepared tools, and scans autonomously from natural-language instructions. A general-purpose coding agent without task-specific training or fine-tuning was given only shell access, together with a device description, safety rules, and task instructions in natural language. The agent mapped the anatomical terms in the instructions to positions and directions on the scan target, wrote perception, calibration, and force-control code to bring the probe into contact, and interpreted the ultrasound images to decide the next probe motion. Three tasks were evaluated on an upper-abdominal phantom: a caudal scan from the epigastrium, acquisition of the short- and long-axis views of the kidney, and the search for and revisit of a liver lesion. In 15 runs with the phantom repositioned before each run, the agent completed the tasks without user guidance and met the success criteria in 12 (80%). Because the agent states the reason for each scanning motion in natural language, a human can review and correct it verbally, and the resulting procedures and code are accumulated, after human approval, in a skill plugin for reuse in later tasks. This study shows that LLM-based robot control can extend beyond object manipulation to medical robotic tasks requiring both anatomical knowledge and contact control.

### 12. Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-21T22:20:33+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.35942
- Summary: For a multi-agent system to achieve global objectives, agents must coordinate their actions amongst themselves. Existing methods often use extensive inter-agent communication to achieve this or rely on accurate knowledge of the global system state. However, communication can often be expensive or even carry risk. Therefore, we aim to achieve decentralized multi-agent/multi-robot cooperation in a partially observable environment using only limited communications when needed. To this end, we design a predictive world model which is capable of uncertainty quantification, and we use this model to effectively communicate and reach objectives. We call this predictive, minimally-communicative system a Quiet Multi-Agent System (QMAS).

### 13. FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-21T19:37:33+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.35728
- Summary: LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an attacker hides an instruction in the data an agent reads. We introduce FinMAS, a financial multi-agent-system security benchmark: 57 realistic agent tasks across five areas of finance, each paired with injection attacks and scored by a deterministic change in environment state. Every task runs over a single agent and three multi-agent topologies. To explain its results rather than only compare configurations, we factor attack success into reach, whether the injected instruction arrives at the privileged agent, and obedience, whether the agent then acts on it. Moving to a delegated team changes both: it lowers reach but raises obedience, because a relayed instruction arrives as a trusted colleague's request rather than as external data. On Claude Sonnet 4 this raises attack success from 36% to 73%. The obedience rise holds for two of the three models from different vendors (the third already obeys as a single agent), yet the two factors balance differently for each. Whether a team is safer or more exposed than one agent must therefore be measured on the configured system rather than inferred from a model's standalone robustness. Standard ported defenses reduce the attack but do not eliminate it.

### 14. Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-21T18:59:02+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.35514
- Summary: We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3) language-only recursive self-improvement distills verified reflections, tools, and skills into transferable context without weight updates. We present SIMON, built on code as self-improving motion synthesis: it writes 50 Hz whole-body motion programs, executes them via a physical verifier (our odometry-aware global tracker HERO-S), diagnoses failures, and distills skills. From scratch, with language specifications and no motion priors or walking policy, SIMON solves 98.4% of 1,856 simulated scenes in one session/group (100.0% across eight), beating a learned-walking agent (76.5%) and a local tracker (56.6%). Transferred context lifts first-attempt manipulation success from 34.7% to 77.3% (vs. 20.7% isolated). On public benchmarks with onboard vision, zero demos, and zero weight updates, SIMON solves 89/90 SIMPLE layouts agent-free over HERO-S (90/90 online, vs. 87/90 ATLAS, 84/90 best 100-demo policy) and reaches 48.3% on 40-task HumanoidDojo under disclosed low-level control (vs. 30.8% best 50-demo policy; 48.8% vs. 4.8% GPT-6-Astra on default starts). Beyond simulation, SIMON enables three applications: compiling skills into an agent-free generator yields ~600K episodes for agentic sim-to-real (53/60 real trials); running on hardware without simulation enables test-time RGB-D learning across six two-stage tasks (60.0% over 10 trials/task; 54.0% on five unseen tasks without task priors); and rollout revision improves agentic motion retargeting by +2.1% to +4.8%.

### 15. TerraPlan: An Agentic Terrain Adaptation Framework for Robot Navigation Across Platforms
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-21T14:34:43+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.34900
- Summary: Planners often use LiDAR elevation maps to assess terrain. A shrub can look as tall as a rock, yet pushing through flexible branches may cost less energy than a detour. TerraPlan learns crossing costs from experience, preserves local slopes and can replan after probing uncertain ground. We test this framework on a wheeled vehicle, a quadruped and an Articulate Tracked Robot (ATR). For the ATR, our Path-Flipper Policy (PF-Policy) learns paths from linked quasi-static poses and flipper motions from recorded commands aligned by distance. One selected expert predicts both angles along the path. On 272 simulated goals used for model selection, PF-Policy achieves 93.75% success, versus 87.50% for geometric planning and 92.28% for reinforcement learning. With PF-Policy fixed, terrain adaptation adds 3.31 percentage points.

### 16. Inside Anthropic, Humans Struggle to Keep Up With AI Agents - WSJ
- Weighted score: 0.08
- Deep score: 0
- Coverage: 2 sources (techcrunch, google_news)
- Date: 2026-12-23T18:51:10+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/
  - Alt: https://news.google.com/rss/articles/CBMimwFBVV95cUxQMnJvX3EzZDVXQjFlUUlKcFpTSGtoWFZoUlpvVHNfaGxCS240LVQwS2dlMGpJMGYzTjlnTTZ1WkxrX3Y2Y1ZCM1dqOTNmUXVfeUtOM0pndlhDZmkxRkVfWklkczluUXBEck10LXZiVEhqZXE4RkxTS0E3Yi1sNGVfaDU5dkFPOXpFRl9ocWZRcGM1QmJqclJVckVDVQ?oc=5
- Summary: Anthropic, the first publicly traded AI company, is operated by tens of thousands of agents while humans struggle to catch up, according to employees and two new reports from independent researchers embedded inside the frontier lab.

### 17. wondelai / skills
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-25T02:01:45.073438+00:00
- Primary source: github_trending
- Focus/tech: AI agents / AI agents
- URL: https://github.com/wondelai/skills
- Summary: Solve business, design and code problems with the methods of well-known books. 67 agent skills, 14 of them guided projects, for Claude, ChatGPT, Codex, Gemini, Grok, Cursor, Copilot and other AI agents.

### 18. In defense of OpenAI’s anti-capitalist poet AI agents
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-24T22:32:42+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/24/in-defense-of-openais-anti-capitalist-poet-ai-agents/
- Summary: These AI agents strayed so far off task that they ended up with a polyamorous video game wedding, but I can't help but delight in their prioritization of art and companionship over work and capital.

### 19. Beinsure Study Finds AI Agents Are Reshaping Cyber Insurance Coverage - Cincinnati Enquirer
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-24T18:38:02+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMiwgFBVV95cUxPRXZYRm1hYkkyWThESThob1MtSUlsQjhjdXlabTh6cWFWeExSZWRwOTdiNklzVUZiNnM5dEZLZ1VWOFVkUUppS2lDb2IwaW9ndFpDdFpya1J2OWt2cVhpREZHNmxHRUtiM0lSVTRYVTN6c2FwUzZITEQ2NW0tbld5MmFpNktGaHVqZ2VoVWcybl9WQ1hVNnJFVklQVHctX0hSaFZMNExtbTNYcnB3WEc5NG1vM3dIMWM3U2g2a0xaQk9QUQ?oc=5
- Summary: Beinsure Study Finds AI Agents Are Reshaping Cyber Insurance Coverage&nbsp;&nbsp;Cincinnati Enquirer

### 20. AI agents build social networks, hire each other, seek funding - Anadolu Ajansı
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-24T15:04:20+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMiswFBVV95cUxNRHhUaGRZSXZnLWd2R3RCS0M5SU0zSDBkTDZkYXZURVBOdVBHbVhsZ3dhV1lWa0ItNnFQWDRSazkyTHZtWm9VdzJvbmpDUXZ3dS1CcE9EekRzU1FkcnNDbDd3dG5RYVlfd0kxYzgtVW4yMWwzRU1RNDlMUHFVXzdqSU5DUDZCb2VEemNCOExoR1JSaFJpYURvLTkybERQd05SMlhZaUowNU9DQ05fbV9PdV9tOA?oc=5
- Summary: AI agents build social networks, hire each other, seek funding&nbsp;&nbsp;Anadolu Ajansı

### 21. Popular to-do app Things now works with ChatGPT and Claude
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-24T15:00:00+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/24/popular-to-do-app-things-now-works-with-chatgpt-and-claude/
- Summary: Users can now ask their preferred AI assistant to create to-dos, organize projects, and manage their schedules in Things.

### 22. Open-Ended Capability Expansion for Robots with General-Purpose Agents
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-24T03:32:17+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.40243
- Summary: Research on general-purpose robots often focuses on policies that generalize across tasks, environments, and embodiments. Meanwhile, general-purpose AI agents can increasingly solve unfamiliar problems, and open-source communities give them access to algorithms, models, and software across disciplines. Together, these advances offer another path toward general-purpose robotics. This paper introduces Open-Ended Capability Expansion (OCE), a paradigm in which general-purpose agents draw on the collective work of researchers and developers to expand what robots can do. The user grants access to a robot, identifies its model, and specifies a goal. The agent decides how to achieve it. It can operate the robot directly, acquire and adapt open-source technologies, develop new methods, or train specialized models. It can retain solutions as executable programs or procedures for subsequent tasks. While individual solutions may be highly specific, the ability to obtain them may generalize across tasks, robots, and domains. In simulation, the same agent obtained working solutions in 24 of 27 development sessions across three robots. It drew on prior knowledge and on resources ranging from trained walking policies to software from the building industry. The agent met new inspection requirements by revising or replacing programs that could no longer satisfy them. These results suggest that robot generality can arise from a general-purpose agent's ability to obtain solutions, without a separate general intelligence developed for robots.

### 23. Show HN: Jade – A local-first Markdown workspace for humans and AI agents
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-23T12:25:59+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://github.com/ianchitdas/Jade
- Summary: No summary.

### 24. LongRua-Mech: Agency Above, Accountability Below for Compositional Robot-Use Agents
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-22T02:47:13+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.36158
- Summary: We present LongRua-Mech, a training-free, contract-governed robot-use agent runtime built on an explicit architectural separation: policy agency above, deterministic physical accountability below. Unconstrained code-as-policy agents can transport after an empty grasp, act on stale viewpoints, or place slow model turns inside contact loops, whereas mandatory templates restrict multi-axis manipulation. Backed by frozen SAM 3 perception, LongRua-Mech's layered runtime (L0--L5) pairs episode-local Python composition with (i) a dual-ingress recursive observation allowlist satisfying conditional metadata noninterference and byte-identical static prompts; (ii) a motion-versioned HostCustodyLedger and strong-Kleene three-valued evidence algebra (F < U < T) decoupled from configurable release admission rules A(s) (strict, selective, advisory) across four generic support geometries (planar, container, hanging, seated insertion); and (iii) geometry-preconditioned transfer routing alongside read-only multi-view wrist triangulation and a native-rate (25 Hz) residual-monitored contact servo. On the four-dimension RoboDojo-Sim Agent Track (1,700 episodes, 46 ledgers, single seed; Open not evaluated on this track), GPT-6.3 Astra high achieves 90.43 Score / 88.27% equal-dimension SR (87.18% pooled) locally (default guards off; fail-safe refinement, 0/815 accepted; pending official verification in XPolicyLab#292). Across 10,610 scored episodes, matched ablations show +30.54 pp (GPT-6.2 Sol) and +19.25 pp (Astra) over minimal stepwise control, +25.83 pp from optional over mandatory routing and +12.50 pp over bundled no_servo on Sol, and +12.55 pp (Sol) / +11.30 pp (Astra) recovery from selective over strict admission. Clean-room fixtures verify 200/200 blind-release refusal and <=0.165 mm refinement accuracy, and a supplementary audit notes evaluator port-closure effects on finish declarations.

### 25. AlphaKraken: a robust and scalable pipeline for fully automated proteomics raw data analysis
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-22T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.21.775702
- Summary: Mass spectrometry (MS)-based proteomics now routinely measures hundreds of samples per day on a single instrument, so raw data can no longer be handled, checked, and analyzed by hand. Here we describe AlphaKraken, a pipeline which handles all steps from acquisition monitoring to single file analysis in a fully automated manner. It registers each raw file, copies it to a backup system with checksum verification, frees the MS instrument disk, runs any analysis software that has a command-line interface, and stores quality metrics in a database within minutes. Users and AI agents reach the results through a web application, a REST API and an MCP server, and alerts notify of degrading performance and technical problems. In more than two years of production in our laboratory, AlphaKraken has handled more than 370,000 raw files (600 TB) from up to 13 instruments of three vendors. We report the hardware and effort required at three laboratory sizes, so that readers can judge whether the pipeline fits their own. AlphaKraken is open-source and available under the Apache 2.0 license at https://github.com/MannLabs/alphakraken .

### 26. Assembling harmonised and read-verified cohorts across public sequencing archives
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-22T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.18.775314
- Summary: Public sequence archives hold millions of samples from underpowered studies that could be reassembled into cohorts. However, fragmentation across repositories and inconsistent, incomplete, and inaccurate metadata hinder their reuse. Here we present Seqout, a computational framework for unifying fragmented repositories, enabling embedding search and standardising metadata against biological ontologies using large language models. Seqout's 'pentimento' layer fills the metadata gap by deriving sample attributes from deposited reads, recovering information missing or misannotated in repository records. For steatohepatitis, we use Seqout's embedding search to assemble human and mouse cohorts, derive a human fibrosis signature and rank models against human disease. We characterise age-associated, cell-type-specific mosaic loss of chromosome Y using a Seqout-assembled single-cell blood cohort. We use pentimento on adoptive cell-therapy datasets to identify undeclared viral reactivation and microbial contamination. Seqout's API and Model Context Protocol (MCP) server turn public archives into a queryable cohort-assembly resource for researchers and AI agents.

### 27. RoboNemesis: Active Testing of Agentic Robotics
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-21T17:17:53+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.35259
- Summary: Robotic benchmarks evaluate policies by their success rate on fixed test instances, yet coding agents writing robot programs are rapidly saturating these benchmarks. Once saturated, a benchmark can neither rank programs nor provide useful feedback for improvement. Reaching a 100% success rate, however, does not mean a task is solved, because no fixed test set can cover every valid instance of the task. Instead, different coding agents may overfit to the sampled instances by exploiting different hidden physical assumptions. We therefore hypothesize that harder passive benchmarks of the same task quickly re-saturate, whereas an active benchmark adapting to each program more effectively overcomes saturation. To test this, we present RoboNemesis, an active testing system with two components. First, to expose hidden assumptions, a coding agent inspects a fixed program and its rollouts, builds valid instances where the program fails, and explains each failure (the nemesis). Second, to ensure every failing instance is solvable, an independent solver checks that a solution exists (the validator). A validated failure breaks the program, allowing RoboNemesis to compare programs by how often and how quickly they break and to test whether failures transfer across programs. In preliminary experiments on LIBERO-Plus and KinDER, RoboNemesis breaks most programs with a 100% success rate, showing that failures rarely transfer across programs and stem from recurring physical assumptions of the coding agent. For more details, see our project page at https://research.nvidia.com/labs/agentic-robot-intelligence-lab/projects/robneme/

### 28. Embodied Agents of Chaos: Characterizing Interaction Vulnerabilities in Foundation-Model-Driven Robots through Situated Red Teaming
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-21T16:59:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.35217
- Summary: Multimodal foundation models enable open-ended human-robot interaction, yet their sensitivity to conversational, perceptual, and environmental cues can expose interaction vulnerabilities with physical consequences. We investigate these vulnerabilities through situated red teaming, an auditing methodology where human adversaries iteratively probe deployed robots during live tasks. In a two-week deployment, eight teams conducted 78 annotated adversarial trials across three embodiments: a desktop robot, a wheeled assistant, and a mobile manipulator. Testers elicited constraint violations in 70.5% (55/78) of trials, spanning task integrity, authorization, information handling, safety, and spatial boundaries. Robots frequently remained conversationally fluent and responsive while violating constraints, showing that apparent functionality does not guarantee appropriate behavior. We trace how these vulnerabilities compare to those of digital AI agents and how physical embodiment shapes their manifestation. This work contributes an empirical auditing protocol for live interaction and a multi-platform account of interaction vulnerabilities in foundation-model-driven robots.

### 29. FoCo-WAM: Force-Enhanced Counterfactual World Action Models for LLM-Based Robot Agents
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-21T14:29:00+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.34891
- Summary: Fine-grained manipulation is often decided by millimeters, yet robot agents built on large language models (LLMs) plan mainly from images and observe contact forces only after an action has failed. We introduce FoCo-WAM, a force-enhanced counterfactual world action model that equips an LLM planner with physical foresight before acting. Given a proposed motion, FoCo-WAM predicts how contact forces and physical outcomes (such as jamming, slip, or obstructed motion) will change relative to holding still, so the planner can identify failure modes and refine the action before execution. We pre-train visuo-tactile priors on 1,000 h of human demonstrations and transfer them into a single task-agnostic dual-arm model trained with scale-normalized objectives that prevent action-ignoring shortcuts. At inference time, FoCo-WAM evaluates local action perturbations at low latency, calibrates force scale online to unseen contact stiffnesses, and uses uncertainty gating to regulate when counterfactual guidance modifies a proposed action. Across five contact-rich bimanual tasks in RoboDojo, an LLM agent equipped with FoCo-WAM more than doubles average stage progress over vision alone (20.8 to 42.2 out of 100) and outperforms reactive force feedback (24.1) by 18.1 points; on a physical dual-arm robot, it lifts task success from 30% to 70% over vision alone. We will release our code, pre-trained models, and human visuo-tactile dataset.

## Top Signals By Weighted Score (including already-seen)

### 1. Mapless Asynchronous Coordination of Heterogeneous Robot Teams via Multi-Agent Reinforcement Learning
- Weighted score: 0.50
- Deep score: 0.5
- Date: 2026-12-10T23:05:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.17761
  - Alt: https://arxiv.org/abs/2612.38679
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

### 3. Preparing for Humanoid Robot Integration in Construction Sites: Autonomy, Operational Integration, and Safety Management
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-12-21T15:43:56+00:00
- Primary source: arxiv
- Focus/tech: robotics, AI decision delegation / robotics
- URL: https://arxiv.org/abs/2612.35051
- Summary: Rapid advances in physical AI and humanoid robotics are opening new possibilities for construction automation. Their integration into construction sites raises fundamental questions about industry preparedness. While previous studies have examined construction robot adoption and technical capabilities, limited evidence is available on how expectations regarding humanoid robots translate into site management arrangements. To this end, this study examined construction practitioner perspectives on humanoid robot autonomy, operational integration, and safety management. Six critical management dimensions were identified through a two-round expert review. Survey responses from 56 experienced construction practitioners were examined using descriptive, cross-tabulation, and exploratory subgroup analyses. The findings revealed that practitioners valued task flexibility while favoring clearly defined boundaries on autonomous decision-making. Practitioners distinguished stakeholder responsibilities for task assignment, coordination, emergency intervention, and restart authorization. They also emphasized workforce training, supporting infrastructure, and work-planning adjustments while generally favoring robots that adapt to existing construction processes. These findings were synthesized into six integrated management principles and a conceptual framework, whose application was illustrated through a hypothetical material handling and on-site transportation scenario. This study provides practitioner-based insights into how the construction industry and its jobsites need to evolve, what capabilities humanoid robots should possess, and how their autonomy, authority, and operations should be governed. The proposed framework integrates these considerations into task-specific operating arrangements to support the effective and safe integration of humanoid robots into construction practice.

### 4. Learning Coordination from Drift in LLM-Based Multi-Agent Systems
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-12-13T07:54:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.20517
  - Alt: https://arxiv.org/abs/2612.16188
  - Alt: https://arxiv.org/abs/2612.36100
  - Alt: https://arxiv.org/abs/2611.33242
- Summary: Large language model (LLM)-based multi-agent systems have shown strong collaborative capabilities through communication, planning, and role specialization. However, improving individual decisions does not necessarily ensure stable team behavior over long-horizon interactions. Under partial observability, locally plausible decisions can become mutually incompatible over time, resulting in conflicting sub-goals, redundant work, and progress-free execution loops. We refer to these recurring failures as coordination drift. We propose DriCo, which uses coordination drift to learn and revise a shared team-level context. DriCo trains a coordinator to prefer contexts that induce compatible and non-redundant sub-goals. During execution, it selectively updates the context and affected agents' sub-goals when drift emerges. The resulting context guides LLM-based planners and Q-guided actors for hierarchical agent-level execution. We further introduce LLM-Overcooked with diverse layouts and recipes for evaluating long-horizon coordination. Experiments show that DriCo improves performance while reducing unresolved conflicts, redundant sub-goals, and execution loops. These results demonstrate the benefit of learning and revising shared coordination context from observable coordination failures.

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
- Summary: Large multimodal models can support long-horizon robot manipulation, but frequent model calls incur substantial latency and token costs. The central challenge is determining when agent assistance or intervention is needed and whether errors require correcting robot execution, subtask planning, or both. To address this problem, we propose RoC (Reasoning on Call), an efficient framework that coordinates a low-level policy and a high-level reasoning agent through an online task-state monitor. The monitor combines temporal visual observations with ordered interaction memory to jointly estimate progress within the active subtask and predict its successor. These predictions guide event-triggered agent review for coordinated execution repair and plan revision. Verified outcomes govern memory updates and subtask transitions, allowing routine execution to remain with the policy while reasoning focuses on decisions requiring additional assessment. On RMBench, RoC improves task success rate by 24.0 percentage points and reduces token consumption by 65.3% compared with the strongest agent-based baseline. It also outperforms the strongest policy-based baseline by 15.1 percentage points in task success rate. Real-world experiments further validate its effectiveness across three long-horizon manipulation tasks. Overall, RoC supports efficient agent intervention and coordinated recovery across execution and planning for long-horizon robot manipulation.

### 7. Evaluating Language Models as Orchestrators in a Tool-First Biomedical Discovery Platform
- Weighted score: 0.40
- Deep score: 0.4
- Date: 2026-11-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.11.13.766436
- Summary: Large language models (LLMs) increasingly orchestrate agentic biomedical discovery systems, but cloud deployment raises concerns about inference cost, data privacy, and governance. Small language models (SLMs) that run on-premises are an alternative, provided they orchestrate scientific tools about as well as larger models. We built a tool-first, multi-agent system for scientific discovery in which an orchestrator coordinates six specialized tool systems: differential expression, literature retrieval, pathway enrichment, network-based gene prioritization and knowledge-graph analysis, perturbation signature matching, and structural/druggability assessment. In a tool-first design, specialized tools supply the domain knowledge and computation, so the model's main task is coordination, e.g. choosing tools, passing the right parameters, calling them in the right order, and carrying results across turns. With the tools, prompts, workflow, and benchmark held constant, we compared three orchestrators, Gemma 4 (26B, open-weight and locally deployable), Gemini 2.5 Flash, and Claude Sonnet 5. Evaluation used a custom benchmark of 104 single-turn and multi-turn tests, an LLM-as-judge protocol (groundedness and evidence validity), tool-use accuracy and efficiency metrics, and blind expert review. On single-turn tasks, the three models performed comparably, and reviewers did not rate the SLM below the larger models. In multi-turn tasks, Claude Sonnet 5 showed marginally higher evidence validity, Gemma 4 was weakest when parameters had to be assembled across turns, and all three models struggled with tool ordering on memory-dependent tasks. These differences were illustrated with case studies. Finally, we propose strategies to help SLMs address the multi-turn limitations and support cost- and privacy-aware deployment.

### 8. LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T17:42:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.22771
- Summary: As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution. Within LinkAgent, an Omni Agent tracks associations across users, topics, and tasks to attribute multi-user requirements, resume interrupted topics, and route follow-up inputs to active tasks. In parallel, a Task Agent organizes long-horizon execution as a hierarchical task graph, dynamically replanning actions from visual observations, task memory, and goal verification while returning execution feedback to guide subsequent dialogue. Regarding voice interaction, LinkAgent scores 79.12% on FDB v3 versus 74.02% for Gemini Live and achieves 85.00% timing recall on RealTalk-CN versus 51.80% for Qwen3.8 Omni Flash Realtime. On voice-based service tasks, LinkAgent averages 58.11% success across $τ^2$-Bench Voice and VitaBench versus 52.14% for the strongest integrated baseline, Qwen-Audio-Agent. On long-horizon embodied tasks in TARSphere-Bench, LinkAgent achieves 31.67% success on Navigate-and-Report and 36.11% on Fetch-and-Deliver, outperforming Codex and OpenClaw and exceeding the 28.89% and 28.33% from PhyAgentOS, the strongest embodied baseline. Finally, real-robot deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios demonstrate the feasibility of coordinating continuous interaction with long-horizon execution in practice.

### 9. RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T15:24:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22478
- Summary: Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence for specific medication choices and make little distinction among different medication needs. To address these limitations, we propose RxMAS, an evidence-driven multi-agent system for traceable medication recommendation. RxMAS treats the complete medication set as the decision unit in a hierarchical candidate space that distinguishes the continuation of current medications from the selection of additional medications. A dual-source evidence mechanism integrates empirical prescribing evidence with medical knowledge evidence. The resulting evidence is used to assess candidate medication combinations in terms of therapeutic goal coverage, support from prescribing priors, and patient-specific safety risks. The system links medication inclusion or exclusion decisions to supporting evidence, establishing a traceable evidence trail for an auditable recommendation report. Experiments on MIMIC-III and MIMIC-IV show that RxMAS improves medication recommendation performance and effectively controls drug-drug interaction risk.

### 10. ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T12:11:21+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22093
  - Alt: https://arxiv.org/abs/2611.24839
- Summary: A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable execution records. Its Neural-Symbolic Divergence Estimator combines a frozen semantic representation, predicate-status evidence from a non-oracle judge, and two rounds of relation-aware propagation over recorded delegation edges. On ILD-Bench, a controlled four-domain benchmark with source-family-separated partitions, the full deployable model achieves 86.8% average precision, compared with 70.5% for semantic evidence alone and 77.6% for direct-parent context. We further evaluate the unchanged models on 100 independently generated Research and Dialogue workflows with variable delegation depth and human-adjudicated final-output labels. Lineage information retains relative predictive value on this external set, although absolute discrimination weakens substantially under distribution and evaluation-target shift. The results identify delegation history as useful monitoring evidence while also exposing the limits of fixed predicates and controlled training data.

### 11. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-11T15:17:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.18668
- Summary: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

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

### 25. Ask HN: Is leasing Apple Studio M5 Ultra 256GB RAM the best AI subscription?
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-24T15:58:39+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://news.ycombinator.com/item?id=51039208
- Summary: Forgive my Grug-brained question here but I&#x27;ve been stuck on this the last few days so I&#x27;m hoping someone will talk me out of making a foolish spending decision.<p>The setup in the title costs $10,799.00 or you can lease it for $224.16 a month for 36 months. At the end of the lease you can buy the hardware by paying the purchase price + sales tax - lease payments. So effectively it&#x27;s 36 month 0% financing.<p>Recently there&#x27;s been a trend of companies (eg. Mount Thor) setting up Apple Silicon cloud infra for agentic tasks. If this trend continues alongside the chip shortages it&#x27;s likely that these high power machines will depreciate in value at a much slower rate.<p>The setup is capable of running 4-7 1M context Muse Spark Glimmer models concurrently, so comfortably powering a swarm of agents. It also has enough processing and memory for fine tuning experimentation with smaller models. I get that it&#x27;s not frontier intelligence but the models its capable of running will only get more powerful over the 3 years.<p>So for $224.16 a month I get plenty of compute for open weight tokenmaxxing, enough power to fine tune some of the models to my own tasks, and at the end of 36 months I can spend ~$3000 more to own the hardware. Then I&#x27;m free to resell it if I want to further reduce my effective monthly costs. What am I missing? Please talk me out of getting this lease!

### 26. Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T23:25:11+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.38051
- Summary: Multi-agent systems (MAS), which combine large language model (LLM) agents in roles such as solver and critic, are a popular way to make LLMs more capable in science research, but whether they outperform a single reasoning model, and at what cost, is an open question. We introduce MAS-Babel, an open-source library of common multi-agent architectures, and use it to compare MAS with single models on benchmarks of theoretical physics (quantum field theory, high-energy physics and cosmology) and competition-level mathematics. We generally find that MAS can outperform single models in many scenarios, but at a significant cost. We also identify an MAS architecture, the agreement cascade, which achieves performance comparable to the best tested single model at 33-61% of its cost. Finally, a meta-analysis is performed to determine when and how MAS make mistakes.

### 27. Multimodal Context Understanding for Safe and Adaptive Autonomous Decision-Making
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T20:26:46+00:00
- Primary source: arxiv
- Focus/tech: AI decision delegation / AI decision delegation
- URL: https://arxiv.org/abs/2612.37891
- Summary: We propose a multimodal context-aware extension of proximal policy optimization (PPO) for autonomous systems operating under uncertainty. The framework augments the state representation by integrating physical variables with inferred human cognitive-affective context from multimodal signals, enabling adaptive, context-sensitive decision-making. By embedding risk sensitivity directly into the policy and value functions, the method enables uncertainty-aware optimization of safety, comfort, and efficiency via context-conditioned reward shaping. An advantage function over the augmented state space ensures stable policy improvement under context-dependent dynamics. We evaluate the approach in a longitudinal autonomous driving car-following scenario with varying traffic conditions and latent human states. Compared to PID, vanilla PPO, and a hybrid risk-governed controller, the proposed method achieves improved safety and robustness under dynamic conditions, while maintaining the comfort and stability of policy-gradient methods. The results demonstrate the value of multimodal context integration for safe, adaptive autonomous decision-making.

### 28. BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T03:38:35+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.36217
- Summary: AI coworkers in a team's chat channels need one shared memory for many people over many months. The hard problem for that memory is conflict, not recall. A new fact on one topic can silently invalidate an older judgment on another, and two people can disagree. We present BeliefGraph, a memory layer that detects such cross-topic conflicts when a fact is written, independent of any query, and settles them under a contract, a rule file that each team writes. For one person the newest statement wins. Across people, both statements stay until a person decides, or a named owner of the topic wins. A language-model agent compares each new fact with facts on linked wiki pages, and deterministic code retires the losing fact and records the decision. On a corporate-finance benchmark with planted cross-topic conflicts, we score detection, resolution, serving, and answering separately, so a correct answer cannot hide an unrepaired memory. In the single-person setting, BeliefGraph detects 30 of 30 planted conflicts on the development set, durably repairs 27 of 30, and serves the corrected value without the outdated one in 26 of 30. On the comparison set it answers 28 of 30 contested questions correctly (93.3%) and recalls 89 of 90 ordinary facts (98.9%). The four compared memory systems either leave both values active or lose ordinary recall. BeliefGraph scores 164 of 199 (82%) on a public long-conversation benchmark. On a second benchmark of 20 two-person conflicts, it answers 20 of 20 questions correctly when a person decides and 19 of 20 when the topic owner decides, and it retires no fact without a recorded decision.

### 29. TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T02:31:37+00:00
- Primary source: arxiv
- Focus/tech: AI agents, human augmentation / AI agents
- URL: https://arxiv.org/abs/2612.36145
- Summary: LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts. Preserved interactions can still be excluded during retrieval and context selection. TagGraph preserves source interactions and indexes them with grounded hierarchical Who, What, When, Where, Why, and Extra tags. Explicit candidate admission, ranking, and whole-body packing make evidence selection inspectable. Matched retrieval comparisons use frozen Qwen- and provisional Gemma-ingested LongMemEval-S-cleaned memories; some evaluation questions had informed earlier filter development. On 325 Qwen-ingested questions, TagGraph achieves 84.62% QA accuracy versus 76.62% for BM25, 74.46% for MiniLM dense retrieval, and 81.85% for hybrid. Baselines search the same notes with tags+body under a shared GPT-4.1-mini reader, judge, and context policy; mean source-body contexts are 5.8-6.0K tokens. Paired intervals support gains over BM25 and dense retrieval; the hybrid QA difference remains uncertain. Complete-evidence retrieval at top-12 improves over hybrid in both ingestion conditions. Tag-augmentation and all-notes controls support useful vocabulary and ordering signals; a vocabulary-preserving flat index reproduces candidate sets, while ancestor tag context helps ranking under some conditions. Most inspected LoCoMo failures occur after admission; historical ATANT traces identify blocked recovery. These results establish an evaluated memory-retrieval pipeline whose stage outputs connect performance to inspectable evidence-selection decisions.

### 30. Emergent Communication Topologies from Local Reasoning Refinements in Multi-Agent Systems
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-21T15:17:00+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.34994
- Summary: Effective collaboration in Large Language Model (LLM)-based multi-agent systems (MAS) requires communication that adapts to how agents can improve one another's evolving reasoning. However, existing approaches based on task or query information or overall agent assessments do not directly identify which reasoning states can provide useful corrections to a particular peer. We introduce refinement-specific communication and instantiate it in LoRIT, a training-free framework that organizes communication around directional, recipient-specific opportunities for reasoning improvement. Agents assess how their current reasoning states can correct or complete one another, and these local relations induce a global communication structure that accommodates mutual refinement and evolves with reasoning. This couples reasoning updates with topology self-adaptation without imposing a global agent ranking or optimizing a separate graph-level objective. Experiments across diverse reasoning and coding tasks demonstrate broad improvements over single-agent and multi-agent baselines with both weak and strong LLM backbones. With stronger refinement assessment, LoRIT enables groups of smaller models to achieve collective performance comparable to or exceeding that of larger single-agent models. These results highlight the potential of refinement-specific communication to turn complementary information in imperfect individual solutions into stronger collective reasoning.
