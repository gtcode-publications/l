---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-research
date: '2026-12-14T22:17:42.347271+00:00'
exported_at: '2026-12-14T22:17:43.775689+00:00'
feed: http://bair.berkeley.edu/blog/feed.xml
language: en
source_url: https://bair.berkeley.edu/blog/2026/12/13/fdfo
structured_data:
  about: []
  author: ''
  description: FDFO is an online RL algorithm for post-training flow-based image generators.
    It samples paired trajectories and pulls the flow velocity toward the more favorable
    image.
  headline: 'Finite Difference Flow Optimization: RL Post-Training for Flow-Based
    Image Generators'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://bair.berkeley.edu/blog/2026/12/13/fdfo
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 'Finite Difference Flow Optimization: RL Post-Training for Flow-Based Image
  Generators'
updated_at: '2026-12-14T22:17:42.347271+00:00'
url_hash: e533d4668b4bec0200eac50defe3c466901d9199
---

This post originally appeared on
[David McAllister's blog](https://mcallisterdavid.com/fdfo-blog/)
.







![Before training: Cat floating inside the international space station](https://bair.berkeley.edu/static/blog/fdfo/cat_before.png)

Epoch 0

![After training: Cat floating inside the international space station](https://bair.berkeley.edu/static/blog/fdfo/cat_after.png)

Epoch 50

Results from before and after our human preference RL post-training. No CFG is used in either image.

We set out to find a simple, grounded RL post-training method for diffusion image generators. We made a few observations about the structure of diffusion flows that lead to Finite Difference Flow Optimization (FDFO), a new online RL algorithm that reduces variance in the model updates by sampling paired trajectories and pulling the flow velocity in the direction of the more favorable image. In our experiments, FDFO converges faster, reaches higher rewards, and produces fewer artifacts than current solutions.

Diffusion models fit the distribution of their training data conservatively. This means they assign non-zero likelihood to images that are near the data manifold but not on it, resulting in a distribution that envelops the natural image manifold but produces many low-quality samples
[
[1](#fdfo-ref-1)
]
. This sort of smoothing isnât entirely bad, since it allows the model to generate unseen generalizations of training images, but it also produces the washed-out, artifacted outputs you get from a base model.

Left: the true data distribution (a fractal tree). Right: the conservatively fit distribution learned by a diffusion model, which assigns non-zero density to regions near but not on the data manifold.

Samples from Stable Diffusion 3.5 Medium without CFG or post-training.

This motivates the use of methods to sharpen the distribution. The dominant approach is classifier-free guidance (CFG)
[
[2](#fdfo-ref-2)
]
that concentrates mass toward higher-density modes at inference time. This gives you a knob to trade diversity for sample quality. But itâs a crude band-aid: you can adjust its strength but not the style or quality it imparts on the images, typically it results in an over-saturated look. RL-based post-training is an appealing alternative that produces the same useful tradeoff while steering the model toward reward-specified behavior.

## Why Apply RL to Image Generation?

In LLMs, RL post-training is a standard tool today. Pretraining produces a model with broad coverage but a loose, unfocused output distribution. Post-training techniques like RLHF
[
[3](#fdfo-ref-3)
]
and RLVR
[
[4](#fdfo-ref-4)
]
then tighten that distribution onto useful outputs, which has driven major wins in alignment and reasoning. In image generation, CFG analogously concentrates mass from a pretrained distribution into desirable regions. Because of CFGâs dominance, RL adoption in image generation has been slower than in language models. However, RL has recently been gaining popularity
[
[5](#fdfo-ref-5)
,
[6](#fdfo-ref-6)
]
since it can be steered with arbitrary rewards from learned models or human preferences.

It isnât obvious how to apply RL to diffusion and flow models. Standard RL machinery was built for domains where model likelihoods are easily accessible, but these are notoriously difficult to estimate in continuous flows. Most existing approaches work around this by forcing the flow into a Markov decision process (MDP) framework with ungrounded proxy likelihoods. A natural question is whether we can ascend the reward gradient, the stated goal of policy gradient methods, in a more flow-native way.

Previously, I (David) worked on applying policy gradients to flow matching for continuous control with FPO
[
[7](#fdfo-ref-7)
]
, and for this project I joined the NVIDIA Helsinki team, which has recently focused on analyzing and improving the pretraining recipe for diffusion image generators (EDM
[
[8](#fdfo-ref-8)
]
, EDM2
[
[9](#fdfo-ref-9)
]
). FDFO is a simple first step toward an improved recipe for RL post-training of image generators.

## Setup: Image Generator Post-Training

To introduce our method, letâs establish the pieces of our post-training loop. A flow matching
[
[10](#fdfo-ref-10)
]
model generates images by starting from random noise and taking a sequence of denoising steps to arrive at a clean image. Suppose we have a reward model, say, a vision-language model (VLM) that we ask
`Does this image match the caption [CAPTION]? Answer Yes or No.`
We can then use the likelihood of the âYesâ token as a scalar reward. Our goal is to update the flow model so that it produces images that score higher under this reward (i.e., match the caption). By optimizing this reward, weâre pushing the modelâs output distribution to concentrate on images that match the prompt, which is exactly the kind of distribution sharpening weâre hoping to get from post-training. This is natural to formulate as an RL problem.

A post-training epoch. Prompt and noise are sampled, the current flow model generates an image, a reward function scores it, and FDFO updates the model.

Background: The Denoising MDP

Currently, the most popular algorithm for RL post-training image generators is the denoising Markov decision process (MDP). Introduced in DDPO
[
[11](#fdfo-ref-11)
]
and adopted by Flow-GRPO
[
[12](#fdfo-ref-12)
]
and DanceGRPO
[
[13](#fdfo-ref-13)
]
, it casts the multi-step sampling process as an MDP, where each denoising step is a separate action. While sampling images (rollouts), stochastic noise is injected at each step. If the corresponding image scores well, the random perturbations along that trajectory are reinforced. This means pulling the flow toward the perturbations if the image received high reward and away if it received low reward.

![Comparison of Flow-GRPO (MDP approach) and FDFO (our method)](https://bair.berkeley.edu/static/blog/fdfo/mdp_vs_fdfo.png)

Illustration of differences between denoising MDPs (DDPO, Flow-GRPO) and our method. Our method provides consistent reward-ascending updates across the sampling chain. See the paper for more details.

Standard policy gradient methods like PPO
[
[14](#fdfo-ref-14)
]
require likelihoods for each action. In a flow model, the velocity at each step is continuous, and computing its exact likelihood under the flow is infeasibly expensive. The denoising MDP recasts each stepâs perturbation as a sample from a Gaussian, which provides a proxy likelihood for PPO. This is simple, but it doesnât reflect how likelihoods actually evolve under the flow (e.g., how the flow expands and contracts volume locally).

Credit assignment is also challenging under this formulation. When a trajectory leads to high reward, each perturbation along it gets reinforced, even though most were irrelevant to increasing reward. Much of the update is noise that pushes the flow in reward-neutral directions.

We decided to build an algorithm outside the denoising MDP framework and started by just looking for the most direct way to push a flow modelâs outputs toward higher reward.

## The Direct Approach

For now, letâs assume the reward is differentiable (weâll relax this later). Then, we can backpropagate through the VLM to get a gradient in image space. This represents the direction to shift the output image to produce greater reward. Flow models generate images through multiple denoising steps, each with its own predicted velocity, so we need to translate our image-space gradient into update directions for every velocity prediction along the sampling chain. The obvious way to do this is to backpropagate through the chain itself.

Itâs worth analyzing what the backpropagation is doing mechanically. Each stepâs Jacobian transforms the gradient one step backward through the chain. Composing all of them brings the image-space gradient all the way up to the initial noise.

The plot below shows this for a 2D flow, where we can visualize how different gradient directions transform along the chain. We sample an initial noise $x\_0$ and transport it to the data distribution (in this case, a fractal distribution) by integrating the flow step-by-step. A reward gradient (computed through a differentiable reward) is defined at the data sample and then carried up the sampling chain by multiplying by each stepâs Jacobian.

Existing methods
[
[15](#fdfo-ref-15)
,
[16](#fdfo-ref-16)
,
[17](#fdfo-ref-17)
]
have explored and refined variants of this for finetuning flow models, but problems remain. The gradient has to traverse up each denoising step via the chain rule. Each stepâs Jacobian stretches, squeezes and rotates the gradient in poorly controlled ways. By the time it reaches early steps, high frequencies are suppressed exponentially and some axes have exploded while others have vanished. Many of these effects cannot be seen in a 2D toy figure but make the optimization extremely difficult on real image generators. Also, this assumes access to a differentiable reward model, which is a subset of the general RL case. In practice, this rules out rewards extracted from the real world, including human feedback.

The chain of Jacobians is useful despite its flaws, since it gives us update directions for the velocity at every step, which we can train into the model. We propose a simple approximation that produces these per-step updates while avoiding the gradient problems, based on the following observations about the geometry of the optimization and underlying flow:

1. **An update doesnât have to exactly match the gradient to be useful.**
   More precisely, a valid ascent direction is any direction at an angle of less than 90Â° from the true gradient, i.e., it lies in the same half-space. These ascent directions will still locally improve the reward, albeit less than the steepest direction. In fact, itâs a standard practice to update along directions that deviate from the true gradient even when itâs available. Adam rescales the gradient per-coordinate, while Muon rebalances its principal components. Both lead to better optimization properties than naive SGD.
2. **Flow matching models are tuned to produce flows with minimal curvature,**
   since those require fewer steps at inference time. This straightness property is useful for us. Intuitively, if the flow is straight, then a gradient computed on the final sample will be a valid ascent direction for intermediate steps along the trajectory. Mathematically, this corresponds to the Jacobian of the flow being positive semi-definite: it can stretch and scale, but it doesnât rotate a gradient more than 90Â°. Optimal transport flows, the theoretical ideal, have exactly positive semi-definite Jacobians. While learned flows arenât equivalent to optimal transport, it is still a reasonable approximate mental model.

## A Simple Alternative

This motivates a simple alternative: instead of backpropagating through the sampling chain, just copy the image-space gradient up to all earlier steps. The argument from the previous section suggests this is a valid direction at each step, as long as the flow isnât too rotational. Here we show the backpropagated gradient next to a simple copy:

Perhaps surprisingly, we find this works better than the exact backpropagated gradient. The copied gradient is biased, but it has dramatically better conditioning. It preserves the full frequency spectrum at every step, providing a clean image-aligned training signal, just like in pretraining. Our ablations confirm this. Using the true reward gradient applied uniformly to all steps (light brown in the figure below and row I in paper figure 8) performs comparably to our full method. However, backpropagating that gradient through the sampling trajectory (dark brown, row J figure 8) is significantly worse.

## Extending to Non-Differentiable Rewards

Everything so far still requires a differentiable reward model to compute the image-space gradient. We want to make our method compatible with any scalar reward, including human feedback, external tools and black-box metrics, which is the general RL scenario.

So far, weâve assumed that the reward is differentiable. To handle any scalar reward, we use a simple mechanism: generate a pair of images from the same starting noise but introduce stochasticity during sampling so that they diverge into two similar, counterfactual images.

![Paired counterfactual images from shared noise](https://bair.berkeley.edu/static/blog/fdfo/image_pair.jpg)

A pair of counterfactual images generated from the same initial noise with slight stochasticity. The two images share overall composition but differ in their details. We can estimate a reward gradient direction by comparing them head-to-head.

One image typically yields a higher reward than the other. The difference between the two images, weighted by their reward difference, gives us a direction that points from the worse image toward the better one. This is effectively a finite difference that tells us how reward varies along the direction the two images differ. We use this as our update direction and apply it uniformly across the flow, just as we did with the differentiable reward gradient. The paper analyzes this more rigorously, but the method itself is as simple as that.

FDFO Algorithm

1. Sample two images from the same initial noise with slight stochasticity.
2. Evaluate the reward for each image.
3. Multiply the image difference by the reward difference.
4. Update the model's velocity prediction toward this direction at each noise level.

## Highlighted Results

We tested FDFO by post-training Stable Diffusion 3.5
[
[18](#fdfo-ref-18)
]
on three rewards: PickScore
[
[19](#fdfo-ref-19)
]
, VLM alignment, and their combination. PickScore is the easiest to optimize and both methods do well. VLM alignment is a noticeably harder reward, however, and FDFO pulls ahead significantly. On VLM alignment and the combined reward, FDFO reaches reward levels that Flow-GRPO
[
[12](#fdfo-ref-12)
]
is unable to attain.

Reward convergence curves (adapted from Fig. 2 in the paper). FDFO (blue) converges faster and to higher reward than Flow-GRPO (red) across all three reward types. Use the tabs to switch between Combined, PickScore-only, and VLM-only reward. Hover for exact values.

The quality of training also differs. Flow-GRPO periodically produces grid-like artifacts during extended training which fade in and out but can be severe. We donât observe these with our method, even after equally long training. Flow-GRPO also shows consistent style drift across prompts, which we attribute to its noisier updates causing random mutation in reward-irrelevant dimensions.

Before post-training, the base modelâs output quality without CFG is poor. Enabling CFG dramatically improves alignment and quality, which is why itâs standard practice. After post-training with our method, the model produces high-quality, well-aligned images on its own, without CFG. Re-enabling CFG at that point mainly reduces diversity and introduces the characteristic high-contrast look, with debatable benefit. Interestingly, our method reaches similar reward levels regardless of CFG scale.

**(a)**
Original model, no CFG

**(b)**
Original model, CFG enabled

**(c)**
80 epochs of post-training, no CFG

**(d)**
80 epochs of post-training, CFG enabled

Prompt:
*"A cat wearing ski goggles is exploring in the snow."*
**(a)**
Without CFG, the original model has high diversity but poor quality and alignment.
**(b)**
Enabling CFG flips those axes.
**(c)**
Our RL post-training achieves similar diversity and alignment with more detail.
**(d)**
Enabling CFG simplifies images and reduces diversity slightly.

Independent metrics support these findings. OneIG-Bench
[
[20](#fdfo-ref-20)
]
has its own prompt alignment metric, so it measures the same goal without being directly hackable by the RL. Here, the combined reward significantly outperforms PickScore alone, and FDFO outperforms Flow-GRPO under both. HPSv2
[
[21](#fdfo-ref-21)
]
human preference scores tell a similar story, with the combined reward and FDFO coming out on top. Across all rewards, RL post-training consistently reduces output diversity, just as CFG does. Both are trading diversity for alignment and quality. The difference is that RL gives you full control over this tradeoff through reward design.

## Grad Student Reward Function

Everything so far has used VLM rewards, which tend to prefer a very âAIâ look when you ask them to score images quality. We wanted to try something more interesting: human preferences, directly on-policy.

![Screenshot of the FDFO human feedback interface](https://bair.berkeley.edu/static/blog/fdfo/human_reward_interface.jpg)

Screenshot of the simple interface used to compare each pair of generated images for interactive RL.

FDFO is well-suited to this. It doesnât require differentiable rewards, and humans arenât differentiable. Itâs on-policy and sample-efficient, so you can watch the model respond to your feedback in near real-time. And because the method already compares pairs of images, it maps naturally onto a simple UX: show the rater two images at a time, and let them pick the better one.

We built a simple web GUI that generates a batch of image pairs, lets the user select their preferred image from each pair (or indicate no preference), and then trains on the batch for about 30 seconds before serving the next round. Starting from Stable Diffusion 3.5 Medium with a LoRA
[
[22](#fdfo-ref-22)
]
adapter and no CFG, we ran 50 epochs of this, which took about four hours for training and labeling on a single node. The images began as expected for a base model without CFG. That is, washed out and with poor structure. Over the epochs, they evolved into sharp, realistic images that adhered to the prompt. I tend to prefer a photorealistic style, and the model learned to match that. The videos below show seed-matched generations across the 50 training epochs.

[
](https://bair.berkeley.edu/static/blog/fdfo/video_little_prince.mp4)

The little prince and the fox

[
](https://bair.berkeley.edu/static/blog/fdfo/video_owl_books.mp4)

Friendly owl on a pile of books

Each video fixes the initial sampling noise and shows how the resulting image changes over RL training time.

One practical finding from this experiment: updating the model uniformly at all noise levels is important. It allows the RL to correct both low-frequency structure (composition, layout) and high-frequency detail (textures, sharpness) simultaneously. We observed this with VLM rewards too, but it showed up much more prominently with this higher quality reward signal. Here are some enlarged images where you can see details added during post-training:

![Before training: Tall giraffe](https://bair.berkeley.edu/static/blog/fdfo/giraffe_before.png)

Before

![After training: Tall giraffe](https://bair.berkeley.edu/static/blog/fdfo/giraffe_after.png)

After

![Before training: Disheveled owl on a pine tree](https://bair.berkeley.edu/static/blog/fdfo/owl_before.png)

Before

![After training: Disheveled owl on a pine tree](https://bair.berkeley.edu/static/blog/fdfo/owl_after.png)

After

Selected images generated from the same seed for the base model (left) and RL post-trained model (right).

What made this work well in practice was the on-policy RL loop: at every step, I was looking at what the current model actually produces and nudging it in the direction I preferred. The modelâs outputs improved visibly between rounds, which made the process feel manageable even over hundreds of decisions. This kind of iterative shaping of a modelâs output distribution is one of the things RL is uniquely good at. In total, this required labeling just 3,200 pairs of images and imparted a visual style on the model that matched my preferences. Itâs exciting to think about how this could be extended to shape a modelâs aesthetic at scale, or even personalized to individual users.

## Takeaways

Our main takeaway from this project is that the structure of the generative process matters for how you do RL on it. We found that working with this structure rather than against it led to a simpler algorithm that performs better.

A specific instance of this: policy gradient methods rely on the gradient of the log-likelihood, not the likelihood itself. Likelihoods are notoriously hard to estimate in flow models, so we decided not to try. This opened up a more direct path to the reward gradient. We suspect there are more wins like this, where the properties of flows make certain things easier than the imported RL framework assumes.

There are still important open questions. Retaining diversity during RL optimization is difficult, and KL regularization isnât a satisfying solution. Also, aspects of image quality not covered by the reward can quietly degenerate, so making rewards comprehensive enough to avoid early stopping is a challenge in its own right. We see FDFO as a clean starting point for working on these problems.

## References

1. Tero Karras et al.
   [Guiding a Diffusion Model with a Bad Version of Itself](https://arxiv.org/abs/2406.02507)
   . 2024.
2. Jonathan Ho, Tim Salimans.
   [Classifier-Free Diffusion Guidance](https://arxiv.org/abs/2207.12598)
   . 2022.
3. Long Ouyang et al.
   [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155)
   . 2022.
4. DeepSeek-AI et al.
   [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948)
   . 2025.
5. Chenfei Wu et al.
   [Qwen-Image Technical Report](https://arxiv.org/abs/2508.02324)
   . 2025.
6. Z-Image Team et al.
   [Z-Image: An Efficient Image Generation Foundation Model with Single-Stream Diffusion Transformer](https://arxiv.org/abs/2511.22699)
   . 2025.
7. David McAllister et al. Flow Matching Policy Gradients. CoRR, 2025.
8. Tero Karras et al. Elucidating the Design Space of Diffusion-Based Generative Models. Proc. NeurIPS, 2022.
9. Tero Karras et al. Analyzing and Improving the Training Dynamics of Diffusion Models. Proc. CVPR, 2024.
10. Yaron Lipman et al.
    [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747)
    . 2023.
11. Kevin Black et al. Training Diffusion Models with Reinforcement Learning. Proc. ICLR, 2024.
12. Jie Liu et al. Flow-GRPO: Training Flow Matching Models via Online RL. Proc. NeurIPS, 2025.
13. Zeyue Xue et al. DanceGRPO: Unleashing GRPO on Visual Generation. CoRR, 2025.
14. John Schulman et al.
    [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347)
    . 2017.
15. Jiazheng Xu et al. ImageReward: Learning and Evaluating Human Preferences for Text-to-Image Generation. Proc. NeurIPS, 2023.
16. Kevin Clark et al. Directly Fine-Tuning Diffusion Models on Differentiable Rewards (DRaFT). Proc. ICLR, 2024.
17. Xiaoshi Wu et al. Deep Reward Supervisions for Tuning Text-to-Image Diffusion Models. Proc. ECCV, 2024.
18. Patrick Esser et al. Scaling rectified flow transformers for high-resolution image synthesis. Proc. ICML, 2024.
19. Yuval Kirstain et al. Pick-a-Pic: An Open Dataset of User Preferences for Text-to-Image Generation. Proc. NeurIPS, 2023.
20. Jingjing Chang et al. OneIG-Bench: Omni-dimensional Nuanced Evaluation for Image Generation. Proc. NeurIPS, 2025.
21. Xiaoshi Wu et al. Human Preference Score v2: A Solid Benchmark for Evaluating Human Preferences of Text-to-Image Synthesis. CoRR, 2023.
22. Edward J. Hu et al.
    [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
    . 2021.

## About this post

Based on the paper
[âFinite Difference Flow Optimization for RL Post-Training of Text-to-Image Modelsâ](https://arxiv.org/abs/2603.12893)
by David McAllister, Miika Aittala, Tero Karras, Janne Hellsten, Angjoo Kanazawa, Timo Aila and Samuli Laine.

## Paper and links

* [Paper](https://arxiv.org/abs/2603.12893)

  arxiv.org
* [Code](https://github.com/NVlabs/finite-difference-flow-optimization)

  github.com

## Citation

```
@article{mcallister2026fdfo,
  title={Finite Difference Flow Optimization for RL Post-Training of Text-to-Image Models},
  author={David McAllister and Miika Aittala and Tero Karras and Janne Hellsten and Angjoo Kanazawa and Timo Aila and Samuli Laine},
  year={2026},
  eprint={2603.12893},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2603.12893}
}
```