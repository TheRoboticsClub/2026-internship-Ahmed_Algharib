---
title: "Week 13: Behaviour Cloning Architectures and Input Selection"
date: 2026-12-03 00:00:00 +0200
categories: [Internship]
tags: [imitation-learning, behaviour-cloning, robotics, ur5e, moveit2, literature-review]
description: "Reviewing Behaviour Cloning architectures, relevant manipulation literature, and the initial observation features for the UR5e pick-and-place approach."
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

## 1. Relevant Literature

### Jung & Kim (2021) – Hybrid Imitation Learning Framework

| Connection to our approach | Limitation |
|:---|:---|
| Uses a state-based method and automatically generated manipulation demonstrations. | Uses a teleoperated Jaco hand and an FSM-based model-driven expert. In an FSM, the expert moves between predefined states based on specific conditions. In our approach, we use a scripted, waypoint-based MoveIt expert to plan and execute the pick-and-place sequence. We also randomize the robot base and object/target positions when collecting demonstrations. So, the expert process and the way we generate our dataset are different. |

### Tsinganos et al. (2022) – Behavior Policy Learning

| Connection to our approach | Limitation |
|:---|:---|
| Explores EE, object and target positions, distances, gripper state, and task-space velocity for pick-and-place BC. It also compares four BC approaches, helping us understand their performance under different task representations. | Uses a model-based expert and mainly absolute position inputs. Unlike our relative task-based approach, its representation depends on the robot's reference frame and can be less suitable when the robot base changes. |

### Makány & Galambos (2025) – Synthetic Expert Demonstrations in Digital Twins

| Connection to our approach | Limitation |
|:---|:---|
| Uses a digital twin and motion planning to generate robotic pick-and-place demonstrations. | Uses a different expert-generation and input setup. It is useful as a future reference for exploring motion-planning-based demonstration generation. Its determinism should be verified rather than assumed. |

### End-Effector Obstacle-Avoidance Trajectory Planning (2026)

| Connection to our approach | Limitation |
|:---|:---|
| Supports relative EE-to-goal and EE-to-obstacle representations for state-based learning, similar to our supervised learning approach. | Uses RRT-based expert planning rather than our scripted waypoint-based method. I remember that RRT planning can take a lot of time when collecting demonstrations, which slows down dataset generation. Prof. José advised me to avoid this approach for our current data collection. |

### Skoglund et al. (2007) – Hand State Approach to Imitation

| Connection to our approach | Limitation |
|:---|:---|
| Provides background on hand/object relationships in industrial manipulation. | Uses human demonstrations rather than our scripted expert, similar to the limitation of the first paper. |

## 2. Potential Future References

### Mandlekar et al. (2022) – RoboMimic

| Connection to our approach | Limitation |
|:---|:---|
| Provides BC and BC-RNN architectures and a useful perspective for developing our future benchmarks. | Primarily studies offline human demonstrations and includes observation representations different from our relative, randomized setup. |

### Diffusion Policy (2023)

| Connection to our approach | Limitation |
|:---|:---|
| A potential future method for learning action sequences. | More complex than our initial state-based BC baseline. We are initially avoiding this direction by starting with a deterministic expert and state-based observations. |

### PaPA – Pick-and-Place Anything

| Connection to our approach | Limitation |
|:---|:---|
| A foundation-model direction for automated task understanding and demonstration generation. | Uses vision-based observations and a two-finger gripper, unlike our state-based suction setup. |

## 3. Initial Input Selection

| Input feature | Dimension | Why included |
|:---|:---:|:---|
| Joint positions | 6 | Describe the robot's current configuration. |
| Joint velocities | 6 | Capture the robot's current motion. |
| EE-object relative position | 3 | Indicate the object's location relative to the EE, which suits our randomized expert method. |
| EE-object relative orientation | 6 | Capture the orientation needed for suction alignment and handle changes in object orientation. |
| EE-target relative position | 3 | Indicate the target location relative to the EE, following the same reasoning as the EE-object relative position. |
| EE-target relative orientation | 6 | Not yet fully decided. It may be unnecessary because we do not need to rotate the object perfectly during final placement, particularly for a cube. We should evaluate whether it adds useful information or causes overfitting. |
| Suction state / vacuum pressure | 1 | Indicates whether the object has been successfully grasped and provides information about the suction state. |
| Simulator-only attachment state | 1 | Indicates whether the object is attached to the EE in the simulation. It is currently available in our dataset; its use on a real robot will depend on the availability of an equivalent signal. |
| Force/Torque (F/T) | 6 | Can provide contact and interaction information during grasping and placement. However, it should be included after validating sensor readings and their consistency. |
| Absolute EE, object, and target positions | — | Excluded initially because relative coordinates better match our relative expert representation and accommodate variations in robot-base and object positions. |

**Initial observation:**

\[
o_t = [q_t,\dot q_t,{}^{EE}T_O,{}^{EE}T_G,s_t,a_t]
\]

Where \(s_t\) represents the suction state and \(a_t\) represents the simulator attachment state.

**Total: 32 candidate features**, assuming 6D continuous rotation representations and one scalar for each state. This excludes F/T measurements, which remain subject to sensor validation. The inclusion of relative orientations also remains subject to experimentation, and the final configuration must be verified against the dataset schema.

## 4. Potential Future Inputs and Excluded Features

| Input / feature | Decision | Reason |
|:---|:---|:---|
| Temporal history | Future input | Assists in distinguishing task stages and capturing information that a single observation cannot represent. It is also important for our digital-twin-based and real-to-sim policy. |
| Time-related inputs (episode time, phase time, task-phase encoding) | Future input | Could provide additional information about task progression and manipulation stages. I think this is particularly important in industrial environments, where time is directly related to cost. |
| EE linear and angular velocity | To be evaluated | Could provide additional task-space motion information. However, we already have joint velocities, so I am not sure whether these additional inputs are necessary. |
| Object velocity | To be evaluated | Could capture object movement during manipulation. However, I think it might cause overfitting or be redundant because we already use joint velocities. I have not made a final decision about this yet. |
| Object mass and physical properties | To be evaluated | Could support adaptation to objects with different physical characteristics. From my perspective, this could assist with wrench and F/T interpretation. However, I think it would require a mass sensor and could help increase the robot's operating lifetime and support predictive maintenance. |
| EE-obstacle relative position and obstacle dimensions | Future input | I do not think this is very suitable for our current approach because we are using state-based observations, and I am not sure that this is the best way to handle dynamic obstacles in industrial environments. However, obstacle information does not necessarily require vision; it could also come from the simulator or the planning scene. I will keep this for future exploration. |
| Energy-based features | Future exploration | Could be investigated if interaction dynamics and physical constraints become a focus of the project. They could also be added as new deterministic inputs to the expert for energy optimization. |
| Raw images | Excluded initially | Our current approach is state-based and does not require visual feature extraction. Vision can be explored in a later extension. |
| Absolute Cartesian positions | Excluded initially | Less compatible with our relative expert representation and randomized robot-base positions, due to the same issue of generating absolute-coordinate datasets. |

The initial baseline will therefore focus on **robot configuration, motion, relative grasping and placement geometry, and suction/attachment states**. Additional sensing, temporal information, and obstacle-aware features can be introduced in later experiments.