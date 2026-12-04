---
title: "Week 13 — Exploring Behaviour Cloning Architectures"
date: 2026-12-03 00:00:00 +0200
categories: [Internship]
tags: [robotics, imitation-learning, behaviour-cloning, ur5e]
description: "A review of Behaviour Cloning architectures, from deterministic baselines to temporal and multimodal approaches."
---

### Exploring Behaviour Cloning Architectures: From Baselines to Advanced Approaches

1. **MLP (Multi-Layer Perceptron):** Use it as an initial baseline when observations are state-based, like our approach, and the policy predicts individual actions. It is suitable when the expert algorithm's actions can be learned directly from the current observations.

   **Paper:** Tsinganos et al. (2022), *Behavior Policy Learning*.

2. **Stacked MLP:** Use it when the current observation does not capture enough motion information and a short history might help. It can provide temporal information to improve prediction without using an RNN.

   **Reference:** Mandlekar et al. (2021), *What Matters in Learning from Offline Human Demonstrations for Robot Manipulation* (BC baseline; history concatenation is an extension, not its proposed architecture).

3. **GRU / Recurrent BC:** Utilize it if actions depend on previous states or feedback. Previous observations can be provided as sequences, allowing the network to learn temporal dependencies and maintain information from earlier states. This can improve sequential decision-making when the current observation alone is insufficient.

   **Paper:** Mandlekar et al. (2021), *What Matters in Learning from Offline Human Demonstrations for Robot Manipulation* (RNN-based BC is included in the RoboMimic framework).

4. **GMM Policy:** Researchers utilize it when similar observation histories can produce multiple valid expert actions. It allows the model to represent action uncertainty and multimodal behaviour instead of averaging different actions into one prediction. From this, we investigated how similar observations can lead to multiple valid expert actions rather than one fixed action.

   **Paper:** Mandlekar et al. (2021), *What Matters in Learning from Offline Human Demonstrations for Robot Manipulation* (BC-GMM).

5. **Transformer BC:** Prefer it when observation histories and relationships between distant timestamps matter. It teaches us how attention mechanisms can model temporal dependencies in robot behaviour and identify important relationships between observations across a sequence.

   **Paper:** Shafiullah et al. (2022), *Behavior Transformers: Cloning k Modes with One Stone*.

6. **Diffusion Policy:** This method is useful when demonstrations contain complex or multimodal action sequences that are difficult to learn through direct regression. It illustrates how we could generate action sequences through iterative denoising rather than predicting each action directly. This approach could be useful if our expert demonstrations contain diverse trajectories that are difficult to reproduce through a single-action regression model.

   **Paper:** Chi et al. (2023), *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*.

7. **ACT (Action Chunking with Transformers):** Use it when independent action predictions cause temporal inconsistency or compounding errors during long manipulation tasks. It teaches us to predict and combine chunks of future actions. Predicting several future actions together could improve temporal consistency and reduce the impact of individual prediction errors.

   **Paper:** Zhao et al. (2023), *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware*.

8. **In Conclusion:**

   Since our demonstrations are generated using a scripted, waypoint-based MoveIt expert, we initially expect consistent expert actions for equivalent states and task conditions. Therefore, a deterministic MLP is a suitable starting point for our Behaviour Cloning approach, where the model learns to predict the expert's actions directly from the recorded observations.

   We can investigate temporal architectures such as Stacked MLP and GRU if the current observations are insufficient to capture the expert's behaviour or its temporal dependencies. Transformer BC and ACT can also be considered in future work if longer observation histories or action chunking become necessary.

   Other approaches, such as GMM and Diffusion Policy, can remain future directions if our experiments reveal multiple valid expert actions or multimodal trajectories. Their probabilistic modelling capabilities may be useful in that case, but they are not an immediate requirement for our current approach.

   However, we still need to verify the expert's repeatability under identical initial conditions before confirming that equivalent observations and task conditions consistently produce similar actions.
