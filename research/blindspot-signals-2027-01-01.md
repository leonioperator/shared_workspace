# Blindspot Signals Report - 2027-01-01

- Source export: `/opt/apps/haier/exports/evolution_signals_20270101_021118.json`
- Total signals in export: 5000
- Agent-relevant raw signals: 726
- Deduped/weighted signal clusters: 669
- Novel vs previous reports: 368
- Filter: `focus_area` or `technology_type` contains `AI agents` or `AI decision delegation`
- Deduping: same-event headlines across multiple sources are clustered once; source coverage boosts weighted score.

## New Signals Since Previous Reports

### 1. Recall confidence gates hippocampal valuation during planning
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-31T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.30.777531
- Summary: Planning relies on long-term memory, yet episodic recall can be unreliable. Prior models specify which memories are retrieved, but it remains unclear how the brain decides whether such imperfect memories should guide value computation. Using a novel cued-recall decision task and a metamemory-based reinforcement learning model, we show that recall confidence gates memory access during model-based planning. This access was withdrawn after overconfident recall failures. Participants who reliably calibrated recall confidence and transition beliefs against outcomes relied more on model-based planning. Under stronger memory cues, participants engaged model-based control more flexibly across trials. Hippocampal, but not striatal, valuation supported this memory-dependent flexibility. Ventrolateral prefrontal cortex encoded recall-induced value change and re-routed coupling from hippocampal valuation toward intraparietal incremental learning as recall weakened. Weaker recall engaged parahippocampal-frontopolar coupling for confidence calibration. Our findings identify a neurocomputational mechanism by which metamemory admits episodic memory into valuation or shifts valuation toward incremental learning.

### 2. RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-30T07:28:24+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics, neural interfaces / robotics
- URL: https://arxiv.org/abs/2612.47917
  - Alt: https://arxiv.org/abs/2612.45572
  - Alt: https://arxiv.org/abs/2612.13848
- Summary: Deploying general-purpose service robots in everyday environments requires solving diverse, long-horizon tasks reliably with practical amounts of demonstration data. Monolithic end-to-end policies struggle with long-horizon compounding errors, whereas purely symbolic pipelines lack perceptual and execution adaptability. We present RoGeTA(Robot General Task AI), a hierarchical Real-to-Sim-to-Real agentic AI framework that integrates task data acquisition, physics-based scene virtualization, and physically grounded execution. Rather than relying on a single end-to-end policy for every decision, RoGeTA combines large language and vision-language models (LLMs/VLMs) for high-level recognition, planning, and monitoring with a hybrid primitive skill library integrating conventional robotics (navigation, kinematics, motion planning) and vision-language-action, imitation, and reinforcement learning (VLA/IL/RL) policies, guarded by an agentic physical harness. Three core modules-Task Extraction, Scene Virtualization, and Task Execution-form a closed loop connecting a full-scale daily Living Lab with articulated, domain-randomized digital twins. In simulated mobile manipulation evaluations, hierarchical decomposition substantially outperforms end-to-end visuomotor policies in both reliability and execution efficiency, enabling even compact learned skills to succeed consistently. On a physical mobile bimanual manipulator in the Living Lab, the integrated system achieves over 90% success across table clearing and multi-stage long-horizon recycling and fetch-and-deliver tasks.

### 3. AIGENT: AI Governance Enforcement via Non-Invasive Classification of Machine Learning Workloads
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-30T16:02:44+00:00
- Primary source: arxiv
- Focus/tech: AI decision delegation / AI decision delegation
- URL: https://arxiv.org/abs/2612.48724
- Summary: Recent artificial intelligence regulations increasingly set legal obligations on governance-relevant properties of machine learning workloads. Determining these properties is particularly challenging in cloud and high-performance computing infrastructures, where virtual machines and containers conceal workload semantics from the host. To address this challenge, we propose AIGENT, a non-invasive, operator-side framework that infers workload phase, type, task, model, and combined model-task categories using only host-level telemetry collected outside the virtualisation boundary. By combining feature selection via Extra Trees with temporal modelling using Gaussian Processes, Long Short-Term Memory networks, Transformer networks, and convolution-augmented Transformer (Conformer) networks, we demonstrate that host-visible telemetry contains sufficient information to distinguish these workload properties reliably. Our evaluation shows that the Conformer classifier achieves 99.84% accuracy and 99.83% weighted F1 for coarse-grained type classification (large language model (LLM) vs. non-LLM), 97.62% accuracy for fine-grained model-task classification, and an inference latency of $\approx 1.5$ ms per input sequence. Beyond regulatory verification, classification-aware scheduling reduces aggregate workload execution time by 3.59% compared with the average random-placement baseline on a high-performance cluster testbed. These results demonstrate the feasibility of privacy-preserving, real-time inference of governance-relevant machine learning workload properties, providing a practical foundation for AI governance and workload-aware infrastructure management.

### 4. DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-30T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.47551
- Summary: Searching for a cheaper plan can consume the budget needed to execute it. DECAF coordinates three decisions on a plan graph under one budget. It reserves funds for execution before expanding the graph, prices feasible paths, and requests repairs when progress falls sufficiently short of predictions. On five benchmarks, we compare DECAF with baselines selected under equal tuning budgets. Controllers see only public tasks, observations and their own histories, and we charge every online call. DECAF spends less, with native success gains on four benchmarks and a tie on the fifth. A separate uncapped comparison against fixed-breadth TAPE yields a larger mean accuracy gain of 4.2 points at 0.65 times its token cost. Replaying 100 AppWorld decisions shows why selective repair can help. Replanning raises success by 12 points where DECAF requests it and by only one point where it continues.

### 5. Omni Agents' Last Exam
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-30T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.48994
  - Alt: https://huggingface.co/papers/2612.10511
- Summary: While multimodal foundation models and autonomous agents advance rapidly in joint audio-visual perception and tool execution, their ability to independently complete real-world professional audio-visual workflows remains largely unexplored. Existing benchmarks focus mainly on audio-visual question answering, software tasks without joint audio-visual necessity, or isolated media edits, failing to capture the interdependent decisions and production standards required in practice. To bridge this gap, we introduce Omni Agents' Last Exam (OmniALE), a benchmark of 88 long-horizon professional audio-visual tasks across 8 domains, where both sound and vision are essential to delivering production-ready artifacts. All agents operate in a unified GPU environment with professional media software and 24 local specialist models. Host-side verifiers grade deliverables via integrity checks, project re-rendering, deterministic metrics, and multimodal judging. Across three rounds of 17 frontier model-harness configurations, top-ranked Claude Opus 5.6 averages only 62.34/100; 70.5% of zero scores stem from missing deliverables or failed verification gates, while perception and understanding remain the leading error source.

### 6. Agentic reasoning enables mass spectrometry-guided discovery of metabolic dark matter
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-30T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.28.777087
- Summary: Tandem mass spectrometry (MS/MS) enables high-throughput characterization of metabolites in biological samples, yet the vast majority of acquired spectra remain unannotated, constituting metabolic dark matter. Existing computational tools rarely integrate mechanistic fragmentation analysis with biological context, leaving unknown metabolite elucidation heavily reliant on expert interpretation. Here we present MetroScope, a large language model (LLM)-driven multi-agent framework that orchestrates 25 tools, including eight developed in-house, for MS/MS-based metabolite discovery. Its Annotation Agent combines complementary algorithms to improve molecular formula assignment and structure retrieval. Its MetRO reasoning module iteratively integrates multi-tool predictions, fragmentation analysis, and biochemical context to propose plausible structural hypotheses for unannotated spectra and guide experimental discovery. Applied to genome-guided metabolomics in Streptomyces, MetroScope facilitated the characterization of novel and structurally complex metabolites, including rapalipic acids, a new class of polycarboxylated polyketides. MetroScope links spectral interpretation with biological reasoning to support hypothesis-driven metabolite discovery.

### 7. Making AI Governance Enforceable through Policy-as-Code Runtime Controls for Financial LLMs
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-29T21:55:09+00:00
- Primary source: arxiv
- Focus/tech: AI decision delegation / AI decision delegation
- URL: https://arxiv.org/abs/2612.47399
- Summary: We investigate how responsible-AI principles can be translated into enforceable runtime controls through Policy-as-Code: versioned, executable policies that assess generated claims for groundedness, numerical consistency, uncertainty, and decision boundaries while maintaining auditable enforcement records. Using risk memos generated by three open-weight LLMs from real corporate filings, we compare prompt-only safeguards with runtime enforcement and human-review scenarios. Prompt-based instructions alone provide limited protection against consequential errors, whereas runtime policies substantially reduce severe errors reaching analysts and improve decision-boundary adherence. However, these gains withhold otherwise valid information, revealing a reliability--utility trade-off. Deterministic audit records enable reproducible policy decisions, supporting institutional accountability and oversight. Overall, Policy-as-Code advances responsible-AI governance toward measurable, auditable enforcement, while requiring human judgment and organizational governance.

