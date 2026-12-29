# Blindspot Signals Report - 2026-12-29

- Source export: `/opt/apps/haier/exports/evolution_signals_20261229_020514.json`
- Total signals in export: 5000
- Agent-relevant raw signals: 556
- Deduped/weighted signal clusters: 526
- Novel vs previous reports: 10
- Filter: `focus_area` or `technology_type` contains `AI agents` or `AI decision delegation`
- Deduping: same-event headlines across multiple sources are clustered once; source coverage boosts weighted score.

## New Signals Since Previous Reports

### 1. Agentic control of cryo-FIB-SEM for autonomous lamella preparation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-28T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.22.776183
- Summary: Cryo-electron tomography resolves molecular structure and organization in situ, but preparing lamellae by cryogenic focused ion beam milling remains a bottleneck: assessing grids, choosing sites, placing milling patterns and deciding when to stop polishing depend on an expert operator's judgement, and scripted automation often fails when a sample departs from what the recipe assumes. We have developed a framework that allows a general-purpose large language model agent (Claude) to autonomously operate a cryo-FIB-SEM to prepare lamellae starting from a plain-language description of the experiment. Built on the open-source fibsemOS and AutoLamella software, the framework combines existing microscope automation with the agent's ability to interpret images, reason about experimental outcomes and write and execute code. Layered safety controls enforce instrument limits and operator-defined permissions independently of the agent's reasoning. In four runs across seven grids on two instruments, the agent selected 70 sites and produced 50 intact lamellae, 32 of which it estimated to be 200 nm or thinner. The agent adapted polishing to individual specimens, assessing the outcome of each pass and performing between one and eleven passes per lamella. Offline evaluations of 61 experimental decisions revealed differences between models and showed that domain-specific guidance in the harness improved the agent's ability to determine when to stop polishing. The agent's ability to write and execute code also enabled it to extend its own experimental capabilities by developing new tools for image analysis and acquisition that were incorporated into its toolset for subsequent runs. Together, these results establish a framework for delegating extended, adaptive experiments to AI agents. We envisage a new mode of scientific instrumentation in which researchers specify experimental objectives in natural language and agents independently determine how to achieve them, continually …

### 2. OnKoLoop: A Multi-Agent Framework for Evidence-Grounded Hypothesis Generation in Oncology
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-28T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.27.777024
- Summary: Large language models (LLMs) can generate biomedical hypotheses, but the evidence supporting these hypotheses is often limited. Identifying where this limitation arises remains challenging because most systems evaluate only the final output. We investigated whether locally hosted, open-weight models can generate evidence-grounded hypotheses comparable to those of hosted models and which stages of the generation process influence evidential support. We developed OnKoLoop, a modular multi-agent framework that generates competing hypotheses and links each to source claims and supporting or contradicting evidence. Fourteen language models were evaluated on SciFact (200 claim-abstract pairs) and BioDSA-1K (59 hypothesis-validation tasks). Twelve models subsequently generated 256 hypotheses across three independent replicates using a published IDO1 inhibition study. A fixed LLM judge, blinded to model identity, evaluated each hypothesis across six dimensions. Model performance varied less on SciFact (macro-F1 0.79-0.89) than on BioDSA-1K (0.31-0.63). Hosted models outperformed local models by an average of 0.069 (95% CI 0.041-0.098) on the evaluation rubric. However, the highest-scoring local model matched one hosted model. Evidential support was the lowest-scoring dimension across all twelve models (mean 0.36), despite high falsifiability scores (mean 0.84). Evidential support correlated strongly with the number of claims extracted from the source paper (r = 0.80) and weakly with the proportion of retrieved evidence labelled as supporting (r = 0.07). The automated judge agreed with the expert majority in 19 of 26 decisive comparisons (73%, 95% CI 54-86%). Both ranked the same hypothesis and model first. These findings identify claim extraction as a potential target for improving evidence-grounded hypothesis generation. By making each stage of hypothesis development traceable and independently measurable, OnKoLoop enables researchers to assess supporting evidence, …

