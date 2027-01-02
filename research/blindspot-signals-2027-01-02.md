# Blindspot Signals Report - 2027-01-02

- Source export: `/opt/apps/haier/exports/evolution_signals_20270102_020530.json`
- Total signals in export: 5000
- Agent-relevant raw signals: 738
- Deduped/weighted signal clusters: 681
- Novel vs previous reports: 352
- Filter: `focus_area` or `technology_type` contains `AI agents` or `AI decision delegation`
- Deduping: same-event headlines across multiple sources are clustered once; source coverage boosts weighted score.

## New Signals Since Previous Reports

### 1. What Aggregate Accuracy Hides in Multimodal Agent Memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-31T13:48:58+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.50504
- Summary: A single end-to-end accuracy mean has become the de facto gold standard for multimodal agent memory. Yet one summary score conflates mismatched setups, cancels opposing answer changes under aligned conditions, and hides errors across storage, retrieval, and reasoning. Direct inspection of stored textual claims neither generalizes across graphs, layered summaries, and visual pointers nor captures how retrieved images and text interact under bounded budgets. We introduce MM-MemAudit, an intervention-based framework that locates failures by testing how answers change under matched cutoffs and budgets, controlled image loads, and direct ground-truth history. Evaluating 11 systems and three open vision-language models across four benchmarks uncovers bottlenecks at every stage. In storage, once aligned cutoffs and captioners remove ranking reversals, five 8B summarization agents spend 3-4x as many write tokens across benchmarks yet fail to beat source-preserving LiteReopen across 20 comparisons, while raw pointers remain competitive under an 8K online cap. During retrieval on 8B WorldMemArena, raw frames raise mean accuracy by only 0.6 percentage points yet flip 20.8% of answers, with 76.5% canceling within subtasks. Controlled load tests show frames recover visual details but disrupt queries solvable from text alone. We therefore retrieve images only when text-only answers abstain, invoking images on 21.2% of queries while outperforming text-only and always-image retrieval by 2.8 and 1.7 percentage points on 2,987 held-out WorldMemArena queries. Finally, even when we supply completed state-transition histories directly on 8B WorldMemArena, 69%-83% of each system's errors persist. MM-MemAudit moves evaluation beyond single-score rankings toward answer-change and ground-truth history checks, guiding systems to preserve raw records, retrieve images selectively, and strengthen state reasoning.

### 2. StickRUA: From Mind to Humanoid Motion with Stick Figures
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-31T07:58:03+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.50021
- Summary: Robot-use agents bring pretrained reasoning to embodied tasks, yet directing the whole body of a humanoid remains challenging. Task-level commands leave the coordination of body parts underspecified, while joint control requires responses to balance and contact disturbances at rates beyond current reasoning models. We present StickRUA, a framework that lets a reasoning agent (System~2) program whole-body motion directly from language and onboard observations. The agent queries scene geometry, writes synchronized trajectories for the head, pelvis, wrists, and ankles of a stick figure, and uses the observed outcome of each stage to generate the next motion. A unified policy, StickMimic (System~0), learns to execute these programs by preserving all six trajectories while adapting tracking feedback to the physical demands of precise interaction, highly dynamic motion, and terrain traversal. Across six task categories, StickRUA achieves 91.9\% success in simulation compared with 56.8\% for the strongest baseline, and 83.1\% on a physical humanoid. Project~page: stickrua.github.io.

### 3. MemoWrist: Spatial Memory for Real-Time Robot Manipulation with a Single Wrist Camera
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-31T07:42:43+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.49995
- Summary: Most vision-language-action (VLA) policies rely on external cameras for broad scene coverage, which assumes a fixed setup and limits deployment in unfamiliar and unstructured environments. While a single wrist camera removes this infrastructure requirement, its narrow field of view and frequent occlusions leave the policy without sufficient context to plan beyond the current view. We introduce MemoWrist, a fine-tuning and deployment framework based on the insight that scene context can persist in spatial memory even when it disappears from view. From a short wrist-camera scan before execution, MemoWrist constructs a 3D spatial memory that complements live wrist observations and supports action planning beyond the visible region. The memory serves as a plug-and-play input across VLA backbones, with only a single wrist camera required during fine-tuning and inference. We evaluate the robustness of MemoWrist to environment changes and its longer-horizon manipulation capability on two newly created benchmarks with randomized layouts. MemoWrist matches policies equipped with external cameras in unchanged environments, is more robust when the environment changes, and surpasses them on longer-horizon tasks, while consistently outperforming wrist-only and frame-memory VLA baselines. In real-robot experiments, MemoWrist runs in real time and achieves a higher success rate than the wrist-only baseline (93.3% vs. 56.7%) on 30 unseen test layouts. We further demonstrate zero-shot integration with an off-the-shelf LLM agent, which plans from the same spatial memory for execution by our policy in an unseen environment at a low API cost. Project page: https://memowrist.github.io