### 8. Multi-Hop Memory Propagation Attacks in Multi-Agent Systems
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-29T20:05:27+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.47304
  - Alt: https://arxiv.org/abs/2612.17124
- Summary: Multi-agent systems have achieved remarkable success in solving complex tasks by enabling multiple large language model (LLM) agents to collaborate and go beyond the capabilities of a single agent. To support successful collaboration, agents now rely on persistent memory to retain information across interactions. However, using persistent memory across collaborating agents also introduces new attack surfaces that can lead to unsafe outcomes. To demonstrate this vulnerability, we introduce MemProp, a novel single-shot multi-agent memory propagation attack in which an attacker injects a single optimized prompt containing a malicious instruction (payload) that can propagate across cooperating agents to a target agent's memory, bypassing safeguards such as safety monitors that screen information flowing in and out of the system. The payload remains dormant until an attacker-defined trigger activates it without directly interacting with the target agent. To our knowledge, MemProp is the first attack to combine cross-agent memory propagation with a trigger-based payload activation in a multi-agent setting. The prompt generated by MemProp succeeds across distinct multi-agent scenarios, diverse communication topologies, varying propagation distances, and safety monitors/guardrails. Finally, we show that MemProp successfully transfers zero-shot across different multi-agent systems based on various LLMs, establishing memory propagation with a trigger-based payload activation as a practical risk to multi-agent systems.

### 9. Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-17T15:52:42+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / robotics
- URL: https://huggingface.co/papers/2612.28983
- Summary: Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context. We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation. We represent global movement and local manipulation as composable visual action videos and model their coupled consequences with a three-stream diffusion transformer. A three-stage training strategy progressively adapts visual dynamics to general and embodied videos, learns factorized controls through cross-domain multi-task supervision, and models their coupled effects using jointly annotated mobile-manipulation trajectories. Our Agentic Keyframe Memory (AKM) module retrieves earlier views of relevant scenes and objects to guide generation beyond the recent observation window. Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMScore), and leads the official TriWorldBench rankings for tri-view consistency (87.68) and task alignment (87.65). Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings. Its EWMScore of 64.50 surpasses WEM (Wan2.2) by 3.02 points. We will release our training code and model weights.

### 10. Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-16T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics, neural interfaces / robotics
- URL: https://huggingface.co/papers/2612.26079
- Summary: Frontier AI agents now excel in competition math, coding, and static visual reasoning. However, on the simplest physical interactions humans master in early childhood, they still struggle dramatically. Existing benchmarks either test passive perception without manipulation or entangle basic actions with domain knowledge, long-horizon planning, and robot embodiments, leaving basic action abilities largely undiagnosed. Grounded in early-childhood play, we separate Information Use -- recognizing visible properties (L1: Perception) and executing precise movements (L2: Control) -- from Information Acquisition -- uncovering hidden states (L3: Exploration) and inferring reusable rules from feedback (L4: Induction). We operationalize this taxonomy in Toy Challenge, 107 interactive tasks derived from real children's toys under pure visual feedback with zero textual state or reward hints. Evaluating 10 frontier models across 22 reasoning configurations initially looks strong on static cues, yet collapses once active discovery is required: even GPT-6.2 Astra drops from 100.0% on L1 to 60.5% on L4, while six of ten models score below 15% on L4. Moreover, scaling test-time reasoning improves Information Use far more than Information Acquisition, and solved L4 tasks remain fragile across identical repeats. Together, these results pinpoint closing the perception-action loop as the central bottleneck -- frontier agents reason strongly over given scenes, yet still struggle to seek missing evidence, verify physical outcomes, and adapt reliably from feedback.

### 11. Memory Enables Continual Improvement of Biomedical AI Agents
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-15T16:54:03+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.24873
- Summary: Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and have limited ability to reliably accumulate capability from their own experience. This challenge is particularly prominent in biomedical science, where feedback is often missing, noisy or delayed, and where apparently plausible analytical decisions may only be shown to be incorrect through later independent or experimental validation. An agent must therefore decide what to keep from its experience before knowing whether it was correct. Here we introduce Distilled Memory Evolution (DiME), an external memory with which fixed language-model agents continually improve from scientific experience, without model retraining or correct-answer labels. DiME scores each attempt with a language model that never sees the answer and distils well-supported experience into human-readable principles that describe analysis strategies and checks rather than answers. On BioMysteryBench's open-ended bioinformatics problems on real data, DiME raises Claude Opus 5.5 to 85.6%, above the best leaderboard entry, Claude Fable 5.2 (83.7%), and lifts DeepSeek V4.1 Flash from 67.8% to 76.7%. Gains hold on six further benchmarks, and memory transfers between agents. In Crohn's disease, principles learned on practice tasks change how the same agent analyses a published study's unseen data, and blinded experts prefer its interpretations to those made without DiME. Most drug targets it nominates keep their direction of change in an independent cohort of over 3,000 patients. Because the memory is readable and checkable, DiME could help agents accumulate methodology in biomedical and other sciences where confirmation comes late.

### 12. PreMortem: Predicting the Payoff of Agentic Code Changes
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-13T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.21234
- Summary: Autonomous coding and research agents improve programs through iterative experimentation, yet most proposed changes fail to improve the target metric. We investigate whether LLM judges can predict the outcomes of these changes before costly execution. We introduce PREMORTEM, comprising 448 changes proposed, planned, implemented, and evaluated by state-of-the-art agents across 62 tasks in performance engineering, machine learning, and GPU kernel optimization. We evaluate twelve LLM judges under pointwise, pairwise, and listwise protocols, with access to improvement ideas, implementation plans, or code diffs. Given plans, eleven judges perform above chance in pointwise prediction (within-task AUROC: 0.602-0.728). The two strongest outperform the agent's in-loop reviewer (0.609), which sees only ideas, but neither surpasses it when given the same information. Pairwise prediction proves harder: distinguishing gains from regressions yields accuracies of 0.608-0.649 with plans and up to 0.753 with diffs. Including near-ties further reduces accuracy to 0.514-0.575 with plans and at most 0.671 with diffs. We also uncover a systematic bias toward later changes: all twelve judges favor changes building on earlier accepted improvements, even when the earlier changes are better. Providing measured task history mitigates this bias for the three judges tested. Increased reasoning effort, web search, and unweighted judge ensembles yield no statistically significant improvements. Finally, using recorded execution times, we find that ranking five candidate plans or diffs fails to reduce time per successful improvement, while pointwise filtering helps only when replacement ideas are sufficiently cheap to generate. Together, these findings reveal both the promise and limitations of LLM judges for improving the efficiency of autonomous experimentation

### 13. Show HN: Local agent memory that learns from agent trajectories, in Rust
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-11T18:12:12+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://github.com/A79-ai/ampup-memory
- Summary: Hi, Hacker News. This is Rahul Goel, a co-founder at Ampup.<p>We have been thinking about how to make agents improve themselves, just like humans do.<p>Skill files and Claude.md files are popular for this use case, but they&#x27;re hard to maintain, and Agents&#x2F;Claude often ignore them. Memory naturally ends up being the place to store user feedback for agents.<p>So we built Ampup Memory, which not only stores facts, but learns from trajectories. After each user turn and at the end of sessions, the runs get judged via implicit or explicit signals, and what went well becomes short advice notes. When a similar task starts, a decision model picks the relevant note and inserts it into the agent&#x27;s context.<p>We have validated this idea against benchmarks across a variety of domains, including customer support, sales, coding, and SRE workloads. And debugging is where we see the largest lift. On Orca bench, an SRE benchmark, AmpUp Memory increased the accuracy of Claude Haiku from less than 7% to over 35% using these notes, while also decreasing the costs by 25%. We are also SOTA (beating Fable) on it when used with Sonnet models.<p>All of this work is in the open-source repo, including per-task scores and benchmarks where it didn&#x27;t help much. It is built for agents that need to get better at the work they repeat, and not just retrieval.<p>The repository (Apache-2.0) is a single Rust binary that stores everything as Iceberg tables in your bucket. It also works on a laptop with the local command. If you use Claude Code, an index command will index all the sessions in the last 30 days and find the things which have been repeated, which could be interesting.<p>We have a hosted version as well, but everything in this post runs locally!<p>website: ampup.ai Happy to answer any questions.