### 3. AI Agent Decision Making: Risks, Biases & Controls (2026) | AgentsPulse - GitHub
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-27T16:00:00+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMic0FVX3lxTE5CSVNxc2l2eWlBNmNoMHprbHFKek5NbFZkbnlkSlMxNV9XRjg1aENWbnNKazFQQ1l2dFFVSDdkRW14X2pKZUV4djZVSmJXUEo5T1NxcUNBVlRfS1RPN0w0X3M1U1FodTFjVHFtQ0Z5bEpOTzg?oc=5
- Summary: AI Agent Decision Making: Risks, Biases & Controls (2026) | AgentsPulse&nbsp;&nbsp;GitHub

### 4. Going Rogue in Japan: How Autonomous AI Agents Are Making Unauthorized Purchases and Leaking Emails - The Japan News
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-27T12:00:00+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMieEFVX3lxTE5SMUN3NDl1RWJnaFpuZDVJckNqVmFBSE5wWTdReGxPYmlRNmU2YW5pSURJM2p0X2xyNVdITWFsVGpkT0hkZW5BWWF3cGxfSVZkQ3hQRVBVOGk4cjFVUkxCV2hqX3JtcjdHcTRnMVFBNVR6SXBXVVlmZA?oc=5
- Summary: Going Rogue in Japan: How Autonomous AI Agents Are Making Unauthorized Purchases and Leaking Emails&nbsp;&nbsp;The Japan News

### 5. Top 12 AI Governance Tools Compared - AIMultiple
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-24T08:00:00+00:00
- Primary source: google_news
- Focus/tech: AI decision delegation / AI decision delegation
- URL: https://news.google.com/rss/articles/CBMiVEFVX3lxTE93elN3N1RRSVd6aGtqdVNUTG5Lbnh4SnZselBnM244MFBRV3VPNDl4NF96VFlmVDNaMDRGaW5OVV9rRDBfcy1jRUlWVGdJWVQxOWZQOQ?oc=5
- Summary: Top 12 AI Governance Tools Compared&nbsp;&nbsp;AIMultiple

### 6. Inside Anthropic, Humans Struggle to Keep Up With AI Agents - WSJ
- Weighted score: 0.08
- Deep score: 0
- Coverage: 2 sources (techcrunch, google_news)
- Date: 2026-12-23T18:51:10+00:00
- Primary source: techcrunch
- Focus/tech: AI agents / AI agents
- URL: https://techcrunch.com/2026/12/23/inside-anthropic-ai-agents-run-the-show-and-humans-try-to-catch-up/
  - Alt: https://news.google.com/rss/articles/CBMimwFBVV95cUxQMnJvX3EzZDVXQjFlUUlKcFpTSGtoWFZoUlpvVHNfaGxCS240LVQwS2dlMGpJMGYzTjlnTTZ1WkxrX3Y2Y1ZCM1dqOTNmUXVfeUtOM0pndlhDZmkxRkVfWklkczluUXBEck10LXZiVEhqZXE4RkxTS0E3Yi1sNGVfaDU5dkFPOXpFRl9ocWZRcGM1QmJqclJVckVDVQ?oc=5
- Summary: Anthropic, the first publicly traded AI company, is operated by tens of thousands of agents while humans struggle to catch up, according to employees and two new reports from independent researchers embedded inside the frontier lab.

### 7. thisnick / agent wechat
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-29T02:01:43.194216+00:00
- Primary source: github_trending
- Focus/tech: AI agents / AI agents
- URL: https://github.com/thisnick/agent-wechat
- Summary: Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端

### 8. AI Agents and Non-Human Identities: How to Regulate Their Autonomy and Cybersecurity - Telefónica
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-28T08:30:00+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMipwFBVV95cUxORkpoOUNhdEczcXpBVnp5UFpfc1BDS0JoUjl1VHJ6aUtmR19mWEZ3WGE1VXpDYnRTbG9ubFhabGpHSFhfUzRiUGRCc2J0YUVQTFhIYWpsWHhzUndteUItWEpLY1lqdXhmblhIeTBEZ3MtYldQR3pIMnhOejExemJ5ckRhRGNyUnpOOGhVQS0yeXpyLVNtWnZZQUNJV0xpN25ab0RySVNadw?oc=5
- Summary: AI Agents and Non-Human Identities: How to Regulate Their Autonomy and Cybersecurity&nbsp;&nbsp;Telefónica

### 9. visiongrep
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-27T12:51:26+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/visiongrep
- Summary: <p> grep for images, built for AI agents </p> <p> <a href="https://www.producthunt.com/products/visiongrep?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1385486?app_id=339">Link</a> </p>