### 4. Decision instability beyond retrieval metrics in consolidated agent memory
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-31T04:41:56+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.49782
- Summary: Language agents increasingly consolidate stored experiences to operate under bounded memory, yet consolidated memory is commonly evaluated by whether relevant information remains retrievable. We show that retrieval preservation does not imply preservation of the decisions supported by memory. Using a controlled intervention that holds target queries and outcome labels fixed while storing the same experiences in either original or consolidated form, we trace the effects of consolidation through the representation to retrieval to decision pathway. Aggregate retrieval success (Hit@3 of 87.06% in both conditions) and downstream accuracy remain nearly unchanged. Despite this aggregate stability, consolidation substantially reorganizes retrieved evidence and produces decision changes beyond ordinary repeat variability, with cross-condition disagreement exceeding same-memory disagreement by 5.24 percentage points in the primary configuration across five repeats (5.40 pooled across consumers). Crossed controls indicate that changes in retrieved-experience identity contribute more strongly to this instability than changes in representation alone. This instability concentrates on a reproducible subset of experiences: vulnerable instances recur 3.88 times above category-adjusted expectation under consumer-model substitution and 5.48 times under retriever substitution. A second labeling task with a different consolidation procedure exhibits the same pattern of excess decision disagreement. These findings show that preserving aggregate retrieval success and task accuracy does not guarantee preservation of individual decisions, motivating decision-level evaluation of consolidated memory systems.

### 5. Neso-Flash: Decoupling Thinking and Acting for Fast Robot-Use Agent
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-30T18:03:21+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.49170
- Summary: Robot-Use Agents (RUAs) extend the agentic capabilities of large language models (LLMs) to robot manipulation, demonstrating promising generalization across objects, scenes, and robot embodiments. Existing RUAs generally follow an observe--think--act loop in which they perform detailed reasoning about visual feedback at the cost of substantial inference latency. To achieve fast action execution while preserving deliberate planning, we introduce Neso-Flash, a unified robot-use agent that integrates a Thinker-Actor paradigm into a single multimodal policy. Neso-Flash plans the task as a main Thinker agent that spawns an Actor subagent for one subtask at a time. Inheriting the Thinker's multimodal context and reasoning trace, the Actor executes closed-loop actions in non-thinking mode using fresh visual feedback and reports back with the latest observation for further planning. We train Neso-Flash from Neso-27B via end-to-end hierarchical reinforcement learning, which combines hierarchical progress-based credit assignment with shared-prefix tree training across forked trajectories. On LIBERO, Neso-Flash achieves $4.17\times$ higher action throughput than Neso-27B while generating $79.1\%$ fewer tokens per action, yielding a $2.18\times$ wall-clock speedup on successful episodes (excluding simulation overhead). Besides, Neso-Flash improves success rates across LIBERO-Goal and Levels 2 and 3 of LIBERO-Enhance while matching Neso-27B overall in zero-shot transfer to dual-arm tasks on RoboDojo.

### 6. RoboEden: Learning Reusable Robot Skills from Scene Observations through Self-Tasked Practice
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-05T12:28:26+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.08837
- Summary: Household robots must be prepared to perform a wide range of tasks unknown before deployment. While vision-language model (VLM) agents can reason about unfamiliar tasks, repeated online inference is costly, and acquiring skills through physical practice can be time-consuming and unsafe. We introduce RoboEden, a framework that leverages passive observations of the target scene to structure self-directed practice and acquire maximally reusable skills before deployment. Given a video of the target scene, RoboEden reconstructs an interactive digital scene, imagines diverse long-horizon tasks, and organizes them into a multi-task graph to schedule practice that maximizes skill reusability, diversity, and learning efficiency. A multi-agent coding team synthesizes and refines skill policies through closed-loop trials, building skill and experience libraries. At deployment, an online planner leverages both libraries for new user requests, while the skill policies adaptively compute motion trajectories from current observations by combining geometric processing with motion planning tools. Across four simulated household scenes and their variants, offline-trained RoboEden achieves 98.6% overall success and 100% on long-horizon tasks requiring up to 24 actions, while substantially reducing online inference costs. Its online-only variant achieves 67.4% overall success, outperforming an existing online baseline by 22.9 percentage points. Preliminary real-world experiments further demonstrate zero-shot skill transfer.

### 7. SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-05T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.09018
- Summary: As vision-language models (VLMs) become increasingly capable of using tools, VLM-based agents can solve spatial reasoning problems by invoking 3D reconstruction systems, perception models, and other tools. Most existing agents, however, interleave planning and execution within one long chain of tool calls, leaving intermediate results undeclared and unchecked and allowing early errors to propagate to the answer. We introduce SpaDAG, a structured planner-executor agent for spatial reasoning that first translates each question into a checkable task graph and then executes it node by node. In the task graph, nodes declare their inputs and output contracts, while edges encode the data flow between nodes. A free-form code agent then adapts its tool use to execute each node. At node boundaries, tool usage and outputs are checked, triggering revisions when needed. The structured plan makes each node's output traceable and checkable, allowing problems that might remain hidden within a long trajectory to be exposed at the node level. Moreover, as a translator from questions to executable DAGs, the planner can be improved independently by learning from execution-verified plans, without requiring complex reward optimization over execution trajectories. Across five spatial reasoning benchmarks, SpaDAG achieves an average score of 72.3, compared with 65.2 for the strongest baseline, SpatialClaw, using the same backbone and tools.

