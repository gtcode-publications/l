---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-research
date: '2026-12-14T00:16:23.290284+00:00'
exported_at: '2026-12-14T00:16:25.636615+00:00'
feed: http://bair.berkeley.edu/blog/feed.xml
language: en
source_url: https://bair.berkeley.edu/blog/2026/12/02/peel
structured_data:
  about: []
  author: ''
  description: A two-stage framework that combines force-aware imitation learning
    with preference-based finetuning, so a robot can peel produce with a real kitchen
    knife.
  headline: 'How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human
    Preference'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://bair.berkeley.edu/blog/2026/12/02/peel
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 'How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference'
updated_at: '2026-12-14T00:16:23.290284+00:00'
url_hash: eab9090ccc5cd6fa4965bd5703b00de2973c4678
---

Work from CoRL 2026, presented at the poster session.







Many essential robotic manipulation tasks â ranging from food preparation to surgery and craftsmanship â remain stubbornly out of reach for autonomous systems. What makes these tasks so difficult?

Unlike standard operations (e.g. pick-and-place) where success is binary, tasks like peeling a potato are characterized by contact-rich, force-sensitive dynamics and defined by implicit success criteria. In these domains, the notion of âsuccessâ is continuous and highly subjective (e.g. smoothness of motion, aesthetics of peel). The difficulty of collecting high-quality demonstration data and explicitly engineering a reward function for these fine-grained tasks thus presents a massive challenge for robot learning.