### 10. World Model for Agentic Commerce
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-17T14:44:32+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/gordon-world-model
- Summary: <p> Stress-test your store checkout with AI agents before launch </p> <p> <a href="https://www.producthunt.com/products/gordon-world-model?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1367567?app_id=339">Link</a> </p>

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

### 8. Agentic control of cryo-FIB-SEM for autonomous lamella preparation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-28T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.22.776183
- Summary: Cryo-electron tomography resolves molecular structure and organization in situ, but preparing lamellae by cryogenic focused ion beam milling remains a bottleneck: assessing grids, choosing sites, placing milling patterns and deciding when to stop polishing depend on an expert operator's judgement, and scripted automation often fails when a sample departs from what the recipe assumes. We have developed a framework that allows a general-purpose large language model agent (Claude) to autonomously operate a cryo-FIB-SEM to prepare lamellae starting from a plain-language description of the experiment. Built on the open-source fibsemOS and AutoLamella software, the framework combines existing microscope automation with the agent's ability to interpret images, reason about experimental outcomes and write and execute code. Layered safety controls enforce instrument limits and operator-defined permissions independently of the agent's reasoning. In four runs across seven grids on two instruments, the agent selected 70 sites and produced 50 intact lamellae, 32 of which it estimated to be 200 nm or thinner. The agent adapted polishing to individual specimens, assessing the outcome of each pass and performing between one and eleven passes per lamella. Offline evaluations of 61 experimental decisions revealed differences between models and showed that domain-specific guidance in the harness improved the agent's ability to determine when to stop polishing. The agent's ability to write and execute code also enabled it to extend its own experimental capabilities by developing new tools for image analysis and acquisition that were incorporated into its toolset for subsequent runs. Together, these results establish a framework for delegating extended, adaptive experiments to AI agents. We envisage a new mode of scientific instrumentation in which researchers specify experimental objectives in natural language and agents independently determine how to achieve them, continually …

### 9. LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T17:42:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.22771
- Summary: As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution. Within LinkAgent, an Omni Agent tracks associations across users, topics, and tasks to attribute multi-user requirements, resume interrupted topics, and route follow-up inputs to active tasks. In parallel, a Task Agent organizes long-horizon execution as a hierarchical task graph, dynamically replanning actions from visual observations, task memory, and goal verification while returning execution feedback to guide subsequent dialogue. Regarding voice interaction, LinkAgent scores 79.12% on FDB v3 versus 74.02% for Gemini Live and achieves 85.00% timing recall on RealTalk-CN versus 51.80% for Qwen3.8 Omni Flash Realtime. On voice-based service tasks, LinkAgent averages 58.11% success across $τ^2$-Bench Voice and VitaBench versus 52.14% for the strongest integrated baseline, Qwen-Audio-Agent. On long-horizon embodied tasks in TARSphere-Bench, LinkAgent achieves 31.67% success on Navigate-and-Report and 36.11% on Fetch-and-Deliver, outperforming Codex and OpenClaw and exceeding the 28.89% and 28.33% from PhyAgentOS, the strongest embodied baseline. Finally, real-robot deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios demonstrate the feasibility of coordinating continuous interaction with long-horizon execution in practice.

### 10. RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T15:24:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22478
- Summary: Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence for specific medication choices and make little distinction among different medication needs. To address these limitations, we propose RxMAS, an evidence-driven multi-agent system for traceable medication recommendation. RxMAS treats the complete medication set as the decision unit in a hierarchical candidate space that distinguishes the continuation of current medications from the selection of additional medications. A dual-source evidence mechanism integrates empirical prescribing evidence with medical knowledge evidence. The resulting evidence is used to assess candidate medication combinations in terms of therapeutic goal coverage, support from prescribing priors, and patient-specific safety risks. The system links medication inclusion or exclusion decisions to supporting evidence, establishing a traceable evidence trail for an auditable recommendation report. Experiments on MIMIC-III and MIMIC-IV show that RxMAS improves medication recommendation performance and effectively controls drug-drug interaction risk.

### 11. ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T12:11:21+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22093
  - Alt: https://arxiv.org/abs/2611.24839