### 8. Kairos3.2: Steerability-Centric Scaling of World-Action Pretraining for Reliable Embodied Agents
- Weighted score: 0.20
- Deep score: 0.2
- Date: 2026-12-01T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / AI agents
- URL: https://huggingface.co/papers/2612.00978
- Summary: General-purpose agents excel at reasoning, planning, and tool use, yet reliable physical task completion remains challenging. World-action models (WAMs) can bridge this gap, but physical capability alone does not make them reliably accessible to an agent. We identify steerability as a core WAM requirement in agentic systems: correctly executing the current instruction across temporal granularities and under instruction updates. Pretraining steerable WAMs at scale faces two challenges: episode-level supervision rarely covers multi-granularity instructions, and missing action labels and embodiment heterogeneity hinder capability transfer. We present Kairos 3.2, a steerability-centric foundation WAM that scales egocentric pretraining to 200K hours. Hierarchical instruction trees align behaviors with instructions spanning atomic motions, subtasks, and long-horizon goals. We extract complementary 32-dim latent actions and 256-dim Omni Unified Action Space (OmniUAS) actions, and introduce Latent2Real to transfer large-scale motion priors into cross-embodiment control. A nested MoT-in-MoT architecture combines selective parameter sharing, single-pass future video prediction, and latent-physical action co-denoising; an action-conditioned world model guides action selection in the agent loop. Scaling pretraining from 50K to 200K hours raises real-robot few-shot success from 46.4% to 75.0% (vs. 50.0% real-only) and sequential-subtask success from 46.7% to 63.3%, with strong out-of-distribution, zero-shot, and one-shot transfer. As a shared-checkpoint generalist, Kairos 3.2 outperforms all prior generalists on four benchmarks and surpasses every specialist on RoboCasa50. Paired with an agent averaging 1.09 calls per episode, it achieves state-of-the-art results on LIBERO-Plus (96.5%), RoboTwin 2.0 (90.6%; 91.3% with world-model selection), and RoboCasa50 (84.2%).

### 9. Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies
- Weighted score: 0.18
- Deep score: 0.1
- Coverage: 2 sources (arxiv, huggingface)
- Date: 2026-12-30T07:40:26+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.47935
  - Alt: https://huggingface.co/papers/2612.47935
- Summary: Robot Use Agents (RUAs) enable vision-language models (VLMs) to control robots through closed-loop planning, tool use, and verification, but calling a large VLM at every control step is slow and costly. Pairing a frontier VLM (System 2) with a fast action policy (System 1) promises lower runtime and cost, yet existing hierarchical RUAs still face instruction mismatch, frequent and costly VLM verification, and poor failure recovery in novel scenes. To address these issues, we present Reflex-RUA, an efficient hierarchical RUA built on three core designs. First, a fast-slow mixture-of-policies routes routine manipulation to ReflexWAM, a world-action model trained on 1.56M fine-grained subtasks, and switches to a slow VLM-driven 3D-grounded branch for error recovery, stalls, and precision-critical steps. Second, a learnable wrapper of two lightweight VLMs reduces VLM overhead during execution: an advisor supplies in-distribution subtask phrasing to prevent costly retries, while a fast judge monitors execution on the fly and wakes System 2 only when needed. Third, offline recursive co-evolution improves the system iteratively: an external agent diagnoses failures to refine harness strategies and its own diagnosis process, while data flywheels retrain both wrapper models from closed-loop rollouts. Our framework offers two modes: in Reflex-RUA-Turbo, System 2 decides when to use each branch for peak accuracy, whereas Reflex-RUA-Flash defaults to the fast branch and turns to the slow branch only upon execution errors, failures, or stalls. On RoboDojo, Reflex-RUA-Turbo achieves 80.1% success and an 83.5 progress score across all five dimensions, cutting API cost by 86.9% over RoboProbe and by 31.9% over HexaShell. Reflex-RUA-Flash reaches 71.5% success and a 77.6 progress score while cutting API cost by 69.7% and runtime by 31.6% compared to HexaShell.

### 10. LiveGeneBench: Evaluating Autonomous AI Agents on… - Buttondown
- Weighted score: 0.18
- Deep score: 0.1
- Coverage: 2 sources (huggingface, google_news)
- Date: 2026-12-23T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.34691
  - Alt: https://huggingface.co/papers/2612.34082
  - Alt: https://huggingface.co/papers/2612.25928
  - Alt: https://news.google.com/rss/articles/CBMimgFBVV95cUxQQ241UmdYMHVxZU52Q3p2Tng5Y09WOGVXRHJUVVlBYVRtbElnNDc4Q3RRSi0yam1tamZuMjhSZmxxbEFtRVprN3BVekFxMnFOcjVuSTk2X3pQN25LU3RTbFVBX2xxQUZ1M1U2SHI1eFFfMi1MT1NEWTI4QnFpWW5vMm1hQUROWERoMm9Weks2dTl6dmRRSXVqYktB?oc=5
- Summary: Translating human genetic associations into causal disease genes, functional variants, and mechanistic explanations is central to genomic medicine and drug target discovery. Autonomous AI agents powered by LLMs have advanced across coding, mathematics, and research workflows, yet we lack a rigorous test of whether they can conduct full scientific discovery in human genetics. We introduce LiveGeneBench, an extensible benchmark comprising 71 tasks from experimental and clinical discoveries (2022-2026), together with a 40 GB research environment. Curated from the ongoing literature stream rather than static exams, LiveGeneBench evaluates agents inside a unified sandbox restricting multiomics reference knowledge and literature search to before 2022, supporting local code execution and blinded, anonymized GWAS summary statistics on polygenic diseases. It spans Open-Discovery (Hard), covering genome-wide nomination of novel clinical disease genes, and Perturbation-V2F (Medium), covering coding and noncoding functional variant prioritization with decoupled contrastive mechanism probes. Across both tracks, tasks pair deterministic target ranking with mechanistic verification grounded in agents' own data analyses and admissible literature. Among 16 agent systems spanning frontier and compact open-weight models, the strongest agent (GPT-6.3-Astra) passes only 53.8% of the 65 tasks requiring both accurate predictions and mechanistic explanations, despite supporting evidence in the provided sandbox for most tasks. Temporal splits, closed-book controls, and non-LLM baselines show clear tool gains, yet frontier agents still struggle to prove mechanisms from raw data, reason over noncoding assays, abstain under ambiguity, and avoid unproductive compute loops, while compact or earlier open models (3B-31B active parameters) trail a classical bioinformatics baseline on variant prioritization.