### 14. Show HN: Mirabase – Dropbox for Agents is now open source
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-11T06:25:05+00:00
- Primary source: hackernews
- Focus/tech: AI agents / AI agents
- URL: https://github.com/mirabase/mirabase
  - Alt: https://github.com/vizentro-labs/provost
  - Alt: https://workpiece.dev/blog/three-machines-in-an-evening
  - Alt: https://github.com/polynode-co/antwork
- Summary: we‘ve open-sourced mirabase - an agentic dropbox, offering one API key to read&amp;write context.<p>We&#x27;re building context infrastructure for agents, initially because of the chaos in the process of multi-agent collaboration.<p>Our architecture is designed with 3 layers(files&#x2F;knowledge&#x2F;memory) and a context compiler, ensuring your agents get the precise and most appropriate context within a token budget according to tasks.<p>We&#x27;d love to communicate with you here: - what problems do you encounter in multi-agent collaboration? - how do you feel about agent memory systems at present? - or anything else you&#x27;d love us to communicate here<p>Try us at GitHub: <a href="https:&#x2F;&#x2F;github.com&#x2F;mirabase&#x2F;mirabase" rel="nofollow">https:&#x2F;&#x2F;github.com&#x2F;mirabase&#x2F;mirabase</a> Expecting to hear your feedback!

### 15. CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-11T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.18082
- Summary: While research on multi-agent systems has shown their potential to handle increasingly complex tasks, we aim to provide a research infrastructure for finding the scaling laws of agents, which we hypothesize emerge from scaling the number of agents, environments, and evolution. Guided by this, we propose CAMEL, a multi-agent framework built on four core principles: evolvability, scalability, statefulness, and code-as-prompt. It provides a suite of plug-and-play modular components, with interfaces designed for both autonomous coding agents and human developers. We empirically evaluate the framework on 30+ benchmarks and applications across several domains, demonstrating its generality and effectiveness. CAMEL is open-sourced under the Apache-2.0 license and has received over 18,000 stars and 2,200 forks.

### 16. LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-10T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.16318
- Summary: We introduce LingSante-3.1-flash, an open-weight mixture-of-experts model with 560B total parameters and 25B activated parameters per token, designed to strengthen medical reasoning and professional judgment while retaining general capabilities. We target healthcare workflows in which models must interpret evolving evidence, decide what to query, and act in the environment to deliver results. To support this setting, we use a multi-stage pipeline that progressively moves from knowledge acquisition to clinical decision execution: (1) pretraining on mixed medical and general corpora for a broad knowledge foundation, including a curated 2.4T-token medical corpus, (2) midtraining connects clinical evidence, diagnostic reasoning, and agent interaction through diagnostic paths, case reports, and tool-use trajectories, and (3) post-training turns medical reasoning, behavior alignment, and long-horizon interaction into verifiable tasks. LingSante-3.1-flash thus learns evidence-grounded judgment and state-dependent action rather than isolated capabilities. We then integrate capabilities from specialized reinforcement learning into a single model using multi-teacher on-policy distillation (MOPD), addressing both imbalances across tasks and conflicts in teacher supervision, and introduce exploratory MOPD (E-MOPD) to preserve valid student solutions that differ from teacher-preferred formulations. Across extensive evaluations, LingSante-3.1-flash shows strong performance on complex reasoning and agentic tasks in both medical and general domains. Model weights are available at https://huggingface.co/inclusionAI/LingSante-3.1-flash.

### 17. Agentic AI for Historical Data Extraction: A Paradigm Shift in Herbarium Specimen Digitization
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-10T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents, neural interfaces / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.08.772182
- Summary: Artificial intelligence is transforming the extraction of structured information from unstructured documents at unprecedented scale. Herbarium labels, diverse in format, language and handwriting, exemplify the challenge of mobilizing historical documents: traditional machine learning approaches have struggled with this variability, requiring extensive domain-specific training and showing limited generalization across institutions. Here we present a zero-shot, layout-agnostic agentic pipeline that couples optical character recognition with large language models to autonomously extract and normalize structured botanical data and metadata from historical herbarium specimens. Comprehensive benchmarking across multiple language models and providers revealed that affordable solutions can achieve performance comparable to premium alternatives. Moreover, robustness across diverse collections was confirmed through external validation on independent datasets. We designed our framework to enable seamless adaptation to large language models' evolving capabilities and associated tools. The approach is domain-agnostic, making high-quality, large-scale digitization feasible for public institutions, effectively bridging the global biodiversity digitization gap.

### 18. Learning to Write Contextualized Visual Memories for Personal AI Agents
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-09T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.15489
- Summary: Standard image captioning describes images in isolation, overlooking the personal context and connections across images that make them meaningful. We introduce pix2mem-agent, a memory-writing agent that learns to transform isolated image captions into contextualized visual memories. Our agent autonomously explores users' long-term photo histories, connects related observations across images and time, and enriches captions with personalized information. We train the agent using reinforcement learning with a dual reward that balances contextual informativeness and visual fidelity, without access to downstream questions. Experiments demonstrate a 12.3% improvement in downstream question-answering scores while reducing task-agent token usage. Our results highlight the importance of learning not just what to see, but what to remember for personal AI agents.

### 19. Differential associations of human dopamine D1 and D2 receptors with working memory and episodic long-term memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-09T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.07.772030
- Summary: Dopamine D1- and D2-like receptors are central to models of memory and plasticity, but it remains unclear whether they are differentially associated with working memory (WM) and episodic long-term memory (EM). We combined voxelwise [11C]SCH23390 D1R PET data from 84 adults (mean age 65.5 years, range 51-78; 42 women) and [11C]raclopride D2R PET data from 180 adults (mean age 66.2 years, range 64-68; 81 women), for a total sample of 264. The cohorts were closely harmonized: participants were recruited from the same geographical region, scanned using the same PET and MRI systems, and assessed with identical WM and EM test batteries, with no significant cohort differences in task performance. Using multigroup behavioral partial least squares, we examined receptor-cognition covariance separately in the striatum, prefrontal cortex, medial temporal lobe, and a joint mask encompassing all three systems. All four analyses identified significant latent variables (permutation P < 0.012), accounting for 41.1-67.9% of the cross-block covariance. Correlations between the resulting receptor-specific brain scores and task performance revealed partly distinct patterns. In the striatum, D1R was associated with both WM and EM (r = 0.10-0.15), whereas D2R was more selectively associated with EM (r = 0.10-0.19). In the prefrontal and joint analyses, D1R was associated with WM (r = 0.18-0.22), whereas D2R was associated with EM (r = 0.12-0.24). In the medial temporal lobe, D2R was associated with EM (r = 0.18-0.26), whereas D1R associations were weak. Complementary analyses in 20 participants scanned with both tracers showed moderate-to-strong D1R-D2R correlations of comparable magnitude in striatal (r = 0.59-0.84) and extrastriatal (r = 0.75-0.85) regions (all P < 0.0061). These large-scale human PET findings reveal partly distinct and distributed receptor-cognition patterns, where D1R was preferentially associated with WM in corticostriatal circuits, whereas D2R was associated with …

### 20. PhysGuide: Steering Robotic Actions through Active Physical Perception
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-08T14:13:24+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.13239
- Summary: Vision-language-action (VLA) models and world-action models (WAMs) enable versatile manipulation, yet tasks sensitive to physical properties require quantitative information that visual and tactile observations do not directly specify. Large language model (LLM) agents possess physical priors and reasoning capabilities, but need task-relevant property estimates to apply them effectively. Inspired by human exploratory actions, we develop an active physical perception approach that couples controlled visuo-tactile interactions with a shared global Transformer estimator, achieving 98.00% tolerance-based validation accuracy. We present PhysGuide, an agent framework whose harness connects an LLM agent, active perception tools, this estimator, and a shared robot executor. The agent invokes active perception tools, uses the resulting property estimates to select actions, and updates its decisions from execution feedback. We also introduce PhysVarBench to assess different policy paradigms on manipulation tasks with individual and coupled physical dependencies. Its eight simulation tasks support training and evaluation of agent, VLA, and WAM policies, with property-labeled interaction data and synchronized manipulation demonstrations. PhysGuide achieves 68.00% average success on PhysVarBench, outperforming the strongest VLA/WAM baseline by 47.63 percentage points, and achieves 51.25% average success across four real-world tasks, exceeding the strongest baseline by 38.75 percentage points.