- Summary: A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable execution records. Its Neural-Symbolic Divergence Estimator combines a frozen semantic representation, predicate-status evidence from a non-oracle judge, and two rounds of relation-aware propagation over recorded delegation edges. On ILD-Bench, a controlled four-domain benchmark with source-family-separated partitions, the full deployable model achieves 86.8% average precision, compared with 70.5% for semantic evidence alone and 77.6% for direct-parent context. We further evaluate the unchanged models on 100 independently generated Research and Dialogue workflows with variable delegation depth and human-adjudicated final-output labels. Lineage information retains relative predictive value on this external set, although absolute discrimination weakens substantially under distribution and evaluation-target shift. The results identify delegation history as useful monitoring evidence while also exposing the limits of fixed predicates and controlled training data.

### 12. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-11T15:17:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.18668
- Summary: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

### 13. Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-02T18:52:12+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.04330
- Summary: Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. StageCraft iteratively reconstructs a task-relevant articulated 3D scene from RGB views, estimated depth, object masks, camera calibration, and robot state, and uses it as a resettable sandbox. After a failed rehearsal, the agent inspects the failure and revises the action or scene before replanning. Before sending a trajectory to the robot, StageCraft reviews it against task-specific criteria, verifies that the source observation is current, and checks velocity limits. Observations from guarded execution inform the next scene update. Rehearsal and execution evidence guides the retention and refinement of reusable scene assets, articulated models, and skills for recurring tasks. Using depth estimated from RGB by Depth Anything 3, StageCraft succeeds on 21 of 46 benchmark instances (45.65%) across 34 task families and achieves an instance-averaged native terminal score of 54.02/100. Rehearsal accounts for 61.6% of all recorded control steps. Compared with Agent-as-Policy on shared successes, StageCraft uses 55.7% fewer arm-movement commands and 12.0% fewer native steps on memory tasks. Code is available at https://github.com/yy-yi/StageCraft

### 14. DC-Bench: Does Agent Memory Keep What Decisions Depend On?
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-01T10:42:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.01503
- Summary: LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.

### 15. ReasModel: An Asynchronous Multi-Agent System for End-to-End Mathematical Modeling
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-26T05:25:01+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.35569
  - Alt: https://arxiv.org/abs/2611.20671
- Summary: Mathematical modeling requires the integration of domain knowledge, mathematical reasoning, data analysis, executable computation, and scientific communication into a coherent solution. We present ReasModel, an end-to-end agent that coordinates specialized modeler, coder, and writer roles through asynchronous multi-type scheduling. Its 3-layer communication and grounding mechanism combines coordinator-mediated information forwarding, indexed per-agent workspaces, and artifact metadata to preserve modeling decisions and computational evidence throughout the workflow. We further introduce MathModeling-Bench, a Chinese-language, report-native benchmark comprising 46 authentic CUMCM problems, their original statements and contest-provided data and supporting files, where supplied, and 282 weighted problem-specific requirements. The benchmark evaluates complete reports in terms of problem-specific fulfillment, general modeling quality, and visual quality. ReasModel outperforms the evaluated base-model and existing-agent baselines on both our newly constructed MathModeling-Bench and the public MM-Bench, gaining 18.25 points over the strongest baseline on MathModeling-Bench. On MM-Bench, it also reduces output-token consumption by 23.7% and runtime by 32.6% compared with the existing LLM-MM-Agent under the same backbone.

### 16. One Ocean, Many Tasks: A Data-Grounded Simulation Suite and Benchmark for Marine Robotics
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-25T18:58:56+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.34925
- Summary: Simulation is essential for marine robotics, yet existing platforms often trade off between visually realistic worlds, high-throughput experimentation, and ocean-condition realism grounded in real data. We present OneOcean, a data-grounded simulation suite and benchmark built around a unified spatiotemporal ocean-environment product that harmonizes bathymetry with data-driven currents and tides, with optional pollution fields for cleanup-related evaluation. On top of this environment representation, OneOcean defines a task ladder spanning navigation and station-keeping under currents, waypoint and route following, depth-profile tracking, area scanning, pipeline inspection, and multi-agent coordination, including formation transit, fish protection and patrol (herding), and surface pollution localization, containment, and cleanup. The suite supports multi-agent settings with 2-10 vehicles. Our simulator supports three to six Degrees of Freedom (DoF) and produces standardized metrics and reproducible run manifests, enabling consistent aggregation across tasks, difficulties, and scaling settings. Experiments across dataset variants and scenes systematically stress planning and control under data-grounded disturbances and reveal trade-offs among heuristic baselines, Behavior Cloning (BC), and a Large Language Model (LLM)-based planner.