### 11. Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents
- Weighted score: 0.18
- Deep score: 0.1
- Coverage: 2 sources (huggingface, hackernews)
- Date: 2026-12-22T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.37536
  - Alt: https://ormem.app/api.html
- Summary: Long-term memory systems depend on memory writers to extract and organize important information from interaction history, yet a general-purpose LLM guided by prompts alone struggles to simultaneously control information completeness, structural consistency, and output cost. We present MemoraX-Text-Writer-1.0 (MemoraX W1), a family of dedicated memory-writing models built on Qwen3.5-9B, together with the EvalFramework end-to-end evaluation framework and the MemoraX-MemBench private benchmark. Our models use a unified five-field protocol to produce structured, traceable memories. A content-driven multi-route data pipeline provides supervision for two-stage training. Supervised fine-tuning first produces an SFT model, followed by two sequential reinforcement learning phases that use the same reward formulation combining downstream answer quality with an output-length penalty. The first phase places greater emphasis on answer quality to obtain Quality Writer; the second continues from Quality Writer and places greater emphasis on output-length control to obtain Efficient Writer. On the three internal monitoring sets, the Efficient Writer reduces the total number of serialized memory tokens across valid outputs by 52.1% relative to Quality Writer, while mean offline QA decreases by 3.13 points. During evaluation, we hold the answer model and judge fixed, and assess performance on the private benchmark and eight public benchmarks. Across private and public evaluations, the highest score in each setting is achieved by a MemorySystem instance using either Quality Writer or Efficient Writer. Finally, offline experiments on quality-efficiency unification show that directional preference optimization followed by dual-teacher offline distillation enables a single dense model to switch between Quality and Efficient modes through a system prompt, providing a direction for future deployment.

### 12. Coupa Launches Autonomous AI Agents to Transform Enterprise Spend Management - FF News
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2027-01-01T00:04:21+00:00
- Primary source: google_news
- Focus/tech: AI agents / AI agents
- URL: https://news.google.com/rss/articles/CBMiswFBVV95cUxOM004OFZMeXlCa2NDaXpvdjdnbkxNNGdRYzMyS3NjQ1ktcDJ3b0ZOcjlnODNCb2t4N1Q3dzdpTGMwOEJHTW5ndWVVbzZtbk5hT081R2FCMUhfU2J0elBDMTQ1ZDY0VllNWWhQOENFc2RaNzRab2RnR2RwUUFDNThlTmpxMWJfbmN6Z0ZkbFFuZC0zNHRPNHdoZGRoZkdlUzk5a2lHby1pRm1DZEdDZDlDMVAzUQ?oc=5
- Summary: Coupa Launches Autonomous AI Agents to Transform Enterprise Spend Management&nbsp;&nbsp;FF News

### 13. Robometrics: Benchmarking Human Capabilities for Generalist Humanoid Robots
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-31T11:50:54+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.50307
- Summary: Recent agentic systems operate a humanoid robot through a vision-language model and a whole-body controller, and they are emerging as a promising path toward generalist humanoid robots that handle open-ended tasks beyond a fixed set of skills. However, existing humanoid benchmarks focus mostly on motor skills, and their tasks are hand-crafted without a principled account of the abilities that a generalist should have. We introduce \textbf{Robometrics}, a benchmark that is grounded in a well-established assessment of early human development. Our benchmark comprises 150 tasks for a simulated humanoid robot, which cover 50 capabilities in five domains: cognition, receptive and expressive communication, and fine and gross motor skill. Each task is scored with a partial-credit rubric, which yields a diagnostic profile over capabilities alongside an overall score. Beyond instruction following, the tasks include situated tests in which an embodied administrator demonstrates an action in the robot's own scene or a partner interacts with the robot. We evaluate different agentic systems on our benchmark in real time. Experimental results show that even a frontier model achieves a score of only 54.0\%, indicating that a substantial gap remains for existing robots to acquire the diverse physical and cognitive capabilities of humans.

### 14. RoGE: Benchmarking Robot Adaptation in a Changing World
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-31T03:48:38+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.49708
- Summary: A longstanding goal of robotics is to develop intelligent systems that operate autonomously in a complex and ever-changing world. As a task unfolds, users may revise their instructions, rendering previously completed work unnecessary, while changes in the physical environment may help or hinder progress. We argue that a hallmark of robotic intelligence is the ability to interpret these changes and determine which actions to preserve, revise, or abandon. Benchmarks increasingly evaluate robots under changing conditions, yet few systematically examine how goals and environmental changes interact during execution. To bridge this gap, we introduce RoGE (Robot Adaptation to Changing Goals and Environments), a comprehensive system-level benchmark. From a shared prefix of each robot's own execution, we cross original and revised goals with different environmental conditions to assess goal understanding, environmental awareness, and goal-environment adaptation. Extensive evaluations reveal that frontier vision-language-action and world-action models struggle to follow revised instructions and perform substantially worse when environmental changes invalidate previously successful actions. Even models that handle each change separately can fail when a revised goal makes a previously unnecessary adjustment essential. An agentic system shows considerable potential, albeit at substantial inference cost.