### 21. LatentShield: Composable Latent Multi-Agent Systems with Decision-Boundary Monitoring
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-08T07:59:05+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.12681
- Summary: Latent communication lets language-model agents exchange continuous representations directly, but removes the textual handoffs inspected by conventional text-based monitors. We introduce LatentShield, which combines a two-scale communication architecture with safety monitoring at decision boundaries. Rather than propagate latent states through an entire agent graph, we partition the workflow into Multi-Agent Decision Units (MDUs): agents communicate in latent space within each MDU, while only token-space messages cross MDU boundaries. Each MDU ends at a designated decision node. Immediately before that node generates the unit's token output, LatentShield reads the contributor latent trajectory and predicts the risk of harmful compliance. A trainable readout applies learned-query attention to pool the variable-length trajectory and uses an MLP aligner to map the pooled representation into the hidden space of a frozen Llama Guard, without decoding the intermediate communication to text. If the risk score exceeds a validation-selected threshold, LatentShield adds a safety instruction before generation. Across the five backbones, LatentShield achieves the lowest mean failure rate among the evaluated latent-monitoring methods while retaining competitive benign utility overall. On Qwen3-4B, it reduces mean failure rate by 36.2% relative to unguarded LatentMAS. A monitor trained on one MDU structure also transfers without retraining to the evaluated unseen MDU sizes and communication graphs. We further evaluate adaptive prompt-injection attacks and agentic workflows. Together, these results support decision-boundary monitoring as a practical safety interface for latent multi-agent systems.

### 22. Quantization Scientist: Agent-Driven Discovery of Optimized Quantization Recipes for LLM Serving
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-08T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.12957
- Summary: Quantization reduces the memory, bandwidth, and compute requirements of LLM inference, but its end-to-end benefits are highly deployment-dependent. Typically, human experts propose a single quantization method and attempt to demonstrate its superiority across all model-hardware combinations, overlooking opportunities for deployment-specific optimization. To this end, we introduce QScientist, the first fully automated agentic framework that discovers novel quantization schemes specialized to the deployment at hand and co-designs quantization with its underlying GPU kernels to fully leverage native hardware primitives. Without human intervention, QScientist surpasses the Pareto frontier of SoTA quantization methods on different downstream benchmarks, and consistently discovers genuinely novel quantization strategies across diverse GPU-model pairs. For instance, in a 4-hour exploration, QScientist discovers quantization schemes that, at matching downstream accuracy, outperform SoTA MACaQ by 1.26times on the RTX PRO 6000 and NVIDIA's NVFP4 by 1.23times on the H200 served with vLLM. QScientist enables practitioners to automatically obtain deployment-specific quantization schemes, without having to rely on generic solutions or costly manual co-design. More broadly, our results highlight the potential of autonomous agents to optimize critical infrastructure components, such as LLM serving quantization, showcasing the full RSI (Recursive Self-Intelligence) potential of these agents.

### 23. AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-08T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.13684
- Summary: We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved speech and typed or pasted text, including code, exact identifiers, and mid-call corrections. EmiliaDuplex provides 55.8k generated hours of multilingual two-channel dialogue. To our knowledge, it is the first public corpus for interaction models with asynchronous delegation. Our AmphionLive-1.0 suite (1.7B, 4B, and 9B) adapts public text LLMs via lightweight single-node LoRA training into a Thinker-Talker frontend that makes turn-taking and barge-in decisions every 80 ms, letting speaking, tool calling, and listening run concurrently in real time. Across Full-Duplex-Bench v1.0, v1.5, and v3, τ-Voice, VoiceBench, and OpenAudioBench, AmphionLive-1.0-9B delivers low latency with natural turn-taking and leads evaluated open full-duplex models on tool use. We open-source the dataset, models, and the AmphionLive agent harness, which integrates directly into DeepSeek Harness, Pi, Claude Code, and Codex CLI. The release is at https://github.com/AmphionTeam/AmphionLive and the live demo page is at https://amphionlive.github.io

### 24. Autonomous de novo protein binder design with Claude
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-08T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.11.29.770055
- Summary: Deep-learning methods for protein structure generation, sequence design, and structure prediction now enable de novo binder design against many targets using only tens of designs. A design campaign nonetheless demands expertise that spans target biology, structural modeling, and a fast-moving set of computational tools, as well as days of orchestrating software and compute. We asked how much of this expertise and labor an AI agent could supply. We wrote the working knowledge of a binder design campaign into a single protocol prompt that specifies no epitope, scaffold, or sequence for any target. Working from it, and without human input into any design decision except as described in Methods, Claude Opus 4.8 and Mythos Preview ran 24- to 48-hour campaigns against 16 targets. They researched each target, chose epitopes, installed and ran open-source protein design and structure-prediction models, optimized their candidates in silico, and delivered 30 ranked designs per target. Two independent contract research organizations synthesized every ordered design exactly as delivered and measured its binding, with 15 of the 16 targets giving interpretable measurements. Claude designed binders against 14 of them, and 354 of 1,320 designs bound, a hit rate of 27%; among the designs ranked first for each target in each campaign that covered 13 or more targets, 49% bound. Designing against 14 targets at once in a single 48-hour session, Mythos Preview and Opus 4.8 achieved hit rates of 26.7% and 22.6%; designing against one target at a time in 24-hour sessions, Mythos Preview's hit rate was 35.1%. On the E3 ligase subunit RBX1, recently the subject of an open design competition in which 9 of 245 de novo designs bound, 28 of Claude's 90 designs bound. The tightest of them bound with a KD of 3.9 nM, against 45 nM for the competition's winning entry re-synthesized and measured on the same plate. Although cross-species reactivity was only a secondary objective of the prompt, 130 of …

### 25. FlashMEM: Bridging Agent Memory and Efficient LLM Inference
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-07T19:37:20+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.11982
- Summary: LLM agents increasingly face long-horizon tasks requiring sustained reasoning over extended interaction histories. What agents need to remember depends on what they will be asked, yet memory must be constructed well in advance. To accommodate diverse future queries, existing systems tend to preserve increasingly rich memories, driving up both construction and inference costs. However, preserving access to historical information does not require retaining all of it in constructed memory. Building on this insight, we introduce FlashMem, a framework that co-designs agent memory and LLM serving. Its memory organization provides readily usable context while guiding on-demand access to original evidence. At the serving level, we observe that memory workloads repeatedly process the same text segments under varying prompt compositions, exposing substantial opportunities for computation reuse beyond shared prefixes. The serving engine exploits this property through efficient KV reuse, accelerating both the proposed and existing memory pipelines. Across LoCoMo, LME-S, and HaluMem, FlashMem achieves performance improvements of 10.9%, 33.1%, and 62.3%, respectively, while reducing inference costs by 93.4%, 91.1%, and 83.2%. Compared with state-of-the-art PIC methods, FlashMem reduces time to first token (TTFT) by 30.2%, while requiring 84.6% less persistent KV storage than RAG with PIC. Our full code and results will be released at https://github.com/kvcache-ai/FlashMEM.

### 26. PR-Agent: A Collaborative Multi-Agent System with Proposal-to-Resolution Reasoning for Few-Shot Medical Image Segmentation
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-07T12:13:59+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.10922
- Summary: Few-shot medical image segmentation (FSMIS) aims to segment unseen targets from only a few annotated examples. Existing training-free methods primarily rely on visual correspondence to transfer support annotations, making them vulnerable to appearance variations and visually similar distractors. Although multimodal large language models (MLLMs) provide semantic reasoning capabilities, directly applying them to training-free FSMIS is often unstable and susceptible to hallucinations. To address these limitations, we propose PR-Agent, a training-free collaborative multi-agent framework based on proposal-to-resolution reasoning. Rather than making open-ended spatial predictions, PR-Agent constructs compact slice and point proposals from support-guided visual evidence and employs MLLMs to resolve them through constrained reasoning. Four specialized agents collaborate on key-slice selection, target localization, segmentation, and verification. A verification-driven feedback mechanism further evaluates segmentation quality and support--query semantic consistency, enabling unreliable predictions to be iteratively corrected before error propagation. Extensive experiments on eleven tasks across three medical image datasets demonstrate that PR-Agent achieves state-of-the-art overall performance among training-free FSMIS methods and substantially outperforms existing MLLM-based segmentation agents.

### 27. FireAnt: Frugal Inference and Resource-Efficient Agent for On-device Phone Control
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-07T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.06285
- Summary: Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those apps only expose GUI as interfacing option. As a result, the strongest available agents for that interface are large vision-language models (LVMs). Attempts at increasing system efficiency start from LVMs as starting point, rather than as a property of the system as a whole. We argue efficiency is instead an end-to-end property of the environment and the agent together, and should be designed for jointly from the outset. We instantiate this view with an API-first framework for agentic phone control, called FireAnt: target applications are mocked as lightweight FastAPI servers rather than full GUI stacks, giving a cheap, scalable substrate for data generation and training; the agent plans and acts exclusively over these structured APIs, never over pixels; and a Portable Action Layer reconciles the interface differences between this mocked training-time environment and the real, on-device target environment, so the same policy deploys to either without retraining. Our harness is also flexible and enables different common agentic functionalities (like context management or safety). Training with the mock environments and the Portable Action Layer, the resulting policy Pareto-dominates the GUI-grounded and frontier general-purpose baselines in success rate versus efficiency on both MobileWorld and MobileGym++, and we show it enables efficient control of real phone applications under the memory and latency constraints of on-device deployment.