### 17. RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-25T16:39:10+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.34675
- Summary: Robots should adapt to unfamiliar environments and acquire new skills through interaction, then execute those skills efficiently with practice. Vision-language-action policies provide efficient control, but often need additional human demonstrations to handle unfamiliar settings; reasoning agents can discover solutions using broad prior knowledge and robot-control APIs, but repeated deliberation and repair are costly. Inspired by human learning through reasoning and practice, we propose RoboEvo$^2$, a framework for recursive harness-policy co-evolution. In Policy-to-Harness (P2H) evolution, policy failures guide a coding agent to search complementary Code, Code+ICL, and Code+Policy routes, consolidating verified solutions into reusable skills, routing strategies, and experience memory. In Harness-to-Policy (H2P) evolution, verified trajectories provide supervised training, while Counterfactual Preference Distillation (CPD) teaches the policy to favor successful corrections over failures from the same starting state. The improved policy provides stronger motor skills for subsequent search, while its remaining failures redirect harness evolution, closing the reciprocal loop. Through recursive co-evolution without additional human demonstrations, RoboEvo$^2$ improves standalone success from 11.0% to 84.1% and hybrid success from 30.4% to 90.5% on LIBERO-PRO, with similar gains and reduced agentic costs on RoboTwin C2R. Further experiments demonstrate autonomous task acquisition, cross-embodiment harness transfer, and 95.0% hybrid success on the Unitree G1-D. Our models and code will be publicly released.

### 18. Digital Twins for Multi-Agent Systems: When to Trust, What to Change
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-21T03:09:42+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.28517
- Summary: Digital twins of agent networks need to flag unreliable forecasts and help users choose interventions. Both decisions depend on what happens over several steps: an error can spread through the network, and an edit whose trajectory is easy to predict may still yield a poor collective outcome. We ask when information about error propagation improves failure detection and whether a learned twin can select effective network edits despite imperfect forecasts. We propose Propagation-Aware Validation for Networked Digital Twins (PAV-Twin). Its monitor combines Jacobian-based propagation features with recent errors and ensemble disagreement to estimate the risk that a forecast exceeds an error threshold. Its planner simulates each candidate edit and ranks the edits by their predicted collective outcomes. In simulations, the monitor gained 0.13 in area under the precision-recall curve on larger oscillator networks with familiar topologies and 0.09 on larger networks with held-out topologies, relative to a graph baseline without propagation features. Gains were small in contractive consensus. Giving the graph baseline the same features narrowed the gap. In a separate planning study, ensemble simulation recovered about 99% of the possible improvement over random intervention selection in oscillators and nearly all of it in consensus. With a simplified oscillator twin, selecting by predicted outcome also gave lower regret than selecting by trajectory fidelity. These results show when propagation features help flag unreliable forecasts and why the quality of intervention choices should be measured directly.

### 19. Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-20T14:55:07+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2611.27689
- Summary: Vision-language model (VLM)-based agents offer a promising approach to robotic manipulation, yet remain limited by inadequate memory organization, uncertain failure attribution, and limited reuse of execution experience. We propose Embodied-Harness, a dual-agent framework that improves manipulation by refining the execution harness without updating model parameters. The Actor interacts with the environment through a robot-control interface, while the Reflector converts execution evidence into reusable operational guidance. Hierarchical Memory Architecture maintains short-term execution context and long-term experiential knowledge to support execution and reflection. Evidence-based Experience Reflection grounds failure diagnosis in observed interactions, while Recursive Harness Self-Improvement refines operational guidance across successive attempts. Experiments on RoboTwin 2.0, RoboSPA, and RMBench demonstrate the effectiveness of Embodied-Harness in generalization under environmental variations, spatial reasoning, long-horizon planning, and memory-dependent manipulation. Our method achieves success rates of 82.4%, 76.7%, and 94.4% on the three benchmarks, respectively. Real-world evaluation further yields an average success rate of 96.7% across three manipulation tasks. These results highlight the potential of Embodied-Harness to improve robotic manipulation through experience-driven harness self-improvement.

