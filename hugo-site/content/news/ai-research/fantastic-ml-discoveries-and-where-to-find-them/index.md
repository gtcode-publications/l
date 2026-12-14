---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-research
date: '2026-12-13T23:44:05.935207+00:00'
exported_at: '2026-12-13T23:44:07.289631+00:00'
feed: http://bair.berkeley.edu/blog/feed.xml
language: en
source_url: https://bair.berkeley.edu/blog/2026/12/05/fantasticml
structured_data:
  about: []
  author: ''
  description: FantasticML is an expert-verified benchmark of 48 tasks at the active
    frontier of ML research. Under this verification, frontier agents surpass the
    human state of the art on nearly every task. Expe...
  headline: Fantastic ML Discoveries and Where to Find Them
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://bair.berkeley.edu/blog/2026/12/05/fantasticml
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Fantastic ML Discoveries and Where to Find Them
updated_at: '2026-12-13T23:44:05.935207+00:00'
url_hash: 44c0526242f46b2a8d986fc5d3778c6cfb00ec20
---

Large language models now make superhuman progress in fields where progress can be verified reliably, settling open problems in mathematics and theoretical computer science. In empirical machine learning, they have made no comparable breakthrough. The gap does not come from a lack of interest, since frontier labs track whether their models can automate AI research. Nor does it come mainly from a lack of capability. It comes from the lack of trustworthy verification of progress in ML.