### 28. LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-07T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.11071
- Summary: Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We introduce LynnReal-Omni 2.0, an agentic multimodal video framework for native 1080p film production and world interaction. For planning, Omni-Agent adapts a community post-trained Qwen3.8-27B checkpoint via SFT and RLOO into our 27B Omni-Director, handling visual grounding, storyboarding, white-box 3D authoring, and closed-loop diffusion tool calling. For rendering, our 32B 50-block Omni-Base and 27B 42-block Omni-Flash share one end-to-end multimodal diffusion pipeline across text, image/video/audio references, body and hand pose, white-box 3D proxies, editing, native first-pass restoration, and bidirectional streaming with simulated history-error replay. Paired Reference-DINO bounding-box supervision, inverse-CFG training, and a T2V anchor mixture stabilize scaling and suppress pose and proxy leakage. To reach native HD without multi-step overhead, Omni-Refiner upgrades 756p drafts to 1080p in one forward pass while repairing white-box, pose, hand, and structural defects. A unified TDM and motion-region DMD distillation recipe accelerates both models, with Omni-Flash reaching 0.479 s latency on one H100 using a 3-step LoRA and Light-VAE, while aligning Omni-Director as the DiT's shared text encoder enables single-laptop deployment. Trained on ~190 TB of curated multimodal data and native-1080p repair pairs, Omni-Base ranks first on 432 WorldDraft conditions (66.81 overall, 82.64 realization, 78.44 persistence, 18.77 leakage), improves editing, reference generation, restoration, and visual reasoning, and directs a 12-shot, 120-second film. With bidirectional streaming and a 2B stereoscopic diffusion model, the system also supports interactive binocular 3D viewing on XR/VR displays.

### 29. Non-autonomous Optimal Formation Control of Multi-agent Systems via Voronoi Tessellation and Kullback-Leibler Divergence
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-06T15:47:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.09834
- Summary: We propose a non-autonomous motion control framework for teams of kinematic agents operating in a two-dimensional planar workspace, where group formations and trajectories are governed by a time-varying target density function. Building upon non-autonomous area coverage control, we formulate a multi-objective optimization index combining a locational coverage metric with the Kullback-Leibler divergence, where the target density serves simultaneously as the coverage risk field and the reference distribution. The proposed non-autonomous state-feedback control law is proven to minimize the cost index and asymptotically drive the agents along the trajectories of its evolving stationary points using Barbalat's Lemma. Under this framework, agents converge to generalized composite stationary points that optimize locational coverage while matching the time-varying spatial statistics of the target density. Constraining the target distribution's spatial footprint enables collision-free navigation within confined environments.

### 30. Freeze the Claim, Adapt the Evidence Workflow: Fine-Grained Fact Verification with Multi-Agent Systems
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-06T15:15:45+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.09804
- Summary: Modern fact-verification systems increasingly use adaptive workflows that decompose claims and gather evidence through retrieval, tool use, and multi-agent reasoning. In doing so, they can change the proposition under review by dropping qualifiers such as time, quantity, attribution, or comparison scope. We call this failure verification-target drift. Existing methods improve decomposition or retrieval without explicitly preventing changes to the accepted target during execution. We introduce DyVerif, a framework that separates target representation from evidence acquisition and assessment. Heterogeneous decomposers propose atomic representations, and constrained consensus selects scope-preserving targets for freezing. A guarded planner then selects evidence operators for retrieval, conflict resolution, and synthesis, while deterministic guards prevent target changes. We evaluate DyVerif on Snopes, LIAR-Plus, and AVeriTeC. In a target-fidelity audit, mutable workflows change 9.6-14.8% of accepted targets, while freezing prevents downstream mutation by construction. In end-to-end evaluation, DyVerif-Strong outperforms all compared baselines on accuracy, macro-F1, and evidence-aware metrics. Ablations of target representation, aggregation, routing, and evidence operators reduce accuracy by up to 4.28 percentage points and Joint Verdict-Evidence (JVE) scores by up to 8.14 points. In matched comparisons across the three datasets, freezing improves accuracy by 1.6-3.2 points and evidence-aware scores by 2.0-4.4 points under both single and consensus decomposition. Fixing what is verified while adapting how it is verified improves target fidelity, verdict accuracy, and evidence grounding.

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

### 7. Recall confidence gates hippocampal valuation during planning
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-31T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.30.777531
- Summary: Planning relies on long-term memory, yet episodic recall can be unreliable. Prior models specify which memories are retrieved, but it remains unclear how the brain decides whether such imperfect memories should guide value computation. Using a novel cued-recall decision task and a metamemory-based reinforcement learning model, we show that recall confidence gates memory access during model-based planning. This access was withdrawn after overconfident recall failures. Participants who reliably calibrated recall confidence and transition beliefs against outcomes relied more on model-based planning. Under stronger memory cues, participants engaged model-based control more flexibly across trials. Hippocampal, but not striatal, valuation supported this memory-dependent flexibility. Ventrolateral prefrontal cortex encoded recall-induced value change and re-routed coupling from hippocampal valuation toward intraparietal incremental learning as recall weakened. Weaker recall engaged parahippocampal-frontopolar coupling for confidence calibration. Our findings identify a neurocomputational mechanism by which metamemory admits episodic memory into valuation or shifts valuation toward incremental learning.

### 8. RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-30T07:28:24+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics, neural interfaces / robotics
- URL: https://arxiv.org/abs/2612.47917
  - Alt: https://arxiv.org/abs/2612.45572
  - Alt: https://arxiv.org/abs/2612.13848
- Summary: Deploying general-purpose service robots in everyday environments requires solving diverse, long-horizon tasks reliably with practical amounts of demonstration data. Monolithic end-to-end policies struggle with long-horizon compounding errors, whereas purely symbolic pipelines lack perceptual and execution adaptability. We present RoGeTA(Robot General Task AI), a hierarchical Real-to-Sim-to-Real agentic AI framework that integrates task data acquisition, physics-based scene virtualization, and physically grounded execution. Rather than relying on a single end-to-end policy for every decision, RoGeTA combines large language and vision-language models (LLMs/VLMs) for high-level recognition, planning, and monitoring with a hybrid primitive skill library integrating conventional robotics (navigation, kinematics, motion planning) and vision-language-action, imitation, and reinforcement learning (VLA/IL/RL) policies, guarded by an agentic physical harness. Three core modules-Task Extraction, Scene Virtualization, and Task Execution-form a closed loop connecting a full-scale daily Living Lab with articulated, domain-randomized digital twins. In simulated mobile manipulation evaluations, hierarchical decomposition substantially outperforms end-to-end visuomotor policies in both reliability and execution efficiency, enabling even compact learned skills to succeed consistently. On a physical mobile bimanual manipulator in the Living Lab, the integrated system achieves over 90% success across table clearing and multi-stage long-horizon recycling and fetch-and-deliver tasks.

### 9. REDKNOT-MLA: Cross-Prefix Deep-State Reuse for Multi-Agent Systems on DeepSeek-V4.1-Flash
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-29T15:20:04+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.46785
- Summary: Multi-agent LLM workflows-spanning autonomous software engineering (OpenCode, Claude Code, Pi Agent, ChatDev), repository localization (RepoQA), multi-hop reasoning (AutoGen, Society-of-Mind), deep web research (GPT-Researcher), and collaborative evaluation (ChatEval, CAMEL)-execute as directed acyclic graphs (DAGs) of specialized subagents that repeatedly consume identical source files, tool outputs, and retrieved documents behind distinct role prompts. Conventional exact-prefix caching misses this cross-prefix sharing (44%-69% of uncached prefill tokens overall; 54%-87% along the DAG critical path), driving per-task inference costs on frontier commercial APIs to $0.88-$5.12 per coding task. We present REDKNOT-MLA, a non-invasive cross-prefix deep-state reuse runtime for DeepSeek-V4.1-Flash built atop DeepInfer and deployed on 8x Huawei Ascend 950DT NPU clusters to achieve ultra-low multi-agent inference cost without sacrificing accuracy.