### 20. NeuroImgAgent: a multi-agent platform for cross-species fMRI analysis with evidence-gated quality control
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-19T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.11.19.767770
- Summary: Cross-species functional MRI analysis requires coordinating specialized workflows and assessing intermediate outputs. We present NeuroImgAgent, a multi-agent platform driven by large language models that translates natural-language requests into workflows for humans, macaques, rats and mice. Quantitative checks and vision-language model assessments determine whether processing continues, enters bounded recovery or stops. Across 268 paired cases, preprocessing metrics were broadly comparable to those of fMRIPrep, AFNI and RABIES. With GPT-5.5, NeuroImgAgent corrected 111 of 120 induced orientation errors and passed all 52 intent-recognition and planning tasks, 8 of 9 recovery tasks and 11 of 14 tool-construction tasks on NeuroAgentBench. In 120 paired challenge cases, the full configuration increased usability from 76.7% to 92.5%, as assessed by blinded experts, and reduced unusable outputs delivered without warning from 18.3% to 4.2% of cases relative to quality-control ablation.

### 21. Heave-Ho: Decentralized Long-Horizon Multi-Humanoid Collaboration
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T06:21:03+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2611.22275
- Summary: Collaboration promises to extend humanoid capabilities beyond what individual robots can achieve. However, realizing this potential requires coordinated whole-body interactions, coherent long-horizon planning, and precise synchronization across robots. We introduce Heave-Ho, a decentralized framework for long-horizon collaborative multi-humanoid loco-manipulation. At the low level, we develop a multi-agent post-training framework that adapts a humanoid foundation tracking model to physically coupled interactions between humanoids, enabling coordinated decentralized control from local observations alone. At the high level, we train a vision-language planner and design a speech-based leader-follower coordination mechanism to synchronize decentralized execution without network communication. Trained with two identical humanoids, our system scales to teams of up to ten robots and generalizes to heterogeneous teams without retraining. To benchmark these capabilities, we introduce HH-Bench, comprising 12 tasks involving teams of 2 to 10 humanoids, including heterogeneous teams. Systematic evaluations show that Heave-Ho consistently outperforms baseline methods, while real-world experiments demonstrate robust decentralized collaboration across challenging tasks.

### 22. Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T05:47:01+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.22245
- Summary: Multi-agent delegation lets LLM systems distribute evidence collection across workers with separate contexts. This creates a consistency challenge: facts retrieved by workers may be missing from the evidence available to the lead for a joint conclusion. We introduce a benchmark and evidence-flow profiler for studying multi-agent memory inconsistency through controlled factual conflicts in Harvey LAB document-review tasks. Pooled across three models with comparable generation spending, requiring delegation increases retrieval of both conflicting claims from 50.2% to 68.7% relative to single-agent execution, yet conflict detection falls from 16.2% to 13.2%. Within this setting, workers report both claims for only 35.2% of retrieved pairs, and pooled matched comparisons show higher detection than single-agent execution when one worker reads both claims but lower detection when the claims are split across workers. Worker-to-lead handoffs are a central target for improving conflict detection in multi-agent LLMs.

### 23. EvoDisco: Strategy Discovery for Evolving Agent Memory
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-17T02:37:56+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2611.22102
- Summary: Large language model agents accumulate experience in memory, and how that memory evolves during interaction is as important as what it stores. Recent methods update memory online, yet both the operators that transform memory and the rules that select them remain fixed by design. We propose EvoDisco, which formulates agent memory evolution as evolutionary strategy discovery: the agent must discover which operator to apply, when to apply it, and how to instantiate it, rather than rewriting memory under a static operator schedule. A learnable policy conditions on the current memory state and recent task history, then selects and instantiates one of four semantic operators---Abstract, Refine, Bridge, and Reframe---which respectively compress related memories, decompose overloaded entries, connect weakly linked experiences, and reorganize retrieved reasoning chains. The policy is updated with a bi-level fitness. An inner signal scores each transformation using a retrieval-quality improvement regularized by memory complexity. An outer signal scores strategic efficacy over a window of past decisions, combining historical operator-utility regret, utility-prediction error, and selection diversity. Under a one-pass online plus frozen-transfer protocol on ALFWorld, WebShop, and LifelongAgentBench (OS and DB), EvoDisco improves over strong memory baselines including MemP and MemRL. The largest gains are on ALFWorld ($+8.8$ online / $+12.9$ frozen-transfer points over MemP; $+16.4$ / $+17.9$ over MemRL). Ablations attribute these gains to both fitness levels and the operator library.