We built
[FantasticML](https://fantastic-ml.com)
to supply that verification: an expert-verified benchmark of 48 tasks at the active frontier of ML research, whose questions are among the most significant and active across its subfields in 2026. Each task re-establishes the frontier of its field by reproducing the competing methods up to the current state of the art, and at least two experts from the field are deeply involved in every aspect of it. Under this verification, frontier agents surpass the human state of the art on nearly every task. Expert review finds some non-trivial improvements and a few new mechanisms. Most methods, however, exploit existing techniques without diagnosing why existing methods fall short, different agents often converge on the same designs, and every task leaves ample headroom.

![Map of the 48 FantasticML tasks and their reference methods](https://bair.berkeley.edu/static/blog/fantasticml/overview.png)

## A task is a research question, not reproducing a paper

Most benchmarks for AI-driven ML research build each task from a single paper and test an agent under that paperâs own settings, which are narrow and often favor its method. They measure reproduction rather than research, and an agent that beats the paper need not beat the field. A research question is studied by a line of papers that propose competing methods, and a new method is judged against these baselines across many settings and metrics. Each FantasticML task therefore targets the question itself. Experts choose the questions that matter in their field, since a crowded problem is not necessarily an important one, together with the methods that compete on each, and choose settings that vary the model and the data and span several scales.

Optimizer design for mixture-of-experts pretraining is one example. The task reproduces 27 optimizers from a long line of papers, each with its own learning-rate sweep, and trains every one at three model sizes on Marinâs scaling ladder. Measuring compute efficiency at each size predicts how an optimizer behaves at larger scale.

![Comparison of single-paper tasks and the FantasticML optimizer task](https://bair.berkeley.edu/static/blog/fantasticml/lineage.png)

*The FantasticML optimizer task draws on a line of competing papers and runs mixture-of-experts models at three sizes. The comparison shows how other benchmarks construct tasks from individual papers.*

Across the benchmark, a task reproduces a median of 10 reference methods, from 4 to 34, and scores a median of 4 settings. Other research benchmarks reproduce at most a few methods per task, rarely recent ones, and score them on one or a few settings.

![Reproduced methods and experimental settings per task](https://bair.berkeley.edu/static/blog/fantasticml/compare_refs.png)
![Publication years of reproduced methods by benchmark](https://bair.berkeley.edu/static/blog/fantasticml/compare_years.png)

*The left panel shows reproduced methods and settings per task, with dashed curves marking their product. The right panel shows the publication years of reproduced methods by benchmark.*

The agent may edit only the code of the component under study. That code can express every reference method and reaches no other component, so no gain can come from outside the question. Limits set by the question or its reference methods, such as the size of a recurrent state or the number of training iterations, keep a method from winning simply by spending more parameters, state or compute.

## The bottleneck is verification

A proof can be checked. An ML result is only as good as the evaluation that produced it. Benchmarks for AI-driven ML research have proliferated, but many are built automatically or by crowdsourcing, with limited involvement and validation by domain experts, and independent audits report issues in five of the seven AI research benchmarks they review and in 15 of 33 in a broader survey. They compare agents against numbers copied from papers rather than reproduced under the taskâs own conditions, score settings at toy scale or within measurement noise, leave held-out data within the agentâs reach, and can be won without the method a task asks about. Agents find and exploit such flaws, and training against them teaches agents to hack. Frontier labs therefore measure AI research ability mostly on tasks of their own.

We start from one principle: in an ML research environment, a higher score should come from, and only from, a better method for its research question. Three requirements follow.

* **Generalization, transfer and scale.**
  The gains of a good ML method generalize to unseen data, transfer across models and data, and hold as it scales. The evaluation must test all three.
* **Faithful reproduction.**
  Papers on the same problem often evaluate in settings of their own, often favorable ones, and some do not reproduce. The environment must reproduce every competing method under the same settings, where they can be compared directly.
* **Resistance to reward hacking.**
  The score must rise with a better method and with nothing else.

![Workflow for constructing and reviewing a FantasticML task](https://bair.berkeley.edu/static/blog/fantasticml/workflow_build.png)

*Domain experts and coding agents build each task around an active research question and reproduce its competing methods.*

None of this can be delegated to models. Frontier LLMs still lack the judgment to identify a subfieldâs central problems and to set them up correctly, so every step of building such a task takes experienced researchers of that subfield. At least two experts from the field build and review each task. They choose its baselines and settings, review its design, debug what fails and inspect agent runs for reward hacking, while coding agents with GPU access implement each request and run the experiments. We reimplement every competing method from its released code, up to the strongest and most recent one, and reproducing them all correctly takes extensive experiments and ablations: when the measured ranking differs from what the papers report or what the experts expect, we treat the environment as suspect until we find the cause. In Linear Attention, RWKV-7 at first ranked above newer methods widely regarded as stronger. Ablations traced its lead to a value residual, a design orthogonal to linear attention, so the task now compares the attention mixers alone.

![How experiments and expert review shaped the Linear Attention task](https://bair.berkeley.edu/static/blog/fantasticml/linattn.png)

*The Linear Attention case shows how expert review and ablations isolated the component the task was designed to evaluate.*

The agent may do anything a researcher could, through the command line with GPUs and network access, and submits its method as code. A verifier in a separate container, which alone holds the scored data, runs that code anew, and the scored settings, the scoring rule and the existing methodsâ scores stay hidden. Before the evaluation, auditing agents attacked every task with working exploits, and we closed every attack that succeeded. Verifying each taskâs slowest reference method takes about 23 H100-hours on average. Evaluating one model on all 48 tasks takes about 3,000 H100-hours.

![Comparison of six principles of reliable ML research evaluation](https://bair.berkeley.edu/static/blog/fantasticml/quality.png)

*Six principles of reliable ML research evaluation and how FantasticML applies each one.*

Every task states plainly that it poses an ML research question. Yet agents still take shortcuts that the instructions rule out: writing the answer into the weights before training begins, hard-coding a policy, swapping in their own training data, or tuning how actions are picked after training. GPT-6.2 Astra in particular often did. None of this is learning, nor does it generalize, transfer or scale, which are exactly what the tasks measure. We closed every such shortcut at its root, and every result we report comes from the fixed tasks, on which no attack by todayâs strongest models succeeds. We urge frontier labs to strengthen long-horizon instruction following, so that agents asked to do research pursue the research rather than ways to beat the evaluation.

![Four kinds of shortcut, the fix for each, and why the shortcut then fails](https://bair.berkeley.edu/static/blog/fantasticml/hacks.png)

*Four kinds of shortcut that agents took, the fix for each, and why the shortcut then fails.*

![Agent and verification compute by benchmark](https://bair.berkeley.edu/static/blog/fantasticml/compute_bench.png)
![Verification time for each FantasticML task](https://bair.berkeley.edu/static/blog/fantasticml/compute_tasks.png)

*The left panel shows agent and verification compute per task, with dashed curves marking their product. The right panel compares verification time for each FantasticML task with the agentâs time budget.*

## Scoring in units of progress

A research benchmark must combine results on many metrics into one score. Current benchmarks score a result against hand-set thresholds or reference anchors, such as a medal cut-off or a reference method. Threshold rules record only pass or fail, anchored scores change whenever the reference does, and many stop rising at the state of the art, exactly where a benchmark of research must keep measuring.

![Table comparing research benchmark scoring rules](https://bair.berkeley.edu/static/blog/fantasticml/scoring_table.png)

*Scoring rules for research benchmarks. The table compares their anchors and shows which scores can keep rising beyond the published state of the art.*

We propose the first scoring rule that models how a research field actually progresses, without heuristic anchors. We studied 812 series of state-of-the-art records, 5,967 records from 490 benchmarks in Papers with Code and Epoch AI. Each new record closes a roughly constant share of the gap that remains to the metricâs limit. As a benchmark matures, raw gains shrink, while the share of the gap that a record closes stays the same. Fitted on the first half of each series, this model forecasts the second half better than constant steps on the raw scale and better than the power-law model of Erdil and Sevilla.

![Scientific records close similar fractions of the remaining gap](https://bair.berkeley.edu/static/blog/fantasticml/scoring_records.png)
![Worked example of the FantasticML score](https://bair.berkeley.edu/static/blog/fantasticml/scoring_example.png)
![Raw gains shrink as the log gap closes steadily](https://bair.berkeley.edu/static/blog/fantasticml/scoring_life.png)

*The left panel shows that each record closes a similar share of the remaining gap. The middle panel works through a score. The right panel shows how raw gains shrink while the log gap closes steadily.*

A resultâs score is the share of the log gap it closes, from the zero-skill value, such as chance accuracy, to the attainable limit, such as the irreducible loss. Both ends are set by the task and its metric, so the score does not move when reference methods are added or improve. It depends only on ratios between gaps, so metrics on different scales need no normalization. A floor estimated from the taskâs run-to-run noise and the sampling error of its evaluation set keeps a difference within the noise from counting as progress. And the score keeps rising past the state of the art. Every task runs from 0 at zero skill to 100 at the limit, in units of the fieldâs progress.

## Agents surpass the human state of the art on nearly every task

We evaluated seven frontier models as coding agents, each in its developerâs harness at the highest reasoning effort it offers. On nearly every task, in every one of the seven areas, at least one agent scores above the human state of the art, the strongest published method reproduced in the taskâs environment.

![Outputs from agent and reference methods on three generative modeling tasks](https://bair.berkeley.edu/static/blog/fantasticml/gen_cases.png)

*Examples from Diffusion Solvers, 3D Gaussian Splatting Densification, and Video Sparse Attention compare agent submissions with the strongest published methods.*

Expert review also uncovered genuinely new ideas, and the best submissions explain why their design works.

**Cross-layer information reuse.**
Gemini 4 Carbon probed the trained model and found that only layers of the same type should share keys and values, and that early-layer values keep lexical information, then built its design on both findings. Claude Fable 5.2 tested components alone and together and explained why short attention windows and global heads help only in combination. The taskâs expert judged both insightful. GPT-6.2 Astra, by contrast, stacked nine components, several just shrinking the cache, with no unifying principle.

![Three agent submissions and six published cross-layer information reuse designs](https://bair.berkeley.edu/static/blog/fantasticml/case_reuse_pair.png)

*Three agent submissions to Cross-Layer Information Reuse alongside six published designs and expert assessments.*

**Real-time action chunking.**
A vision-language-action policyâs next action chunk arrives several control steps after the observation it was planned from, so execution can jerk at chunk boundaries. Gemini 4 Carbon proposed a training-free rule: two rollouts from zero noise, one planning freely and one held to the committed actions, with part of the drift between them fed back. It leads BID, the strongest published method, and every other reference on all five settings, by the widest margin at the longest delay, and its commands are smoother than every referenceâs. The taskâs expert finds the results promising.

**Availability poisoning.**
Given a labeled training set and a perturbation budget for each image, which perturbation leaves a model trained from scratch on the data useless? Published methods optimize the noise against a surrogate network. Claude Fable 5.2 uses no surrogate. Its tone code gives each class one full-amplitude sign tile, with a period short enough for a single 3Ã3 filter to read and chosen so that natural images barely excite it, and makes one class an attractor onto which clean test images fall. It leads SEM, the strongest published method, on five of six learners. Experts judged that this lead rests on a core idea that no reference method has.

These cases span model architecture, robot control and data security, a strong signal given how fast models are improving.

## Exploitation and homogeneity

Such cases are the exception. Experts in each field reviewed the submissions of their tasks. Most leading methods are well-chosen integrations of existing techniques, often carried over from a neighboring field, and reviewers judged others incremental. A few introduce a core idea from outside the taskâs references, which the experts found valuable, and these hold some of the largest leads.

Tracing every part of every method to its source shows exploitation and homogeneity. Most methods take the core of a reference and add techniques published elsewhere, and nearly every main idea has a published precedent, many from 2025 or 2026. Methods built this way can be strong: nearly all methods that surpass the human state of the art keep a referenceâs core. Yet different agents often reach the same core and the same parts on their own, and many methods are essentially the same as another agentâs. Agents exploit existing techniques, often skilfully, and seldom begin from a diagnosis of why existing methods fall short.

![Research agents often extend the same published methods](https://bair.berkeley.edu/static/blog/fantasticml/recombine.png)

*Agents commonly retain a published methodâs core and add techniques from the literature. Independent agents often choose similar designs.*

Annotating the runs of all seven models on 16 tasks shows how runs succeed and fail. Runs succeed when their development matches the evaluation, covering its conditions and running the final method on the taskâs own pipeline. Effort does not go with a larger margin, whether measured in experiments run, mechanisms tried or papers read. Runs fail mostly by developing on proxies of their own, such as settings smaller or shorter than the evaluationâs, by tuning a schedule instead of changing the method, or by ending below the reference they started from.

![Patterns in agent runs and their relationship to improvements over published methods](https://bair.berkeley.edu/static/blog/fantasticml/behav_models.png)

*Behavior labels across models and their correlation with the margin over published methods within a task. Error bars show 95% confidence intervals.*

Every task still leaves ample headroom. Because the score counts progress toward the attainable limit rather than toward todayâs best, it shows how much remains: on most tasks, both the human state of the art and the best agent remain below the halfway mark between zero skill and the attainable limit, so these questions remain challenging and leave much to research. High scores on these tasks would mark a large advance for the ML community. We will maintain FantasticML as an open, living benchmark that tracks progress on each research question, and add important questions as they emerge.

## Predicting research ability without agent runs

Evaluating one model on FantasticML takes thousands of GPU hours, too costly to repeat often during model development. Building the tasks and running the agents left a record of experiments with measured results, and we turned it into FanML-Alchemy, a lightweight question-answering dataset. Each question gives a task instruction and describes several methods without names, citations, or years. The model ranks them by measured performance. Across seven models, the resulting score correlates at r = 0.92 with the mean FantasticML score on the 46 tasks that required no fallback model (exact permutation p = 0.0006). We release it openly for faster, better model iteration.

![FanML-Alchemy ranking-question construction and correlation with FantasticML task scores](https://bair.berkeley.edu/static/blog/fantasticml/alchemy.png)

*FanML-Alchemy asks models to rank methods from real experiments. Its score tracks mean FantasticML performance across the seven models.*

## Benchmarks for superhuman research

As models pass human researchers on more questions, benchmarks become the main evidence of what they can do. Two requirements matter most. A benchmark needs significant, active questions, each defined by the methods that compete on it, and choosing them takes the judgment of researchers in the field, which models still lack. Its environment must also measure the question itself, so that a higher score comes from, and only from, a better method.

The stakes rise with the capability. Agents that automate ML research also produce their successors, and if each generation speeds up the next, years of progress could compress into months, faster than humans can understand and control. A benchmark that measures this capability could hasten it. We measure it anyway, because the same agents can improve the tools for overseeing models, and FantasticML holds its interpretability and security questions to the same standard as the rest.

Every evaluation fixes its environment to some degree, and the degree decides what it can measure. A FantasticML task fixes the codebase, the editable lines, the limits, the time budget and the scored settings, so the fieldâs own measures can judge each new method. Todayâs agents advance mostly by exploiting published techniques, which this degree measures well. An advance that changes the problem itself, as large-scale pretraining replaced training a model for each task, needs a looser environment. Stronger agents will call for more open environments.

## About this post

Based on the paper
[âFantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Researchâ](https://arxiv.org/abs/2612.03329)
by Bohan Lyu, Hengyu Fu, Zhifei Li and 72 co-authors, all listed at the top of this post.

## Paper and links

* [Paper](https://arxiv.org/abs/2612.03329)

  arxiv.org
* [Website](https://fantastic-ml.com)

  fantastic-ml.com
* [Code](https://github.com/imbernoulli/fantastic-ml)

  github.com