### 10. PSC: A Communication-Efficient and Scalable Decentralized Coordination Framework for Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-28T11:36:16+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.44690
- Summary: We consider the problem of multi-agent coordination in infrastructures where agents share a common pool of finite resources. Existing coordination approaches often rely on centralized methods, iterative consensus methods, or opaque learned policies, raising challenges related to scalability, communication overhead, and interpretability. To address these challenges, we propose a coordination framework, called \emph{Priority--Stress Coordination} (PSC). In PSC, each agent communicates a scalar \emph{priority signal} reflecting the urgency of its resource needs, without requiring it to disclose its internal state variables. Based on the agents' priority signals, a coordinator computes a scalar \emph{stress signal}, which the agents use together with their own priority signals to determine their resource utilization decisions. This design enables decentralized policy execution with only one round of communication. We show how PSC policies can be represented as ordered decision trees, providing an interpretable representation of the coordination mechanism. Furthermore, we show that monotone leaf assignments always exist and can be synthesized by a linear program, that guarantees by design, that the expected resource utilization never exceeds the capacity. We evaluate the approach through a case study of electric-vehicle charging. The results highlight PSC as a communication-efficient, scalable, and interpretable approach to coordination in capacity-constrained multi-agent systems.

### 11. Agentic control of cryo-FIB-SEM for autonomous lamella preparation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-28T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.22.776183
- Summary: Cryo-electron tomography resolves molecular structure and organization in situ, but preparing lamellae by cryogenic focused ion beam milling remains a bottleneck: assessing grids, choosing sites, placing milling patterns and deciding when to stop polishing depend on an expert operator's judgement, and scripted automation often fails when a sample departs from what the recipe assumes. We have developed a framework that allows a general-purpose large language model agent (Claude) to autonomously operate a cryo-FIB-SEM to prepare lamellae starting from a plain-language description of the experiment. Built on the open-source fibsemOS and AutoLamella software, the framework combines existing microscope automation with the agent's ability to interpret images, reason about experimental outcomes and write and execute code. Layered safety controls enforce instrument limits and operator-defined permissions independently of the agent's reasoning. In four runs across seven grids on two instruments, the agent selected 70 sites and produced 50 intact lamellae, 32 of which it estimated to be 200 nm or thinner. The agent adapted polishing to individual specimens, assessing the outcome of each pass and performing between one and eleven passes per lamella. Offline evaluations of 61 experimental decisions revealed differences between models and showed that domain-specific guidance in the harness improved the agent's ability to determine when to stop polishing. The agent's ability to write and execute code also enabled it to extend its own experimental capabilities by developing new tools for image analysis and acquisition that were incorporated into its toolset for subsequent runs. Together, these results establish a framework for delegating extended, adaptive experiments to AI agents. We envisage a new mode of scientific instrumentation in which researchers specify experimental objectives in natural language and agents independently determine how to achieve them, continually …

### 12. Human-Centered Reinforcement Learning
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-27T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, AI decision delegation / AI agents
- URL: https://huggingface.co/papers/2612.43363
  - Alt: https://huggingface.co/papers/2612.32469
- Summary: Artificially intelligent (AI) agents are increasingly entrusted with making decisions in medium- to high-stakes domains such as healthcare, education, transportation, and cybersecurity. Reinforcement learning (RL) offers a natural and powerful framework for training such agents through experience, but key barriers to deployment and adoption remain. First, a capable RL agent can behave in ways that violate human expectations, so developing agents that exhibit intuitive behavior is often a prerequisite for human-AI coordination and trust. Second, most RL agents make decisions using deep neural networks, which are challenging for people to understand, even as the ability to explain and audit AI decisions is becoming a formal requirement. Third, designers often rely on simple proxy reward functions; if these are mis- or under-specified, agents can behave in ways that are misaligned with what people actually want. This dissertation advances a human-centered approach to RL to build and investigate AI agents that are interpretable, intuitive, and aligned. Toward intuitive behavior, we design the first RL agent to pass a navigation Turing test and investigate why people perceive its behavior as human-like. Toward interpretability, we develop algorithms for two new dimensions of interpretability in RL: maintaining transparency in multi-agent decision-making and reducing the reliance on human annotations. We contribute a new alignment framing (decision-making) and introduce an algorithm that learns policies whose decision-making aligns with human preferences. Toward behavioral alignment, we contribute a benchmark and datasets for training and evaluating agents on fuzzy, underspecified tasks.

### 13. Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-24T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / robotics
- URL: https://huggingface.co/papers/2612.40783
- Summary: Reusing execution experience is valuable in embodied manipulation because it lets agents improve across episodes without exploring from scratch. However, existing agentic methods mostly summarize past trajectories as text while keeping sensing and control primitives fixed, leaving agents unable to compute 3D geometry or contact criteria across vision, tactile, and force feedback. In long-horizon manipulation, raw multi-turn visual logs also inflate context and obscure whether failures stem from upstream planning errors or local perceptual defects. Here we present Obs2Act, a co-evolution framework that separates execution experience by function into a text memory for task strategies and validated, self-checking executable tools for perception. During execution, a shared Blackboard records the goal, key observations, decision, actions, and verification outcome of each subtask, forwarding compact state cues instead of multi-image histories. After each episode, a retrospective review traces across these records to distill planning shortfalls into text lessons and guide a tool maker to consolidate or repair perception tools. Across three real-robot tasks, three co-evolution rounds improve overall success by 40 percentage points and reduce amortized tokens per successful trial by 44.3% over a text-memory baseline. Once frozen, the evolved stores maintain robustness under camera and object shifts, transfer zero-shot to unseen visuotactile tasks, and raise Qwen3.8 Flash Next success by 60 percentage points on contact-rich insertion. Furthermore, structured Blackboard handoff reduces context input tokens by over 80% without losing failure-attribution or occluded-state accuracy. These findings indicate that coupling symbolic strategic memory with programmatic perception allows embodied agents to accumulate and generalize manipulation skills without parameter updates.

### 14. Session Master Kit: Running a Long-Lived Autonomous Loop
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-23T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.39690
- Summary: Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomous loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from several providers implement the changes, and one human decides. First, decisions persist: tasks, questions, and answers live in an append-only ledger, and a hook can hold compaction back while the master's handover note is out of date. Second, token use is managed through context limits, a short start load, a search index, and model tiers. One developer used the kit in four projects; 1,409 of the 1,498 tasks in the ledger were done at the time of the snapshot. Between two recorded periods, the average context per request of the main sessions fell from about 380k to 185k tokens. With the routine functions automated, a single master session coordinated several projects side by side. In recorded lookups, the index returned 19% less text than the first step of the agents' own text search for documentation and 61% less for code. A separate reviewer agent reported 331 candidate faults and missing tests in the first rounds of 21 review jobs, before release; in a blind trial, single reviews found more than one joint review.

### 15. Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-22T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.37736
- Summary: Contact-rich interaction is central to physical assistance and close cooperation, yet poses a challenging coordination problem: agents must make intentional contact, avoid interpenetration, and continually adapt to one another while using only partial, egocentric observations. We formulate this problem as a decentralized multi-agent control task involving two virtual human agents. Each agent has access to partial egocentric observations and fine-grained contact goals specified by body-surface marker pairs. Collaboration emerges through online multi-agent reinforcement learning (MARL) of a single policy that serves both agents across all tasks. We learn this coordination without captured two-person interaction data by introducing a shared latent action space for planning and control. Both agents operate in this space, which is learned from single-human motion data. The same representation enables us to generate synthetic interaction demonstrations through centralized trajectory optimization in the joint latent action space of the two agents, and use these demonstrations to bootstrap online RL. Across nine tasks with variation in body shape and initial pose, this combination increases success over online RL from 40% to 82% on two-contact tasks and from 20% to 69% on four-contact tasks.

### 16. AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-18T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / robotics
- URL: https://huggingface.co/papers/2612.30173
- Summary: Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and go. Such roles include engaging passersby, welcoming customers at storefronts, and guiding visitors. The environment continues to change while the robot deliberates, and people may interrupt or revise their requests during execution. The robot must maintain autonomy across successive interactions. We present AstraBrain-Agent, a real-time agentic robotics architecture with a fault-isolated, dual-rate runtime harness governed by five explicit invariants. System~1 handles live spoken interaction and safety stops, while System~2 manages the role asynchronously. The runtime combines bounded event-sourced memory, causal ownership of outputs to prevent stale decisions from taking effect, and declarative skills with enforced guardrails. Its design is independent of the skill executor and supports reuse across robot embodiments. It also allows for future extensions, including manipulation policies and gated self-improvement. We hold the foundation models fixed across comparisons to isolate the effects of the architecture. In extended on-robot runs, AstraBrain-Agent operates stably, with no observed increase in foreground interaction latency during concurrent reasoning. We also conduct controlled ablations of self-action provenance and task guidance. Finally, we present a reproducible evaluation protocol that keeps the environment active during deliberation and uses a minimal-pair benchmark for proactive social interaction.