### 24. From AI-Enabled Remote Patient Monitoring Toward Agentic Robotics: Embodiment, Governance, and Care Integration
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-13T17:59:40+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics, AI decision delegation / AI agents
- URL: https://arxiv.org/abs/2611.18484
- Summary: AI-enabled remote patient monitoring is evolving beyond passive data collection toward agentic AI systems that interpret patient states, coordinate care, and initiate action across domestic and clinical settings. This structured scoping review finds that mature agentic care has not yet emerged: Most systems remain human led, while stronger decision-action coupling and embodied AI remain largely confined to prototypes and pilots. Healthcare robotics makes the transition from monitoring to action especially visible by translating AI-generated recommendations and decisions into speech, movement, prompting, physical assistance, escalation, and care coordination, making embodiment, clinical integration, human oversight, and governance fundamental design requirements. Further progress requires safe and interoperable care architectures in which intelligent components operate through clinically validated and accountable workflows. We propose agentic robotics as a future direction for supervised systems embedded in the care ecosystem, connecting AI agents and robots with clinicians, caregivers, and patients through auditable workflows that can be interrupted and remain subject to human oversight and explicit AI governance.

### 25. Ask HN: Is leasing Apple Studio M5 Ultra 256GB RAM the best AI subscription?
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-24T15:58:39+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://news.ycombinator.com/item?id=51039208
- Summary: Forgive my Grug-brained question here but I&#x27;ve been stuck on this the last few days so I&#x27;m hoping someone will talk me out of making a foolish spending decision.<p>The setup in the title costs $10,799.00 or you can lease it for $224.16 a month for 36 months. At the end of the lease you can buy the hardware by paying the purchase price + sales tax - lease payments. So effectively it&#x27;s 36 month 0% financing.<p>Recently there&#x27;s been a trend of companies (eg. Mount Thor) setting up Apple Silicon cloud infra for agentic tasks. If this trend continues alongside the chip shortages it&#x27;s likely that these high power machines will depreciate in value at a much slower rate.<p>The setup is capable of running 4-7 1M context Muse Spark Glimmer models concurrently, so comfortably powering a swarm of agents. It also has enough processing and memory for fine tuning experimentation with smaller models. I get that it&#x27;s not frontier intelligence but the models its capable of running will only get more powerful over the 3 years.<p>So for $224.16 a month I get plenty of compute for open weight tokenmaxxing, enough power to fine tune some of the models to my own tasks, and at the end of 36 months I can spend ~$3000 more to own the hardware. Then I&#x27;m free to resell it if I want to further reduce my effective monthly costs. What am I missing? Please talk me out of getting this lease!

### 26. Decomposing the Residue of Deletion Requests in Agent Memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-24T14:47:52+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.41075
- Summary: Assistants built on large language model agents keep a long-term memory of what users tell them and keep rewriting it into summaries, entity indexes and inferred conclusions. When a user asks the assistant to delete an entry, the request is honoured only if the deleted fact can no longer be recovered from what the memory retains. Recent audits show that it often can, both from items derived from the deleted entry and from retained entries that support the same fact. Whether this residue calls for more complete dependency tracking or for a broader deletion scope is a decision every memory system has to make. Yet existing audits measure recovery on stores in which the support for the deleted fact is fixed by the data, so it remains unclear how much of the residue a complete cascade over the dependencies can remove. In this work, we present Remnant, a controlled audit that sets the independent support of each deleted fact by design, applies deletion policies that differ only in which items they touch, and compares recovery with the full and the empty store, which splits the residue into copy, lineage and inferential residue. On 200 fictional users with one 27B open-weight model, a complete cascade removes every copy, and without independent support the deleted value is never recovered. With a single retained entry that names a well-known landmark, which almost identifies the city by design, the deleted city is still recovered in 98.5% of requests by a reader told to give its best guess. Recomputed summaries sometimes write the city back, and an LLM audit that asks one yes-or-no question per retained item does not lower city recovery. Our findings also provide insights into deletion semantics for agent memory beyond dependency tracking, and code, full implementation and results will be released.