In our recent paper â
[âHow to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preferenceâ](https://toruowo.github.io/peel/)
â we tackle this challenge using peeling with a real kitchen knife as a representative example. We introduce a two-stage learning framework that combines force-aware imitation learning with preference-based finetuning, enabling a robot to peel various produce with over 90% success rates and remarkable zero-shot generalization capabilities.

[![
](https://bair.berkeley.edu/static/blog/peel/teaser.jpg)](https://bair.berkeley.edu/static/blog/peel/teaser.mp4)

## A Simple Idea: Learn Physics First, Then Learn Taste

Our key idea is straightforward: first learn how to
*do*
the task, then learn what
*good*
looks like.

We implement this as a two-stage learning framework that cleanly decomposes the problem: learn complex contact dynamics from demonstrations, and subjective task quality from human preferences.

![The two-stage framework: imitation learning of a base policy, then preference-based finetuning with a learned reward model](https://bair.berkeley.edu/static/blog/peel/pipeline.png)

### Stage 1: Learn the Physics (Imitation Learning)

For this task, we use a 7-DoF Kinova Gen3 arm equipped with impedance control to safely handle the complex contact dynamics. A custom-designed mount holds a standard kitchen knife at the end-effector. To provide the policy with rich contextual information, we attach a 6-axis force-torque sensor to the wrist, as well as two wrist cameras pointing directly towards the knife and the produce.

First, we want the robot to acquire a robust, general baseline behavior. We collect a small number (50~200) of human demonstrations of peeling using the robot arm. By integrating visual, proprioceptive, and force-torque sensor streams, we train a base diffusion policy via imitation learning. Using a relative end-effector trajectory for proprioception and featuring the raw visual inputs enable the base policy to better generalize across produce variations. This initial imitation learning phase allows the robot to learn the fundamental motions and force modulation required to safely interact with the produce and reliably execute the peeling motion.

[![
](https://bair.berkeley.edu/static/blog/peel/apple0.jpg)](https://bair.berkeley.edu/static/blog/peel/apple0.mp4)

### Stage 2: Learn What âGoodâ Means (Preference-Based Finetuning)

While the base policy learns to peel, it doesnât necessarily understand the quality of the peel. Specific parameters like peel thickness can be measured objectively, but factors like peel smoothness or visually appealing results require holistic human judgment.

To bridge the gap between raw sensor data and perceived task excellence, we ask human annotators to evaluate complete peeling episodes on a Likert-type scale based on overall visual fidelity. We use this qualitative human feedback, combined with quantitative task metrics (e.g. peel thickness per step), to train a reward model.

[![
](https://bair.berkeley.edu/static/blog/peel/qual.jpg)](https://bair.berkeley.edu/static/blog/peel/qual.mp4)


Peeling quality varies across complete episodes: cuts can miss the peel or produce strips of different lengths and thicknesses. Human ratings help the reward model capture these differences.

Finally, we freeze our base diffusion policy and learn a residual policy that predicts fine action corrections guided by the learned reward model. This effectively aligns the robotâs behavior with human notions of task quality.

[![
](https://bair.berkeley.edu/static/blog/peel/potato2.jpg)](https://bair.berkeley.edu/static/blog/peel/potato2.mp4)

## Results: Capable and Generalizable Peeling Policies

With only 50~200 demonstrations per produce, our system achieves over 90% average success rates across challenging items including cucumbers, apples, and potatoes. Crucially, the preference-based finetuning stage improves performance by up to 40% over the base policy alone.

Our policies also generalize zero-shot in two distinct ways:

**1. Robustness to In-Category Variations**

Produce is inherently diverse. For produce types seen during training (e.g. apples), our policy successfully generalizes to novel start poses and diverse instances with varying sizes, geometries, compliance levels, and surface textures. The policy dynamically adapts its forces and motions to maintain a consistent peel.

**2. Zero-Shot Cross-Category Generalization**

What happens if we take a policy trained only on apples and test it on a potato or a cucumber? Without any further training or supervision, we subjected our system to substantial domain shifts in geometry and mechanical properties. Surprisingly, the learned policies exhibit remarkable transferability. They maintain stable contact, adaptive force modulation, and consistent task execution across entirely novel produce classes, maintaining over 90% success rates.

[![
](https://bair.berkeley.edu/static/blog/peel/ood.jpg)](https://bair.berkeley.edu/static/blog/peel/ood.mp4)

## Looking Forward: The Shift from Task Completion to Task Quality

Our empirical findings point to a broader pattern for learning fine-grained manipulation: imitation learning â reward modeling â preference-based finetuning (alignment). This decomposition bears a striking conceptual resemblance to recent trends in large language models, where pretraining is followed by instruction tuning and reinforcement learning from human feedback (RLHF).

For robots to operate effectively in human environments, we must move beyond the binary question of whether a task has been completed, toward a nuanced evaluation of how the task is performed. However, in physical domains, reward functions are severely bottlenecked by complex contact dynamics, partial observability, and the high cost of errors (which can irreversibly damage objects or the environment). By allowing humans to directly express comparative judgments over outcomes, the role of the human shifts from that of a reward designer to that of an evaluator. This is a vastly more intuitive and scalable interaction paradigm for tasks where quality is difficult to formalize but easy to recognize.

Despite these promising results, several exciting challenges remain open for the community:

* Data Efficiency: Our approach relies on a nontrivial amount of human preference data. How can we reduce the human-in-the-loop bottleneck?
* Passive Preference Learning: Can preferences be learned without explicit human annotation, for example passively from large-scale, unstructured video data?
* Long-Horizon Credit Assignment: Scaling this framework to highly compositional tasks introduces complexity in assigning credit across extended, multi-step sequences of actions.
* Autonomous Exploration: Integrating preference-based alignment with autonomous exploration will be critical for enabling continual, unsupervised improvement in real-world settings.

The central insight, however, is clear: progress in robotics will increasingly depend not just on learning effective control policies, but on aligning those policies with human intent. The future of robot learning lies not merely in learning to act, but in learning to act well.

## About this post

Based on the paper
[âHow to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preferenceâ](https://arxiv.org/abs/2603.03280)
by Toru Lin, Shuying Deng, Zhao-Heng Yin, Pieter Abbeel and Jitendra Malik.

## Paper and links

* [Paper](https://arxiv.org/abs/2603.03280)

  arxiv.org
* [Project page](https://toruowo.github.io/peel)

  toruowo.github.io
* [Code](https://github.com/ToruOwO/how-to-peel)

  github.com
* [Authors' thread on X](https://x.com/ToruO_O/status/2117795537256849872)

  @ToruO\_O

## Citation

```
@article{lin2026how,
   author={Lin, Toru and Deng, Shuying and Yin, Zhao-Heng and Abbeel, Pieter and Malik, Jitendra},
   title={How to Peel with a Knife: Aligning Fine-Grained Manipulation with Human Preference},
   journal={arXiv:2603.03280},
   year={2026}
}
```