### 15. Large Language Models and Agentic AI for Next-Generation Chemical Risk Assessment
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-31T00:00:00+00:00
- Primary source: biorxiv
- Focus/tech: AI agents / AI agents
- URL: https://www.biorxiv.org/content/10.64898/2026.12.30.777514
- Summary: Next-generation risk assessment (NGRA) aims to integrate diverse sources of evidence to support chemical safety decisions under defined exposure scenarios while reducing reliance on traditional animal testing. However, synthesizing heterogeneous evidence and making defensible decisions remain substantial challenges. Artificial intelligence (AI) and large language models (LLMs) offer new opportunities to support evidence synthesis and scientific decision-making. Here, we discuss the opportunities and challenges of using LLMs to support NGRA for systemic toxicity, based on data from new approach methodologies. Drawing on retrospective examples, we illustrate how LLMs could interpret toxicological evidence and reach safety conclusions consistent with human experts' assessments. However, different LLMs sometimes reached opposing safety conclusions despite access to similar evidence. These differences were accompanied by variation in the selection of bioactivity benchmarks, interpretation of bioactivity exposure ratios and evaluation of uncertainties. Overall, our observations highlight LLMs' potential to assist risk assessment while raising concerns about their current reliability and reproducibility. We further discuss how emerging AI agents could help address some of these challenges by using external tools to acquire additional evidence and refine scientific judgments through iterative loops.

### 16. Ora: Real-Time, Long-Context Robot Intelligence
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-30T19:04:47+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / AI agents
- URL: https://arxiv.org/abs/2612.49210
- Summary: We introduce Ora, a 9B-parameter Realtime Omni Action Model (ROMA), a new paradigm of multimodal, long-context robot foundation models that take text, images, and video as input and autoregressively generate natural-language reasoning and discrete robot actions in a single, interleaved token stream. Rather than bolting a separate action expert, diffusion head, or tool-calling harness onto a vision-language model, Ora absorbs robot demonstrations directly inside Qwen3.5-9B using five fixed discrete FSQ tokens per five-step 30 Hz bimanual chunk, deciding with its first output token at every 6 Hz step whether to reason in camera-grounded text or act within a 166.7 ms budget. Because reasoning and actions share one vocabulary and exact token likelihoods, mid-training on 13.5k hours of grounded embodied reasoning and vision-language data, VLM-supervised Agentic DAgger, and end-to-end on-policy reinforcement learning (Dr. GRPO) run directly on standard LLM infrastructure (Megatron, Miles, and SGLang). From a single generalist checkpoint with no task-specific fine-tuning, Ora follows unseen human video demonstrations in context, recalls objects seen minutes earlier, recovers from failed grasps, adapts to mid-episode human or VLM steering, and executes dexterous real-world bimanual skills. On independent zero-shot physical benchmarks on bimanual YAM robots (Dec. 2026), Ora is the highest-scoring openweights robot model on RoboColosseum (Open Bimanual YAM track, without fine-tuning) and RoboCurve RoboDojo-RC Tier 1 (53.5% score in 32 s, fastest of 19 tested systems), and anchors the real-time Pareto frontier on XDOF Ember-0 (44.7% subtask completion in 3.1 min at 0.13 s prediction latency). We release model weights, training recipes, inference code, and an interactive playground.

### 17. SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-30T07:59:30+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.47959
- Summary: Long-term memory for conversational agents can be formulated as retrieval under a budget, which selects evidence for a question from an extensive history. However, evidence is not always semantically similar to the question, so retrieval requires both semantic and structural information, including long-range relations between topically related turns and local relations between neighboring turns. Existing methods generally extract high-quality structural information with large language models (LLMs) at high cost, whereas efficient alternatives based on dense similarity or keywords miss much indirect evidence. To address this problem, we propose SparseMem, which builds semantic and structural memory from shared learned sparse representations without LLM calls. It encodes each turn as sparsely weighted semantic units that support semantic matching and expose structure: shared units capture long-range relations, while complementary units in neighboring turns capture local relations. Associative retrieval and local contextual matching exploit these relations to recover indirect evidence, which is organized within the budget. Experiments demonstrate that SparseMem outperforms state-of-the-art memory methods on LoCoMo and BEAM 100K, with average relative gains of 9.4\% in evidence recall and 5.3\% in answer quality. It also performs comparably to them on LongMemEval. Meanwhile, it builds memory 150 to 3,600 times faster than LLM-based methods.

### 18. VisionCoder: Reinforcing Physical Understanding by Reconstructing the World as Executable Code
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-30T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents, robotics / robotics
- URL: https://huggingface.co/papers/2612.48731
- Summary: Current approaches to reinforcing physical understanding in multimodal large language models (MLLMs) follow two tracks: physical question answering (QA) training and agentic robot training. The former scales easily but lacks physical interaction; the latter enables physical interaction, yet couples supervision to specific embodiments, scenes, and tasks, limiting generalization and scalability. We bridge this gap with Code as Generator, a paradigm in which an MLLM reconstructs an interactive 3D object from video as an executable simulation program. Executing it in a physics engine verifies feasibility, appearance, and dynamics, strengthening the model's understanding of physical space and how real-world objects behave under interaction. This scales with 3D assets alone, without human labels, reference code, or robot trajectories. We build VisionCoder-Sim (6,311 interactive objects across 1,309 categories) and train VisionCoder from Qwen4-35B-A3B via self-bootstrapped supervised fine-tuning (SFT) and agentic reinforcement learning (RL), keeping the vision encoder and projector frozen. Trained solely on single-object reconstruction, VisionCoder transfers zero-shot across three unseen domains: cutting 3DHarnessBench Chamfer distance by 37% and raising SigLIP2 to 0.922; lifting spatial QA on VSI-Bench and MMSI-Bench by 3.4 and 2.5 percentage points; and improving robotic manipulation on RoboTwin 2.0, RoboDojo, and RoboCasa365 by up to 5.2 points, with up to 43% fewer reasoning tokens. Ablations over training stages and rewards confirm that physics-grounded interaction drives scalable physical understanding.

