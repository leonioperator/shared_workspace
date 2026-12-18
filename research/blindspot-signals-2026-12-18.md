# Blindspot Signals Report - 2026-12-18

- Source export: `/opt/apps/haier/exports/evolution_signals_20261218_021028.json`
- Total signals in export: 5000
- Agent-relevant raw signals: 558
- Deduped/weighted signal clusters: 521
- Novel vs previous reports: 10
- Filter: `focus_area` or `technology_type` contains `AI agents` or `AI decision delegation`
- Deduping: same-event headlines across multiple sources are clustered once; source coverage boosts weighted score.

## New Signals Since Previous Reports

### 1. Weight-Space Programming Diagnoses Hidden Shortcuts in Biological Sequence Models but Neither Rescues Pretrained Generalization nor Compiles Complex Recognition
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.10.772379
- Summary: Weight-Space Programming (WSP) is the emerging concept of treating neural network parameters as a readable, editable, and writable program rather than an opaque byproduct of optimization. Although WSP as a concept does not rule out gradients, initial gradient-free demonstrations using reasoning agents have reported striking successes on low-dimensional games, control policies, and small language models. Whether weight-space operations transfer to complex biological sequence modeling remains largely unexplored. Here, we systematically evaluate three weight-space paradigms (strict-blind reading, audit-guided spectral editing, and biophysics compiled 1D priors) on the canonical immunoinformatics challenge of T-cell receptor-peptide-MHC (TCR-pMHC) binding prediction, where published models perform well on familiar viral epitopes yet collapse near random chance on unseen antigens. Our experiments reveal a sharp operational boundary. First, weight-space reading is highly effective for model diagnosis: under strict blindness (zero model names, biological labels, or test scores), isolated LLM auditors achieved 7 out of 7 author-adjudicated blind diagnoses of dominant failure mechanisms across published pretrained models with 0 deterministic verification errors (tolerance [&le;] 10e-3) and uncovered previously unreported structural flaws in 5 of 7 checkpoints, including 10 near-duplicate twin fold pairs in NetTCR-2.2 (with one bit-identical pair, t.0.v.3 == t.3.v.1) whose deduplication halves inference cost while preserving ensemble epistemic spread at statistically indistinguishable unseen-epitope accuracy (observed shift +0.0088 macro pAUC0.1, 0.52036 to 0.52915). Second, audit-guided, gradient-free spectral editing fails to improve pretrained generalization: split-hygienic low-rank surgical patching on Locked-14 IMMREP23 produced no statistically significant unseen-epitope gains across all 6 epitope-conditioned models (5 with rank-shifting edits; all p [&ge;] 0.26, with …

### 2. MetaLM: A Specialized Large Language Model and Agentic System for Generating and Executing Metagenomic Pipelines
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.15.774124
- Summary: Background: Metagenomic analysis requires specialized knowledge to select tools, configure parameters, coordinate computational workflows, and interpret biological results. Large language model agents offer a means of translating natural-language research objectives into executable analyses. We investigated whether metagenomics-specific instruction tuning can support this process when combined with structured execution and validation. Results: We developed MetaGen-Inst, a curated dataset of 45,156 instruction-response records and used it to create MetaLM, an 8-billion-parameter language model adapted from Apertus. Using MetaLM as the reasoning engine, we developed MetaLM-Agent, a framework integrating workflow planning, tool use, output inspection, iterative error correction, and reproducible cohort-scale execution. On an independent 240-question metagenomics benchmark, MetaLM achieved a ROUGE-L score of 0.2398 and a BERTScore of 0.8690, compared with 0.1291 and 0.8246 for untuned Apertus. Multi-judge evaluation yielded an average score of 3.57/5, exceeding the evaluated general-purpose 8-billion-parameter baselines. We assessed end-to-end performance through independent reanalysis of three published studies. Across five gut-metagenome cohorts comprising 184 samples, MetaLMAgent recovered the reported direction and significance classification of case-control resistome associations. In genome-resolved analyses of five anammox enrichment cultures, three independent runs each recovered all 14 published metagenome-assembled genomes at 99% average nucleotide identity and reproduced the published abundance ranking and key nitrogen-metabolism gene patterns. In long-read analyses of 50 stool libraries from 25 individuals, three independent runs each recovered all 12 reported resistance-gene variants, with genomic localization matching the published assignments for 11 variants. Exploratory comparisons across nine model-prompt configurations held the agent framework constant …

### 3. Business automation startup Solid raises $6M for autonomous AI agents - SiliconANGLE
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-17T12:00:00+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMiqAFBVV95cUxOMGVFNEpfQXVneW9qanpVRDVBdVBFR1UzdnFRTHZ6M0ptNU9DWjVORVpYSWgzZ1JCQ1dqcDdIMGZlSDB3V3lFX1Z2Q1BxWXlUazhzRXR2Nm1haHJTME1PSlcwMkJyaENKTk5sSWlpaHRVTHF5TXlYRUw2YUY0ZGs4bnF2SVAxcjFhTGY1YWktdm9TSVQzRzlGVF9MeWRsOFVVVFpXNUJZQ0o?oc=5
- Summary: Business automation startup Solid raises $6M for autonomous AI agents&nbsp;&nbsp;SiliconANGLE

### 4. Enabling AI-Driven Scientific Reasoning Through Connected Experimental Data
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.16.772987
- Summary: Scientific discovery increasingly depends on connecting experimental measurements to enable integrated analysis, scientific reasoning, and subsequent investigations. However, despite the growing volume and diversity of facility-generated data, fragmentation across acquisition systems, metadata records, and analysis workflows limit their collective use. Here, we introduce a facility-level framework that transforms disconnected experimental measurements into a traceable, computationally accessible resource for artificial intelligence (AI)-assisted scientific analysis. The framework integrates QR-based sample tracking, automated workflow orchestration, and literature-grounded agentic AI. An in-house QR tracking system preserves physical sample identity, while Apache Airflow, hosted on a cloud-based virtual machine, automatically orchestrates data transfer, standardization, DataFed registration, and downstream machine-learning (ML) analysis as new data become available. Model Context Protocol (MCP) tools provide a locally hosted Gemma:12b large language model (LLM) agent with access to experimental records and executable analysis functions, while retrieval-augmented generation (RAG) supplies supporting scientific literature. This infrastructure enables the agent to retrieve continuously acquired experimental data, select and execute appropriate quantitative analyses, and answer dataset-specific scientific questions based on the resulting evidence. In a demonstration involving interrogation of atomic force microscopy (AFM) and cryogenic electron microscopy (cryo-EM) heterogenous datasets, the agent recognized the incompatibility of raw measurements arising from different imaging principles and proposed morphological descriptors as candidates for subsequent cross-modal analysis. This demonstrated the agent's ability to identify a scientifically plausible analysis strategy without performing multimodal fusion. Literature grounding was evaluated through LLM-based, human, …

### 5. Workflow Design Limits LLM Agent Performance in Cancer Single-Cell RNA Sequencing Annotation
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.14.773953
- Summary: Large language models (LLMs) show promise for automated single-cell RNA sequencing annotation, but their performance in cancer datasets and dependence on upstream computational workflows remain poorly characterised. We benchmarked five LLM agents across 73 datasets spanning 14 tumour types, evaluating end-to-end agents that perform their own clustering (BioMaster, Biomni) alongside cluster-conditioned agents that require pre-computed partitions (CASSIA, CellTypeAgent, mLLMCelltype). Under autonomous or standardised naive-clustering conditions, mean annotation accuracy ranged from 0.275 (BioMaster) to 0.514 (Biomni). Inspecting how the end-to-end agents approached clustering revealed that both performed clustering in a single pass, with no inspection or parameter-adjustment step, in contrast to the iterative inspect-and-refine loop that expert bioinformaticians use. To assess the contribution of clustering quality, we repeated the evaluation using ground-truth-derived cell partitions. This improved performance substantially, with positive paired gain in 61 of 73 datasets. Biomni improved from 0.514 to 0.652, while CellTypeAgent showed the largest absolute gain, from 0.288 to 0.555. These findings demonstrate that upstream clustering quality substantially constrains the performance of LLM-based annotation systems. Improving agent workflows to support iterative clustering assessment and refinement may therefore be as important as improving the underlying language models for reliable automated cancer cell annotation.

### 6. Beyond Compliance: Norm Internalisation in Multi-Agent Systems
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-11T18:59:07+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.19031
  - Alt: https://arxiv.org/abs/2611.29107
- Summary: Social norms in multi-agent systems specify expected behaviours, and sanctions promote compliance with them. However, compliance under enforcement does not imply internalisation. A norm is internalised when agents continue to follow it after enforcement stops. We ask whether, and under what sanctioning regimes, learning agents can internalise a norm. We compare centralised individual sanctions, centralised group sanctions, decentralised peer sanctions, and their hybrids. Hybrid enforcement improves compliance when central monitoring is limited. However, when agents continue learning without sanctions, no regime sustains its enforcement-phase compliance. To close this internalisation gap, we introduce a self-sanction critic that learns the sanctions associated with an agent's actions and applies the predicted cost internally once external enforcement is withdrawn. The critic internalised the norm under individual, peer and hybrid sanctions.

### 7. Google Workspace will force outside AI agents onto its MCP servers on Feb 1,2027
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-17T22:12:06+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://opentools.ai/news/google-workspace-mcp-requirement-february-2027-ai-agents-gmail-drive-30-day-rule-guide
- Summary: No summary.

### 8. HSBC prevents AI agents from accessing customer accounts - The Guardian
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-17T18:31:00+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMiqAFBVV95cUxQWWxxd2RvLVZINjZsZ1MwUjZyeldyVzVOa25Fem1LUGxIVlpuOUF4ZzhsSlktWWtGZHpMaXhZTHRfdXVra0NGZ25SYllSUF91RVUxREN5cUJzNjY5UE12S3RSYnRURVI0ZERFSWR0WTEwSmRaUG1LdU1GQl9STWJockNBZUVmeUN4Z3FJSGFtOF9HZVphaUNkMFdZRjNGVnhqMEJjUkJUTDQ?oc=5
- Summary: HSBC prevents AI agents from accessing customer accounts&nbsp;&nbsp;The Guardian

### 9. Apple just gave everyone a way to block rogue AI agents. Here’s how to use it - Fast Company
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-16T10:05:13+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMivgFBVV95cUxQVjRoVzQyMk5iNHJaT3RIVVRVZFpiLW5LMHVKby1FZ1NWZG1QY1Z5aWVIV2NKdWFiTTNtcUF4UmJzVW1od3BPOEQ3TFdLbmFhMkxtZmZnVFhQR1ZIeWFGck9VX3dXZjZhNHlzN3hpU0FTMVdORm8zY3JLbW5BQklGRGtGVlhKZUEwam1rUklYakJCLTJ2bVZiSGx1MjFkVHhielN6QXJfaDdpazQzYnVubXREbjNFcjV2YVA4ZzlB?oc=5
- Summary: Apple just gave everyone a way to block rogue AI agents. Here’s how to use it&nbsp;&nbsp;Fast Company

### 10. Ateve
- Weighted score: 0.00
- Deep score: 0
- Date: 2026-12-15T14:12:03+00:00
- Primary source: product_hunt
- Focus/tech: AI agents / AI agents
- URL: https://www.producthunt.com/products/ateve
- Summary: <p> Search built for AI Agents for a fraction of the cost of Exa </p> <p> <a href="https://www.producthunt.com/products/ateve?utm_campaign=producthunt-atom-posts-feed&amp;utm_medium=rss-feed&amp;utm_source=producthunt-atom-posts-feed">Discussion</a> | <a href="https://www.producthunt.com/r/p/1363308?app_id=339">Link</a> </p>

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

### 25. On Private Knowledge Retrieval and Private Inference for secure multi-agent systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-10T07:43:02+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2611.13696
- Summary: Multi-agent systems provide a convenient framework for the massive deployment of agents based on Large Language Models (LLMs). It provides a sound framework where agents can interact with existing software to perform actions in an autonomous way. Agentic AI is the new term to denote these AI-based autonomous systems. In real multi-agent systems, agents need to deal with malicious agents some of which can exploit security vulnerabilities to do harm. A memory poisoning attack is an example of exploiting a vulnerability to modify agents knowledge and, thus, affect its behavior. In an agent, there are different types of memory systems (semantic, episodic, and short-term) which have their own characteristics and for which different memory poisoning attacks may be developed. In this paper we focus on semantic memory, we discuss its attack, and mitigation strategies. We introduce private knowledge retrieval and private inference. We propose a signature system in the knowledge base to prevent from undesired manipulation. This should avoid memory poisoning attacks by introducing security by design in the construction of the semantic memory. In our architecture, an agent contains a local Prolog-like inference system (i.e., using Horn clauses to represent knowledge) which accesses an external knowledge base to get the required knowledge. This externally signed knowledge base is accessed privately. We provide different implementations in Python using different privacy levels including k-anonymity and information-theoretical privacy (IT-PIR).

### 26. A Common Recognition Architecture Across Memory Scales
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-11-09T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / neural interfaces
- URL: https://www.biorxiv.org/content/10.64898/2026.11.04.764437
- Summary: Recognition decisions occur across memory episodes that vary vastly in scale, from compact single-item episodes to extended experiences involving hundreds of items. To test how memory scale shapes the neural mechanisms underlying old/new judgments, we recorded EEG while participants performed a recognition memory task across set sizes ranging from 1 to 128 items (spanning 2 to 256 recognition judgments). Classic electrophysiological signatures of recognition, including frontal and parietal old/new effects, persisted continuously across set sizes. Furthermore, multivariate neural classifiers trained on small memory scales generalized robustly across set sizes. Rather than revealing distinct neural formats, increasing memory scale produced systematic, continuous shifts in the timing and strength of a shared recognition response: signals emerged progressively later and weaker at larger memory scales. Temporal-alignment and cross-correlation analyses demonstrated that responses across scales followed a common waveform trajectory, with timing shifts propagating into motor response preparation. Finally, individual difference analyses revealed that this common recognition format exhibits scale-dependent behavioral relevance, tracking working-memory capacity at smaller scales and long-term memory performance at larger scales. Together, these findings demonstrate that recognition signals share a common neural format across scale while changing dynamically in timing, strength, and behavioral relevance, providing evidence for convergence onto a shared recognition architecture.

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

### 29. Weight-Space Programming Diagnoses Hidden Shortcuts in Biological Sequence Models but Neither Rescues Pretrained Generalization nor Compiles Complex Recognition
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.10.772379
- Summary: Weight-Space Programming (WSP) is the emerging concept of treating neural network parameters as a readable, editable, and writable program rather than an opaque byproduct of optimization. Although WSP as a concept does not rule out gradients, initial gradient-free demonstrations using reasoning agents have reported striking successes on low-dimensional games, control policies, and small language models. Whether weight-space operations transfer to complex biological sequence modeling remains largely unexplored. Here, we systematically evaluate three weight-space paradigms (strict-blind reading, audit-guided spectral editing, and biophysics compiled 1D priors) on the canonical immunoinformatics challenge of T-cell receptor-peptide-MHC (TCR-pMHC) binding prediction, where published models perform well on familiar viral epitopes yet collapse near random chance on unseen antigens. Our experiments reveal a sharp operational boundary. First, weight-space reading is highly effective for model diagnosis: under strict blindness (zero model names, biological labels, or test scores), isolated LLM auditors achieved 7 out of 7 author-adjudicated blind diagnoses of dominant failure mechanisms across published pretrained models with 0 deterministic verification errors (tolerance [&le;] 10e-3) and uncovered previously unreported structural flaws in 5 of 7 checkpoints, including 10 near-duplicate twin fold pairs in NetTCR-2.2 (with one bit-identical pair, t.0.v.3 == t.3.v.1) whose deduplication halves inference cost while preserving ensemble epistemic spread at statistically indistinguishable unseen-epitope accuracy (observed shift +0.0088 macro pAUC0.1, 0.52036 to 0.52915). Second, audit-guided, gradient-free spectral editing fails to improve pretrained generalization: split-hygienic low-rank surgical patching on Locked-14 IMMREP23 produced no statistically significant unseen-epitope gains across all 6 epitope-conditioned models (5 with rank-shifting edits; all p [&ge;] 0.26, with …

### 30. MetaLM: A Specialized Large Language Model and Agentic System for Generating and Executing Metagenomic Pipelines
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-16T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.15.774124
- Summary: Background: Metagenomic analysis requires specialized knowledge to select tools, configure parameters, coordinate computational workflows, and interpret biological results. Large language model agents offer a means of translating natural-language research objectives into executable analyses. We investigated whether metagenomics-specific instruction tuning can support this process when combined with structured execution and validation. Results: We developed MetaGen-Inst, a curated dataset of 45,156 instruction-response records and used it to create MetaLM, an 8-billion-parameter language model adapted from Apertus. Using MetaLM as the reasoning engine, we developed MetaLM-Agent, a framework integrating workflow planning, tool use, output inspection, iterative error correction, and reproducible cohort-scale execution. On an independent 240-question metagenomics benchmark, MetaLM achieved a ROUGE-L score of 0.2398 and a BERTScore of 0.8690, compared with 0.1291 and 0.8246 for untuned Apertus. Multi-judge evaluation yielded an average score of 3.57/5, exceeding the evaluated general-purpose 8-billion-parameter baselines. We assessed end-to-end performance through independent reanalysis of three published studies. Across five gut-metagenome cohorts comprising 184 samples, MetaLMAgent recovered the reported direction and significance classification of case-control resistome associations. In genome-resolved analyses of five anammox enrichment cultures, three independent runs each recovered all 14 published metagenome-assembled genomes at 99% average nucleotide identity and reproduced the published abundance ranking and key nitrogen-metabolism gene patterns. In long-read analyses of 50 stool libraries from 25 individuals, three independent runs each recovered all 12 reported resistance-gene variants, with genomic localization matching the published assignments for 11 variants. Exploratory comparisons across nine model-prompt configurations held the agent framework constant …