### 17. Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-17T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.29781
- Summary: Current autonomous research systems follow two designs: single-model extended thinking that runs one continuous reasoning trace for hours per problem, or context-engineered multi-agent loops that pass growing narrative summaries across turns. We audit 809 long-context sessions (74,175 planner steps, 123,786 tool calls) and 44 cross-platform transcripts (82.14 MB). Exact file-edit recall stays flat through 510k active prompt tokens (98.11% above 500k versus 98.34% at 100k to 200k, r = +0.0081). Long sessions stall from Frame Lock. Past 200k transcript characters, one untested reduction stop cuts subsequent tool calls by 32.4%, and auto-compaction copies dead coordinate choices and unproved impossibility claims into every restart. We present Amnesic Orchestration, an operating method implemented in LABRAT and ChatSnap that discards assistant prose at episode and model boundaries. Short waves (97,067 median output tokens across 1,916 math episodes) coordinate across Gemini 4 Carbon, GPT-6.2/6.3 Astra, Claude Fable 5.2 / Opus 5.5, Nous Research Hermes 4 / Hermes Agent, and Qwen4 using 1.8k-token zero-LLM Carry seeds (Context Shedding), 50/50 full/amnesia splits, disjoint structural lenses, multi-ring code falsifiers, and zero-import [] Lean 4.37.0 kernel checks. Across 85 rounds, this method proved 2,032 zero-import Lean 4 theorems (<58s bare-kernel replay), including a 12-multiplication division-free monic cubic resultant over any commutative ring (cutting elliptic-curve ZK witness tables 3.73times from 817 to 219 columns), < 2^{0.3400n} all-density modular subset-sum, and 3.18times 10^6times elliptic doubling-orbit compression.

### 18. LinkAgent 1.0: Bridging Continuous Human-Robot Interaction and Long-Horizon Embodied Task Execution
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T17:42:23+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.22771
- Summary: As robots are deployed at scale in real-world services, they must track evolving requirements from multiple users across interleaved topics and execute long-horizon tasks from environmental feedback. However, speaker switching and interruptions often cause requirements to be misattributed and unfinished topics to be lost, while long-horizon execution demands tracking step dependencies, adapting to mid-task changes, and verifying goal completion. To bridge this gap, we propose LinkAgent 1.0, an embodied multi-agent framework that closes the loop between user interaction and physical execution. Within LinkAgent, an Omni Agent tracks associations across users, topics, and tasks to attribute multi-user requirements, resume interrupted topics, and route follow-up inputs to active tasks. In parallel, a Task Agent organizes long-horizon execution as a hierarchical task graph, dynamically replanning actions from visual observations, task memory, and goal verification while returning execution feedback to guide subsequent dialogue. Regarding voice interaction, LinkAgent scores 79.12% on FDB v3 versus 74.02% for Gemini Live and achieves 85.00% timing recall on RealTalk-CN versus 51.80% for Qwen3.8 Omni Flash Realtime. On voice-based service tasks, LinkAgent averages 58.11% success across $τ^2$-Bench Voice and VitaBench versus 52.14% for the strongest integrated baseline, Qwen-Audio-Agent. On long-horizon embodied tasks in TARSphere-Bench, LinkAgent achieves 31.67% success on Navigate-and-Report and 36.11% on Fetch-and-Deliver, outperforming Codex and OpenClaw and exceeding the 28.89% and 28.33% from PhyAgentOS, the strongest embodied baseline. Finally, real-robot deployments on the AgiBot A3 Ultra humanoid robot in hotel reception and guided tour scenarios demonstrate the feasibility of coordinating continuous interaction with long-horizon execution in practice.

### 19. RxMAS: An Evidence-Driven Multi-Agent System for Traceable Medication Recommendation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-14T15:24:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.22478
- Summary: Medication recommendation is an important task in clinical decision support, aiming to identify a safe medication set for the target visit. Existing methods have improved predictive performance and medical reasoning. However, most methods still provide limited traceable evidence for specific medication choices and make little distinction among different medication needs. To address these limitations, we propose RxMAS, an evidence-driven multi-agent system for traceable medication recommendation. RxMAS treats the complete medication set as the decision unit in a hierarchical candidate space that distinguishes the continuation of current medications from the selection of additional medications. A dual-source evidence mechanism integrates empirical prescribing evidence with medical knowledge evidence. The resulting evidence is used to assess candidate medication combinations in terms of therapeutic goal coverage, support from prescribing priors, and patient-specific safety risks. The system links medication inclusion or exclusion decisions to supporting evidence, establishing a traceable evidence trail for an auditable recommendation report. Experiments on MIMIC-III and MIMIC-IV show that RxMAS improves medication recommendation performance and effectively controls drug-drug interaction risk.

### 20. FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-13T16:02:13+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.23083
- Summary: Multi-Agent Systems (MAS), widely studied with language-model agents, are increasingly extending to embodied agents that collaborate toward a shared goal. In these systems, agents hand off physical work, and each agent builds on the state left by its predecessors. Small errors in the resulting physical states can persist across handovers and compound through subsequent work, jeopardizing the shared goal. We term this error propagation across successive handovers Compounding Gray Failure (CGF), as errors can remain undetected even when an agent considers its own work complete. Preventing CGF is particularly challenging in real-world online scenarios, where unknown future inputs make downstream feasibility difficult to assess using geometric algorithms or predefined geometric checks alone. Existing approaches use vision-language models and world models to assess completed work, monitor execution, or predict immediate action outcomes; these checks can detect local errors yet overlook how seemingly acceptable outputs compromise downstream work. Moreover, practical deployments may combine agents from different vendors accessible only as black boxes, limiting approaches that require inspecting or modifying the agents' internal models. We therefore introduce FleetAlign, a method that aligns black-box agents' decisions with the shared goal by planning across handovers under uncertainty about future inputs. It estimates whether choices keep the acting role's remaining work attainable and, when needed, compares rollouts over sampled future inputs using a world model predicting next states and violation probabilities. We also introduce CGF-Bench, a benchmark for evaluating error propagation across online physical handovers among embodied agents, and demonstrate that FleetAlign achieves lower mean CGF and task failure degree than all evaluated baselines at larger handover scales.

### 21. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-11T15:17:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.18668
- Summary: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback. We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

### 22. Balanced Population Evolution for Coordinated Teamplay in Multi-Agent Robot Soccer
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-09T05:09:18+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.14348
- Summary: Multi-agent robot soccer is a challenging mixed cooperative-competitive game, combining long-horizon decision making, complex physical interactions, and complex coordination strategies. Such a setting exhibits substantial non-transitivity, making population-based training a promising approach for effective multi-agent reinforcement learning (MARL). Fictitious Cross-Play (FXP) combines continuous policy learning with counter-policy training to overcome suboptimal team strategies in methods based on self-play (SP) while alleviating the high cost of iteratively training best responses (BRs). However, in robot soccer, with its high-dimensional control and large joint action spaces, we observe that FXP can stagnate in overly conservative play, while growing populations incur increasing evaluation costs. We propose FXP*, a variant of FXP with balanced population evolution that combines empirical dominance pruning with an additive sampling floor to maintain exposure to moderately challenging opponents that can provide useful training signals while reducing payoff evaluation costs. We further introduce causal message aggregation (CMA) to leverage teammate information for better team performance. The framework is instantiated with a hierarchical policy that combines high-level teamplay with pretrained low-level skills. We evaluate the proposed method in wheeled robot soccer, where it outperforms all compared methods in direct competition, with ablation studies supporting the contribution of each component. We further demonstrate teamplay with mid-sized and small-sized humanoids up to 3v3 matches, where the learned policies exhibit emergent coordination behaviours including passing, division of labour, and tactical off-ball movement. More complex teamplay behaviours are showcased on our project page: https://aplumcat.github.io/balanced-population-evolution-website/

### 23. Grounded, Automated, and Explainable: A Neurosymbolic Framework for Robot Affordance Reasoning
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-08T12:23:27+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.13060
- Summary: For autonomous robots to operate effectively in dynamic and social environments, they must possess an understanding of their physical capabilities and the objects they can interact with, to determine which action possibilities they afford (affordances). While ontologies provide an interpretable foundation for knowledge representation in robotics, existing approaches often struggle to combine low-level hardware descriptions with high-level multi-agent reasoning and human-understandable explainability. In this paper, we present a consolidated view of previous contributions that together form a neurosymbolic framework integrating hardware grounding, formal Description Logic reasoning, and explanation verbalization into an end-to-end affordance pipeline. First, raw robot hardware descriptions are automatically abstracted through an Large Language Model (LLM)-guided pipeline into a populated knowledge graph to capture embodiment morphology. Second, cascaded ontological rules and matching patterns infer single-agent functional affordances and multi-agent cooperative affordances. Third, to bridge formal logic with human operators, we leverage LLMs to translate raw Web Ontology Language (OWL) justification traces into fluent natural language explanations. By unifying hardware-grounded semantic models, single and multi-agent affordance reasoning, and natural language justification, our framework advances transparent, trustworthy knowledge-driven autonomy for collaborative robotics.