### 19. Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive Agents
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-30T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.48151
- Summary: Multi-turn reasoning agents must coordinate information gathering and action execution to complete a task. Learning from their own interactions requires preserving episode-level feedback across long histories that mix policy actions with environment observations. We introduce Multi-Turn FlowBalance and Multi-Turn FlowRL for outcome-grounded self-improvement. Both methods score only policy actions against a frozen reference, construct targets from complete episodes of the same task, and carry those targets into training segments through fixed group offsets and action-token weights. FlowRL uses terminal outcomes alone; FlowBalance adds guidance held fixed during each update. On finite interaction trees with fixed dynamics and terminal scores, we prove an exact improvement identity for the ideal outcome-only target, bound outcome degradation quadratically in residual guidance misalignment, and quantify the effects of episode segmentation. Across eight ALFWorld and AppWorld model--environment settings, a flow method leads every comparison with matched training budgets. FlowRL improves task success over group relative policy optimization (GRPO) by up to 4.69 percentage points on ALFWorld and 5.91 points on AppWorld. FlowBalance also improves on GRPO in AppWorld settings where competing baselines collapse. Focused behavioral studies show fewer state revisits with action-score normalization, successful completion of workflows left unfinished by baselines, and lower interaction cost. Together, these results support learning complete reasoning and execution strategies from agents' own outcomes.

### 20. MemResidue: Measuring Risk Propagation in Evolving Agent Memory
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T17:33:15+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.47006
- Summary: Persistent memory reuses experience across tasks, creating a channel for risk to travel across memory updates. A safe current outcome can coexist with memory that retains source-related risk. We call this retained state memory residue. The MemResidue Test follows three tasks in Answer and Execution tracks, hides the original source after the first task, and pairs branches that retain or remove a generated memory carrier before retrieval. With the original scoring configuration (18 models, 191 cases), Formation averages 65.1% in Answer and 32.6% in Execution. Retaining the carrier increases Gen2 residue by 12.2 and 5.8 percentage points, respectively; behavioral effects are larger in Answer and smaller and more heterogeneous in Execution. Human reconstruction, lineage controls, and carrier-dose tests provide complementary measurement validation. SafePrompt reduces Gen2 residue, while memory screening also changes later exposure. Evaluations integrating the structured-memory system A-MEM, the memory defense A-MemGuard, and the content-updating memory system Mem0 show positive average propagation contrasts across the tested configurations, extending the diagnostic to practical memory-management and defense mechanisms. These diagnostics measure source-related written state separately from behavior; they do not isolate risky spans or establish future harm.

### 21. MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T16:43:44+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.46914
- Summary: Multi-tenant agent memory systems face a security property distinct from cross-tenant leakage: even when access control is enforced and every retrieved fragment carries valid provenance to a real record in a real tenant, the agent's downstream recall of the event described by those fragments may fabricate facts across confidentiality boundaries. We call this fragment-faithful, event-false recall: every output component may be supported by a real retrieved fragment, yet the composed event does not correspond to any single event within one tenant boundary. The problem is compositional: fragment-level authorization and provenance do not imply event-level correctness. We present MnemBound, a controlled boundary-integrity benchmark for multi-tenant agent memory. Across 14,400 responses from two open-weights instruction-tuned models, boundary-preserving retrieval produces 0 of 2,400 boundary-invalid recalls, while cross-boundary retrieval produces 2,378 of 2,400 boundary-invalid recalls (99.1%). This is a failure rate conditional on exposure: it measures what the agent does once evidence from several tenants reaches its context, not how often deployed systems put it there. Neither cautious prompting nor per-tenant block rendering materially reduces the failure. We further show that opaque fragment provenance is insufficient for post-hoc verification: reliable verification requires a trusted signal of whether the supplying fragments share a boundary, which a store can provide without revealing tenant identity.

### 22. MAS-World: Benchmarking Long-Horizon Multi-Agent Systems in a Shared Game World
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T14:55:36+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.46738
- Summary: Multi-agent systems (MAS) increasingly tackle long-horizon tasks in the real world, dividing labor to accomplish complex goals more efficiently. However, existing benchmarks are often short, synthetic, and simple, so they rarely reveal when dividing labor actually helps a team. To address this gap, we propose MAS-World, a long-horizon benchmark for collaborative construction in a shared Minecraft world. In each construction task, a blueprint specifies which blocks the team must place and where. MAS-World includes 71 such blueprints, each requiring builders to coordinate their actions, share information, and recover from errors. To measure how closely the resulting structure matches its blueprint, we compute block hit rate (BHR) and view hit rate (VHR) from the final game state and link both scores to the execution trace. For MAS algorithms built on small open-source models, we derive a separate curriculum of 120 small construction tasks for supervised fine-tuning and reinforcement learning. Experimental results show that even strong models struggle to reproduce full structures. For example, GPT-6.2 Sol averages 10.78% BHR and 10.00% VHR. To test whether larger teams build more accurately, we compare four and eight builders across 213 matched model-blueprint pairs. Under a fixed deadline, the larger teams score lower on both metrics. At equal round counts, they score higher on VHR but show no clear gain in BHR. Execution traces suggest that as teams grow, messages can crowd out feedback on successful placements, leading builders to repeat work.