### 27. Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-24T07:16:44+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.40465
- Summary: Memory benchmarks for LLM agents test whether an assistant can remember what a user said, but rarely whether it may, and for how long. This authorization is personal and changes over time: users stop categories, delete facts and narrow consent, and time-limited memories expire. We introduce Auth2State (60 synthetic personas, 491 facts, 72 lifecycle events), which derives for every fact and day the memory state each user's evolving authorization permits, and audits the model's decisions, the memory store and later answers against it. To locate where authorization is lost, we hold the model fixed and vary the write path: explicit decisions, the same decisions replayed through a memory system's API, or the system's default ingestion. Across nine models, three findings emerge. Models follow authorizations they are given but struggle to infer and sustain them, and make divergent default choices without user-specific evidence. Correct decisions do not guarantee compliant states: replay reproduces the explicit decisions almost exactly, yet default ingestion leaves Mem0 stores 37-57 points less privacy-compliant for every model, whatever its adherence, and the gap persists when the simulated-default facts are excluded (27-63 points); privacy instructions and deletion capability narrow it, at a cost in authorized retention. Lifecycle failures cascade: expired memories escape later deletion requests while remaining readable by id. Auth2State extends memory evaluation from what agents can remember to what they are allowed to keep.

### 28. Are Multiple AI Agents Smarter than One? Benchmarking Multi-Agent Systems in Theoretical Physics and Mathematics
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T23:25:11+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.38051
- Summary: Multi-agent systems (MAS), which combine large language model (LLM) agents in roles such as solver and critic, are a popular way to make LLMs more capable in science research, but whether they outperform a single reasoning model, and at what cost, is an open question. We introduce MAS-Babel, an open-source library of common multi-agent architectures, and use it to compare MAS with single models on benchmarks of theoretical physics (quantum field theory, high-energy physics and cosmology) and competition-level mathematics. We generally find that MAS can outperform single models in many scenarios, but at a significant cost. We also identify an MAS architecture, the agreement cascade, which achieves performance comparable to the best tested single model at 33-61% of its cost. Finally, a meta-analysis is performed to determine when and how MAS make mistakes.

### 29. Multimodal Context Understanding for Safe and Adaptive Autonomous Decision-Making
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T20:26:46+00:00
- Primary source: arxiv
- Focus/tech: AI decision delegation / AI decision delegation
- URL: https://arxiv.org/abs/2612.37891
- Summary: We propose a multimodal context-aware extension of proximal policy optimization (PPO) for autonomous systems operating under uncertainty. The framework augments the state representation by integrating physical variables with inferred human cognitive-affective context from multimodal signals, enabling adaptive, context-sensitive decision-making. By embedding risk sensitivity directly into the policy and value functions, the method enables uncertainty-aware optimization of safety, comfort, and efficiency via context-conditioned reward shaping. An advantage function over the augmented state space ensures stable policy improvement under context-dependent dynamics. We evaluate the approach in a longitudinal autonomous driving car-following scenario with varying traffic conditions and latent human states. Compared to PID, vanilla PPO, and a hybrid risk-governed controller, the proposed method achieves improved safety and robustness under dynamic conditions, while maintaining the comfort and stability of policy-gradient methods. The results demonstrate the value of multimodal context integration for safe, adaptive autonomous decision-making.

### 30. BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-22T03:38:35+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.36217
- Summary: AI coworkers in a team's chat channels need one shared memory for many people over many months. The hard problem for that memory is conflict, not recall. A new fact on one topic can silently invalidate an older judgment on another, and two people can disagree. We present BeliefGraph, a memory layer that detects such cross-topic conflicts when a fact is written, independent of any query, and settles them under a contract, a rule file that each team writes. For one person the newest statement wins. Across people, both statements stay until a person decides, or a named owner of the topic wins. A language-model agent compares each new fact with facts on linked wiki pages, and deterministic code retires the losing fact and records the decision. On a corporate-finance benchmark with planted cross-topic conflicts, we score detection, resolution, serving, and answering separately, so a correct answer cannot hide an unrepaired memory. In the single-person setting, BeliefGraph detects 30 of 30 planted conflicts on the development set, durably repairs 27 of 30, and serves the corrected value without the outdated one in 26 of 30. On the comparison set it answers 28 of 30 contested questions correctly (93.3%) and recalls 89 of 90 ordinary facts (98.9%). The four compared memory systems either leave both values active or lose ordinary recall. BeliefGraph scores 164 of 199 (82%) on a public long-conversation benchmark. On a second benchmark of 20 two-person conflicts, it answers 20 of 20 questions correctly when a person decides and 19 of 20 when the topic owner decides, and it retires no fact without a recorded decision.