### 24. e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T07:27:15+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.10501
- Summary: Vision-language models (VLMs) increasingly serve as the decision-making core of robot agents, yet current evaluations often assess visual question answering in isolation or summarize perception, reasoning, and control through end-to-end task success. We introduce e2RUA, a benchmark and agentic evaluation framework for measuring and improving VLM-driven robot control. e2RUA covers 24 bimanual manipulation tasks under in-distribution, visual, semantic, and behavioral shifts, and failure recovery. A unified protocol interleaves task-aligned visual questions with online execution and combines capability scores with environment-grounded task progress. This assesses perception, task understanding, planning, state tracking, and action execution within the same episodes. Evaluations of five VLMs show that models understand far more than they execute: episodes with fully correct basic-perception, understanding, and planning answers still fail, and accurate 2D pointing does not yield grasp-usable 3D localization. An agentic evaluator then closes the loop by revising the execution harness from capability profiles and execution traces, with the executors and protocol fixed. Five rounds raise three executors' task progress by 13.8-18.9 points and success rates from 0% to 11-19%. The final harness improves progress and success rates on tasks excluded from refinement.

### 25. RAIL: Rational- and Human-Anchored Inspection of Cognitive Bias in LLM Multi-Agent Systems
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T06:04:58+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.10404
- Summary: LLM-based multi-agent systems (MAS) are increasingly used in open-ended decision-making and simulation tasks, yet final outputs alone do not reveal whether their judgment, updating, negotiation, and action processes are reliable and aligned with application goals. Cognitive bias offers a measurable diagnostic lens for this gap. We introduce RAIL (Rational- and Human-Anchored Inspection for LLM-based multi-agent systems), a framework for diagnosing cognitive bias in MAS. RAIL uses controlled cognitive-bias probes with rational anchors and empirical human references to construct configuration-aware cognitive profiles, performs representation/inference/action (R/I/A) process attribution, tracks interaction trajectories, and translates selected signals into diagnosis-aligned guidance for external validation. Controlled diagnosis shows that cognitive bias in MAS is a system-level phenomenon: MAS assembly reshapes rather than erases backbone tendencies, and memory, communication, and topology can interact. Across three MAS applications, guidance derived from selected diagnostic signals yields application-aligned, content-specific behavioral changes in some settings, showing that RAIL's diagnostic outputs can remain informative beyond controlled probes.

### 26. Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-07T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.10899
- Summary: Coding agents have demonstrated strong 3D generation capabilities, yet accurate single-view 3D scene reconstruction remains a challenge. Their reconstruction decisions primarily rely on 2D observations, leading to frequent spatial inconsistency, missing details, and physical implausibility. Specialized 3D modules can help bridge this 2D-3D gap. However, existing methods often confine coding agents to limited stages of predefined 3D pipelines, severely limiting agents' capability. To address these limitations, we propose Mathes, a multi-agent harness framework that enables coding agents to flexibly orchestrate 3D modules and improve their use through experience. Specifically, 3D subagents autonomously orchestrate standardized 3D tool bricks into executable pipelines, review their results, and return reliable 3D evidence to the main agent, reducing tool orchestration overhead. Meanwhile, we design an evolving advisor to abstract past reconstruction issues and repair outcomes into reusable strategies, guiding agents to prioritize promising repairs. Extensive experiments on Mathes-Bench demonstrate that Mathes outperforms GPT-6 Astra across multiple metrics and generalizes across foundation models and consistently outperforms different coding harnesses.

### 27. Mixed-Initiative Hierarchical Robot Control with Procedural Memory
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-05T05:48:25+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.08595
- Summary: Hierarchical robot policies typically combine a vision-language model (VLM) for high-level reasoning with a vision-language-action model (VLA) for low-level control. However, these systems remain largely VLM-driven, with limited feedback from execution progress and little reuse of accumulated experience. We introduce MIRA (Mixed-Initiative Reasoning and Action), a hierarchical framework that coordinates reasoning, action, and procedural memory. System 1 jointly predicts robot actions and subgoal execution progress, enabling the VLA to help determine when further deliberation is needed. System 2 operates in three modes (planning, execution, and summary) to maintain milestone-level plans, generate fine-grained subgoals, monitor execution, and distill demonstrations into reusable task recipes. On RoboCasa365, MIRA achieves 45.5% success compared with 16.9% for the released $π_{0.5}$ baseline, and language steering further improves success to 53.7%. On unseen task compositions specified by short goals, a task recipe extracted from a single demonstration video improves success from 3.5% to 9.6%, reaching 16.7% with language steering, without parameter updates. Furthermore, integrating the frozen System 1 into an agentic coding harness achieves 87.9\% success while delegating 71.4% of control steps to the learned policy. These results highlight the benefits of coordinating reasoning, action, and procedural memory for long-horizon robot manipulation.

### 28. EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-05T00:37:47+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.08451
- Summary: Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs. Effective memory management must preserve decision-relevant information at appropriate fidelity while accounting for the cost of updating cached history. We introduce EffiMem, a framework that integrates compression-conditioned visual adaptation, loss-guided memory allocation, and cache-aware execution. EffiMem supports multiple historical representation levels, jointly optimizes memory fidelity and rewrite boundaries according to predicted decision loss and serving cost, and consolidates memory updates through shared suffix reconstruction. Across AndroTMem-Bench and MMLongBench-Doc, our fixed-batch memory controller matches or improves upon performance using the full history while reducing execution time by 61-87%, with additional savings in resident KV usage and uncached computation. Joint planning further reduces historical memory tokens by 50.2% and uncached computation by 57.1% relative to fixed-batch control, with comparable GUI completion. Our results establish that jointly optimizing memory fidelity and cache-aware execution is an effective approach to reducing the cost of long-horizon multimodal agents while preserving task performance.

### 29. Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-02T18:52:12+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.04330
- Summary: Robot manipulation requires reasoning about the geometry and articulation of a scene, yet the spatial assumptions behind candidate motions are often implicit. We present StageCraft, a training-free agentic framework that makes these assumptions inspectable by rehearsing motions before robot execution. StageCraft iteratively reconstructs a task-relevant articulated 3D scene from RGB views, estimated depth, object masks, camera calibration, and robot state, and uses it as a resettable sandbox. After a failed rehearsal, the agent inspects the failure and revises the action or scene before replanning. Before sending a trajectory to the robot, StageCraft reviews it against task-specific criteria, verifies that the source observation is current, and checks velocity limits. Observations from guarded execution inform the next scene update. Rehearsal and execution evidence guides the retention and refinement of reusable scene assets, articulated models, and skills for recurring tasks. Using depth estimated from RGB by Depth Anything 3, StageCraft succeeds on 21 of 46 benchmark instances (45.65%) across 34 task families and achieves an instance-averaged native terminal score of 54.02/100. Rehearsal accounts for 61.6% of all recorded control steps. Compared with Agent-as-Policy on shared successes, StageCraft uses 55.7% fewer arm-movement commands and 12.0% fewer native steps on memory tasks. Code is available at https://github.com/yy-yi/StageCraft

### 30. DC-Bench: Does Agent Memory Keep What Decisions Depend On?
- Weighted score: 0.30
- Deep score: 0.3
- Date: 2026-12-01T10:42:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.01503
- Summary: LLM agents performing multi-step tasks often need earlier observations or action outcomes that are no longer available in the current observation. We call this information decision-critical when changing its value changes the correct next action while the task and current observation remain fixed. Existing memory benchmarks evaluate information recovery or task execution, but do not systematically check whether changing the earlier information being tested changes the correct next action. We introduce the Decision-Critical Memory Benchmark (DC-Bench), containing 800 trajectory pairs across eight domains spanning web, desktop, mobile, and tool use. Each pair differs locally in earlier information but shares the same task and current observation, while requiring different next actions. We evaluate information recoverability (L1) through a fixed reader and decision use (L2) through a fixed policy, testing whether the same memory supports recovery of decision-critical information and correct action selection. Paired accuracy requires correct responses for both trajectories, so a default response that succeeds in only one receives no credit. We evaluate 12 existing methods covering rule-based history retention, in-context memory, and external memory. Their best paired accuracies are 57.5% at L1 and 27.9% at L2. We also introduce DC-Ledger, a training-free in-context memory method that selects ledger fields by reasoning about how different values would change the correct action. It achieves 64.6% at L1 and 37.5% at L2, outperforming the evaluated existing methods at both levels.