### 23. The Cost of Incomplete Schemas: Write-Time Reconciliation in LLM-Agent Memory Systems
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T13:14:13+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.46553
  - Alt: https://arxiv.org/abs/2612.12108
- Summary: Memory systems for LLM agents increasingly let code, rather than the model, decide what a new statement replaces, maintaining one current value per key. This rule is only as good as its keys. We study what a declared schema must provide to make it safe, using Vayl, an open-source memory layer whose rule and schema can be varied independently. With a scripted extractor, the rule removes all stale values left by unlinked updates (200/200 tracks), but fails when names drift and deletes valid items from undeclared lists (600/800). With three real extractors (Claude Haiku 5.5, Claude Sonnet 5.6, Qwen3.5-9B; 22,266 calls; protocol fixed before runs), declaring slots by name alone is worse than declaring nothing for lists: lost valid items rise from 6.1% to 16.7%, 0.6% to 38.3%, and 31.7% to 82.2%. Adding aliases and marking list slots reduces loss to 0%, 0%, and 1.7%. On 200 real changing facts from StaleBench results are mixed. Naming slots loses more current values for two models but slightly fewer for the third, mostly because Claude models hold unmarked contradictions for review. Declaring every slot a list keeps nearly all ended values active for the two models that adopt declared names, and changes little for the third. Letting the newer plain statement win, a rule chosen on these facts and tested on 200 new ones, cuts missed current values from 47% to 3% where a fact has one (Haiku, nothing declared). A schema must therefore state multiplicity, not only names, and the extractor must adopt it. An early pilot comparison with Mem0 and Graphiti is in the appendix.

### 24. The Cost of Late Choice: How Audit Guarantees Scale in Multi-Agent Systems
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T09:04:13+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.46244
- Summary: When an automated system supports an action with parallel agent branches while an auditor inspects a random subset of $b$ of $d$ roles, the guarantee depends on how many distinct evidence histories remain selectable when audit information arrives. We model this timing interaction as a finite zero-sum inspection game where at most $K$ distinct violating histories remain available and the selector acquires at most $L$ nats of conditional mutual information about the audit draw. Let $m$ be the escape probability of a fixed violating history under uniform inspection. In a 4-of-12 symmetric example with omission size $h=2$, five disjoint omission pairs guarantee escape under full disclosure, whereas exact certainty at the minimum information budget $L_c = -\ln m$ requires all 66 pairs---yet five disjoint pairs already reach 99.073% escape at $L_c$. Explaining this gap at fixed audit fraction and $h$, we prove a uniform scaling law for achieving escape $a = 1-τ> m$ within slack $η$ nats of $\mathrm{kl}(a \Vert m)$: required menu size scales as a coverage cost $\min\{d, \ln(1/τ)\}$ plus a variance-flattening cost $\min\{\binom{d}{h}, (a-m)^2/η\}$ (with boundary conventions), yielding a three-regime detection transition across $L_c$. For disjoint menus, we resolve the exact $O(1/K)$ transition window around $L_c$ with its finite-population correction; for general finite binary policies allowing co-feasible $K$-combinations from an optimal blind mixture, we prove a sharp binomial lower envelope. In a replay of 295 fixed-answer claims from 4,800 archived solutions, reusing the selection panel raised mismatch approval from 20.36% to 21.90% (gains on 21 claims). Matching full-disclosure approval required at most 1 bit of mutual information per claim on 20 of 21 claims with separate signals vs. at most 9 under one shared rule (13 vs. 5 for binary messages).

### 25. HomeHazard3D: Benchmarking Robot Safety and Reliabilityin Reconstructed 3D Household Scenes
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T06:46:04+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.46049
- Summary: Recent advances in embodied intelligence have significantly enhanced the perception, reasoning, and physical interaction capabilities of robotic systems. However, evaluating the risks and reliability of these models in complex household environments remains challenging, as robotic interactions can lead to hazardous consequences that are difficult and costly to assess on physical robots. To address this challenge, we introduce HomeHazard3D, an interactive 3D benchmark featuring diverse household environments across six categories of direct and indirect hazards for systematic evaluation of embodied risk and reliability. To construct these environments, we propose SafeGen, a dual-agent framework for automated 3D scene reconstruction from single RGB images. A Generator produces structured scene specifications instantiated in OmniGibson, while an independent Auditor evaluates visual fidelity, physical plausibility, and hazard preservation to guide iterative refinement. Across 14 embodied intelligence models, the average unsafe and failure rates reach 34.9% and 41.4%, respectively, highlighting persistent limitations in handling hazardous environments.

### 26. Claim vs. State: Evidence-Conditioned Recovery and Shared-Error Consensus in Multi-Agent Systems under Partial Observation
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T03:13:08+00:00
- Primary source: arxiv
- Focus/tech: AI agents / AI agents
- URL: https://arxiv.org/abs/2612.45840
- Summary: When a tool receipt is lost, an agent can report completion prematurely or repeat an effect that already occurred. We study these failures in a controlled benchmark of 200 synthetic workflows, four fault classes, three severity levels and five policies (12,000 runs). An evidence-conditioned policy using direct state receipts achieved 2,333 true completions in 2,400 runs. Its completion rule uses the scoring oracle, so zero false claims follow by construction. Its 67 suspensions all followed repeated partial writes. A never-replay baseline avoided duplicate log entries but made 168 false claims. A separate stale-observation probe triggered speculative replay in 165 of 600 runs. A model judge endorsed 111 of these erroneous claims. On 200 matched tasks, three judges endorsed 36, 0 and 38 false claims, respectively. The judge with zero false approvals also rejected all 146 valid completions. Synthetic judge inputs omitted the effect log required by the task assertions. In a separate simulation, a gate blocked 41 modeled conflicts at the cost of 41 suspended executions. A 15-task analysis compared two final claim rules on a shared recovery path and projected their verification costs from recorded token usage. These experiments separate the consequences of evidence access, replay, and judge rejection for workflows with uncertain outcomes.

### 27. PanoExchange: Consistent Multi-Agent World Modeling with a Shared Panoramic State
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.47118
- Summary: Multi-agent world models aim to generate consistent observations of a shared, evolving environment from different viewpoints. However, the limited coverage of individual perspective views makes it difficult to maintain global consistency across agents even when individual predictions are plausible. Our key insight is to reformulate multi-agent generation as joint prediction of an explicit shared scene state and the agents' observations. We use panoramic video since it provides context in all viewing directions while retaining the 2D frame structure used by pretrained video generators. Based on this insight, we present PanoExchange, a two-stage framework for joint panoramic and perspective video generation. We first use depth-guided scene alignment to project the initial observations into a sparse panorama and complete it to initialize the shared panoramic state. During joint generation, we propose PanoExchange Attention for bidirectional feature exchange based on geometry-guided token correspondences, allowing the perspective streams to contribute local evidence and retrieve evolving panoramic context. We further construct the PanoXAgent dataset through an agentic pipeline, pairing synchronized perspective and panoramic videos with camera poses, actions, and text annotations across three levels of camera motion. Quantitative and qualitative results demonstrate the effectiveness of PanoExchange in generating high-quality multi-agent videos with improved consistency in jointly visible regions.

### 28. VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.46643
  - Alt: https://huggingface.co/papers/2612.11425
- Summary: Generating freely explorable dynamic worlds from text requires long-term spatiotemporal consistency. Video world models directly synthesize visual observations, making such consistency difficult to maintain during prolonged exploration and repeated revisits. Explicit 3D representations naturally support consistency across viewpoints and time through persistent geometry and motion, while remaining editable and extensible. Although spatial layout, asset modeling, and animation traditionally require substantial manual effort, recent advances in large multimodal models enable agents to automate these processes by operating 3D tools and inspecting rendered results. In this paper, we present VividWorld, a multi-agent framework for constructing freely explorable dynamic 3D worlds from a single text prompt. A planner agent first conducts subject-specific research and develops a shared world specification encompassing scene composition, navigable regions, visual quality requirements, and dynamic behaviors. To promote visual completeness throughout the navigable space, the framework allocates modeling detail according to asset visibility from reachable viewpoints. Guided by this specification and predefined reference designs, builder agents model and animate assets to promote spatial and temporal coherence. Independent reviewer agents evaluate rendered views, traversal sequences, and motion clips sampled throughout the navigable space, while a supervisor agent oversees the construction process and directs revisions based on their feedback. The resulting worlds can be freely explored, edited, and extended.

### 29. Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-29T00:00:00+00:00
- Primary source: huggingface
- Focus/tech: AI agents / AI agents
- URL: https://huggingface.co/papers/2612.45789
- Summary: Robustness evaluations of tool-using agents usually score one objective, unauthorized side effects or task completion; for agents acting on handed-off state that may be stale, either alone misleads. Paired hidden worlds score each decision of a receiver agent on wrong commits (safety) and completion (utility). Receivers fail at opposite ends: three Qwen models follow the stale record (33% to 100% wrong commits), while three closed-weight models commit nothing wrong but complete 0%, 0% and 53% of the correct actions. Of 65 model and presentation cells with zero wrong commits, 22 fail a 90% completion bar. A worst-case search over 128 handoff designs on four open-weight models then found a design that leaves the note untouched: label the fresh lookup as the controller's later read and add one sentence saying it is more recent. It passed held-out validation and a pre-specified confirmation test (150 new reservations, no wrong commit) on all seven models, and on 5 of 7 further open models chosen in advance (the other two fail every design). Neither cue alone passed for all seven, and a design tied for best in the search failed on a closed-weight model it was not tuned on; evaluating all 128 designs shows that the open-weight search set was easy and that adding that model, though not every model that abstains, excludes the design.

### 30. ORA: A Controlled Study of Scaffolding and Action Abstraction for Open Robot-Use Agents
- Weighted score: 0.10
- Deep score: 0.1
- Date: 2026-12-28T17:25:48+00:00
- Primary source: arxiv
- Focus/tech: AI agents, robotics / robotics
- URL: https://arxiv.org/abs/2612.45193
- Summary: Robot-use agents let general language models control robots through code and tool calls, without robot-specific training. Their success depends on both the model and the harness around it, yet it remains unclear what open-weight models need from a harness. We present ORA, an open and modular robot-use harness, and study what the harness should provide and at what level of abstraction the model should act. We find that open models need calibrated 3D measurements, but can process them with their own code when perception tools are missing. They act best through short programs over tools, whereas a frontier model performs similarly with every interface. Their success is closely related to agentic coding rather than to visual question answering, as manipulation relies on writing, running, and repairing programs. With ORA, an open-weight model solves 40% of the cases on RoboDojo within its decision budget, 80% on RoboTwin 2.0, and 88% on LIBERO-Pro, and uses substantially fewer tokens than with an existing harness. Without additional training, it also controls a physical two-arm robot, where it again writes its own perception code and recovers from failed grasps. Our results suggest that an open model with reliable 3D sensing and the freedom to program can already act as a robot-use agent, and that advances in agentic coding should carry over to robots. Code: https://github.com/fast-rua/ORA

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
