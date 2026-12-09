---
title: "Week 13: Behaviour Cloning Architectures and Input Selection"
date: 2026-12-03 00:00:00 +0200
categories: [Internship]
tags: [imitation-learning, behaviour-cloning, robotics, ur5e, moveit2, literature-review]
description: "Reviewing Behaviour Cloning architectures, relevant manipulation literature, and the initial observation features for the UR5e pick-and-place approach."
math: true
---

### Exploring Behaviour Cloning Architectures: From Baselines to Advanced Approaches

1. **MLP (Multi-Layer Perceptron):** Use it as an initial baseline when observations are state-based, like our approach, and the policy predicts individual actions. It is suitable when the expert algorithm's actions can be learned directly from the current observations.

   **Reference:** Tsinganos et al. (2022), *Behavior Policy Learning: Learning Multi-Stage Tasks via Solution Sketches and Model-Based Controllers*. Their method uses a neural network to predict future end-effector targets, followed by a model-based controller. This is relevant to state-based learning, but it is not the same as directly predicting our expert actions.

2. **Stacked MLP:** Use it when the current observation does not capture enough motion information and a short history might help. It can provide temporal information to improve prediction without using an RNN.

   **Reference:** Mandlekar et al. (2021), *What Matters in Learning from Offline Human Demonstrations for Robot Manipulation* (BC baseline; history concatenation is an extension, not its proposed architecture).

3. **GRU / Recurrent BC:** Utilize it if actions depend on previous states or feedback. Previous observations can be provided as sequences, allowing the network to learn temporal dependencies and maintain information from earlier states. This can improve sequential decision-making when the current observation alone is insufficient.

   **Reference:** Mandlekar et al. (2021; CoRL 2021, published in PMLR 2022), *What Matters in Learning from Offline Human Demonstrations for Robot Manipulation* (RNN-based BC is included in the RoboMimic framework; GRU is a possible recurrent unit, not the specific unit established by this reference).

4. **GMM Policy:** Researchers utilize it when similar observation histories can produce multiple valid expert actions. It allows the model to represent action uncertainty and multimodal behaviour instead of averaging different actions into one prediction. From this, we investigated how similar observations can lead to multiple valid expert actions rather than one fixed action.

   **Paper:** Mandlekar et al. (2021), *What Matters in Learning from Offline Human Demonstrations for Robot Manipulation* (BC-GMM).

5. **Transformer BC:** Prefer it when observation histories and relationships between distant timestamps matter. It teaches us how attention mechanisms can model temporal dependencies in robot behaviour and identify important relationships between observations across a sequence.

   **Paper:** Shafiullah et al. (2022), *Behavior Transformers: Cloning k Modes with One Stone*.

6. **Diffusion Policy:** This method is useful when demonstrations contain complex or multimodal action sequences that are difficult to learn through direct regression. It illustrates how we could generate action sequences through iterative denoising rather than predicting each action directly. This approach could be useful if our expert demonstrations contain diverse trajectories that are difficult to reproduce through a single-action regression model.

   **Paper:** Chi et al. (2023), *Diffusion Policy: Visuomotor Policy Learning via Action Diffusion*.

7. **ACT (Action Chunking with Transformers):** Use it when independent action predictions cause temporal inconsistency or compounding errors during long manipulation tasks. It teaches us to predict and combine chunks of future actions. Predicting several future actions together could improve temporal consistency and reduce the impact of individual prediction errors.

   **Paper:** Zhao et al. (2023), *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware*.

8. **In Conclusion:**

   Since our demonstrations are generated using a scripted, waypoint-based MoveIt sequence, we initially expect consistent expert behaviour for equivalent states and task conditions. The sequence uses MoveIt planning for motion between waypoints, including OMPL RRT-Connect for free-space planning and Cartesian paths for constrained approach and lift motions. Therefore, a deterministic MLP is a suitable starting point for our Behaviour Cloning approach, where the model learns to predict the recorded expert actions directly from the observations.

   We can investigate temporal architectures such as Stacked MLP and GRU if the current observations are insufficient to capture the expert's behaviour or its temporal dependencies. Transformer BC and ACT can also be considered in future work if longer observation histories or action chunking become necessary.

   Other approaches, such as GMM and Diffusion Policy, can remain future directions if our experiments reveal multiple valid expert actions or multimodal trajectories. Their probabilistic modelling capabilities may be useful in that case, but they are not an immediate requirement for our current approach. Diffusion Policy was developed as a visuomotor method, so adapting it to our state-based observations would require a different conditioning setup.

   However, we still need to verify the expert's repeatability under identical initial conditions before confirming that equivalent observations and task conditions consistently produce similar actions.

## 1. Relevant Literature

| Paper | Connection to our approach | Limitation |
|:---|:---|:---|
| **Jung & Kim (2021) – Hybrid Imitation Learning Framework** | Combines Behaviour Cloning and State Cloning for simulated robotic manipulation tasks, including pick-and-place. | Uses a simulated 9-DOF Jaco robotic hand and joint-velocity actions.<br>The demonstrations are generated through motion planning, trajectory execution, and state-action recording using an OMPL planner.<br>Our approach uses a UR5e with a suction gripper and a scripted, waypoint-based MoveIt task sequence. The robot base and object/target configurations are also varied during our collection. |
| **Tsinganos et al. (2022) – Behavior Policy Learning** | Uses state-only solution sketches for pick-and-place and studies end-effector, object and target positions, distances, gripper state, and task-space velocity. It compares the proposed behaviour policy with task-specific and task-agnostic policy baselines. | Collects demonstrations using a hard-coded FSM and a model-based end-effector controller. Object positions are varied while orientations remain fixed.<br>The method predicts future end-effector targets and uses a low-level controller, whereas our BC policy is intended to learn the recorded actions from our robot-centric observations. |
| **Makany & Galambos (2025) – A Framework for Generating Synthetic Expert Demonstrations in Digital Twin-based Robot Learning** | Directly relates to generating synthetic expert demonstrations in a digital-twin-based robot-learning workflow. | It is a useful reference for exploring another demonstration-generation pipeline.<br>Its exact planning setup and repeatability should be checked from the full paper before treating it as equivalent to our MoveIt expert. |
| **Wen et al. (2026) – End-Effector Obstacle-Avoidance Trajectory Planning for Industrial Robotic Manipulators** | Plans end-effector motion in Cartesian space and uses obstacle-clearance, reference-line deviation, and goal-distance information. It also investigates Behaviour Cloning as an offline aid for local motion-direction learning and trajectory refinement. | Its main planner is a clearance-field-guided RRT method, unlike our scripted task sequence with MoveIt planning between waypoints.<br>The paper focuses on obstacle-avoidance trajectory planning, not our suction pick-and-place task. Its reported planning-time improvements are specific to its guided RRT method, so we should not generalize that all RRT planning is necessarily slow. |
| **Skoglund et al. (2007) – Hand State Approach to Imitation** | Provides background on representing hand/object relationships for industrial manipulation. | Learns from human reach-to-grasp demonstrations represented in hand-state space and uses a next-state planner.<br>Our current demonstrations are generated by a scripted robot expert rather than human demonstrations. |

## 2. Potential Future References

| Paper | Connection to our approach | Limitation |
|:---|:---|:---|
| **Mandlekar et al. (2022) – RoboMimic** | Provides BC and BC-RNN architectures and a useful perspective for developing our future benchmarks. | Primarily studies offline human demonstrations and includes observation representations different from our relative, randomized setup. |
| **Diffusion Policy (2023)** | A potential future method for learning action sequences. | More complex than our initial state-based BC baseline. The original method is visuomotor and uses image observations, so adapting it to our state-based setup would require a different conditioning design.<br>We are initially avoiding this direction by starting with our current state-based observations. |
| **PaPA – Pick-and-Place Anything** | A foundation-model direction for automated task understanding and demonstration generation. | Uses vision-language models and visual observations to generate robot-executable trajectories, with human verification.<br>This differs from our current state-based suction-gripper setup. |

## 3. Initial Input Selection

| Input feature | Dimension | Why included |
|:---|:---:|:---|
| Joint positions | 6 | Describe the robot's current configuration. |
| Joint velocities | 6 | Capture the robot's current motion. |
| EE-object relative position | 3 | Indicate the object's location relative to the EE, which suits our randomized expert method. |
| EE-object relative orientation | 6 | Capture the orientation needed for suction alignment and handle changes in object orientation. |
| EE-target relative position | 3 | Indicate the target location relative to the EE, following the same reasoning as the EE-object relative position. |
| EE-target relative orientation | 6 | Not yet fully decided.<br>It may be unnecessary because we do not need to rotate the object perfectly during final placement, particularly for a cube.<br>We should evaluate whether it adds useful information or causes overfitting. |
| Suction command / state | 1 | Indicates whether suction is commanded or active. This is not the same as a measured vacuum-pressure signal. |
| Simulator-only attachment state | 1 | Indicates whether the object is attached to the EE in the simulation.<br>It is currently available in our dataset; its use on a real robot will depend on the availability of an equivalent signal. |
| Force/Torque (F/T) | 6 | Can provide contact and interaction information during grasping and placement.<br>However, it should be included after validating sensor readings and their consistency. |
| Absolute EE, object, and target positions | — | Excluded initially because relative coordinates better match our relative expert representation and accommodate variations in robot-base and object positions. |

**Initial observation:**

$$
o_t =
\left[
q_t,\;
\dot{q}_t,\;
{}^{EEF}\!T_O,\;
{}^{EEF}\!T_G,\;
s_t,\;
a_t
\right]
$$

Where \(s_t\) represents the suction state and \(a_t\) represents the simulator attachment state.

**Total: 32 candidate features**, assuming 6D continuous rotation representations and one scalar for each state. This is a proposed Week 13 observation design, not the same as the 38D observation schema reported in Week 11. It excludes F/T measurements, which remain subject to sensor validation. The inclusion of relative orientations also remains subject to experimentation, and the final configuration must be verified against the dataset schema.
## 4. Potential Future Inputs and Excluded Features

| Input / feature | Decision | Reason |
|:---|:---|:---|
| Temporal history | Future input | Assists in distinguishing task stages and capturing information that a single observation cannot represent.<br>It is also important for our digital-twin-based and real-to-sim policy. |
| Time-related inputs (episode time, phase time, task-phase encoding) | Future input | Could provide additional information about task progression and manipulation stages.<br>I think this is particularly important in industrial environments, where time is directly related to cost. |
| EE linear and angular velocity | To be evaluated | Could provide additional task-space motion information.<br>However, we already have joint velocities, so I am not sure whether these additional inputs are necessary. |
| Object velocity | To be evaluated | Could capture object movement during manipulation.<br>However, I think it might cause overfitting or be redundant because we already use joint velocities.<br>I have not made a final decision about this yet. |
| Object mass and physical properties | To be evaluated | Could support adaptation to objects with different physical characteristics.<br>From my perspective, this could assist with wrench and F/T interpretation.<br>However, I think it would require a mass sensor and could help increase the robot's operating lifetime and support predictive maintenance. |
| EE-obstacle relative position and obstacle dimensions | Future input | I do not think this is very suitable for our current approach because we are using state-based observations, and I am not sure that this is the best way to handle dynamic obstacles in industrial environments.<br>However, obstacle information does not necessarily require vision; it could also come from the simulator or the planning scene.<br>I will keep this for future exploration. |
| Energy-based features | Future exploration | Could be investigated if interaction dynamics and physical constraints become a focus of the project.<br>They could also be added as new deterministic inputs to the expert for energy optimization. |
| Raw images | Excluded initially | Our current approach is state-based and does not require visual feature extraction.<br>Vision can be explored in a later extension. |
| Absolute Cartesian positions | Excluded initially | Less compatible with our relative expert representation and randomized robot-base positions, due to the same issue of generating absolute-coordinate datasets. |

The initial baseline will therefore focus on **robot configuration, motion, relative grasping and placement geometry, and suction/attachment states**. Additional sensing, temporal information, and obstacle-aware features can be introduced in later experiments.

## Selecting the Behaviour Cloning Action Representation (Output Design)

Before exploring different BC architectures, such as MLP, recurrent BC, and Diffusion Policy, we first need to define a consistent action representation to establish a baseline and compare different approaches.

First, we need to audit the dataset:

- Does it contain executed EE positions and orientations?
- Are EE poses available at every observation?
- Does it record suction commands or feedback?
- Are observations and actions synchronized?
- What reference frames does the expert use?
- What is the action execution frequency?

### 1. What should the policy predict?

| Representation                      | Why we do not select it initially                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------------------------------- |
| Joint positions                     | Do not directly represent Cartesian movement and orientation.                                      |
| Joint velocities                    | Depend on controller frequency and robot configuration; prediction errors can accumulate.          |
| Absolute EE position                | Does not explicitly represent orientation, which is important for grasping and obstacle avoidance. |
| Future EE pose                      | Requires conversion into a relative movement using the current EE pose.                            |
| Movement direction                  | Does not specify movement distance or orientation.                                                 |
| Action sequences (Diffusion Policy) | Better explored after establishing a single-step BC baseline.                                      |

### 2. Why do we prefer delta EE pose?

Our task involves sequential Cartesian movements: approach, grasp, lift, transfer, place, and retreat.

We want the policy to predict the next movement relative to the current EE pose rather than an absolute position or complete robot configuration.

We propose a 7D action:
$$
a_t =
\begin{bmatrix}
\Delta p_t \\
\Delta r_t \\
u_{\text{suction},t}
\end{bmatrix}
\in \mathbb{R}^{7}
$$
- (\Delta p_t): 3D translation increment.
- (\Delta r_t): 3D rotation increment.
- (u\_{\text{suction},t}): suction command.

Both pose increments are expressed relative to the current EE frame.

We prefer this representation because it:

1. Directly describes the required Cartesian movement.
2. Supports closed-loop execution: predict, execute, observe, and predict again.
3. Combines translation, orientation, and suction in one action space.
4. Allows the controller and IK solver to handle robot kinematics.
5. Reduces dependence on absolute positions through relative movement.

### 3. Future Work: Action-Sequence Prediction

After establishing the single-step BC baseline, we can explore recurrent BC and Diffusion Policy.

Instead of predicting one action at a time, Diffusion Policy predicts a sequence of future actions (action chunks). This may improve temporal consistency and reduce compounding execution errors.

Importantly, action chunking can use the same delta EE pose representation.

### 4. Next Steps

1. Audit dataset completeness, reference frames, timing, and synchronization.
2. Reconstruct delta translation and rotation from consecutive EE poses.
3. Validate action labels and suction-command alignment.
4. Train an initial MLP BC baseline.
5. Evaluate closed-loop execution and task success.
6. Compare recurrent BC and Diffusion Policy if temporal limitations are observed.

Our timing experiment showed approximately 100 Hz controller feedback but only 20 Hz EE transform updates. Therefore, the 100 Hz episode remains diagnostic, and 50 Hz is still provisional pending synchronization validation.

**Current decision:** Start with single-step delta EE pose and suction as the BC output. Establish a reliable MLP baseline before exploring more advanced architectures and action-sequence prediction.

### 4. Dataset Audit and Timing Validation

Before generating the BC training dataset, we performed a timing and synchronization audit of the UR5e expert demonstration.

The expert successfully completed the full task sequence: approach, grasp, lift, transfer, place, and retreat. The diagnostic episode also passed the dataset audit and loader checks.

However, the recorded streams operate at different frequencies:

| Component                          | Observed frequency |
| ---------------------------------- | ------------------ |
| Controller feedback                | 100 Hz             |
| Joint, wrench, and contact streams | 95–96 Hz           |
| Free-object pose                   | 46.9 Hz            |
| EE transform                       | 19.7 Hz            |

The observation intervals were 10 ms median and 22 ms maximum. However, the EE transform source only updates at approximately 20 Hz.

Additional synchronization checks showed:

- Object poses were repeated across 51.1% of observations at 100 Hz.
- This decreased to 4.7% when taking every other observation for the 50 Hz comparison.
- EE transform age was 27 ms median and 49 ms at the 95th percentile.
- EE transform age exceeded 20 ms on approximately 62% of observations.

These results reveal an important limitation: although the controller operates at 100 Hz, the EE pose source does not provide sufficiently frequent updates for reliable 100 Hz delta-pose reconstruction.

Therefore, the 100 Hz episode remains diagnostic only and is not approved as training data. The 50 Hz configuration is still provisional because the EE transform synchronization also needs to be validated at this frequency.

The build succeeded, and all 69 tests passed.

### 5. Next Steps Based on the Audit

Based on these results, we need to address the following points before collecting the main BC dataset:

1. **EE pose source:** Investigate the 20 Hz transform update rate and improve the availability of executed EE poses.
2. **Synchronization:** Repeat the timing audit after addressing the EE pose update limitation.
3. **Action reconstruction:** Validate delta translation and rotation calculations using consecutive synchronized EE poses.
4. **Suction alignment:** Verify that suction commands are recorded and correctly aligned with observations and action transitions.
5. **Frequency selection:** Validate 50 Hz as the provisional observation and action frequency before approving it for dataset collection.
6. **Dataset collection:** Collect and audit demonstrations using the validated observation and action configuration.
7. **BC baseline:** Train the initial MLP model and evaluate its closed-loop performance.

**Current status:** The expert execution and dataset pipeline are functioning, but the EE transform update frequency and synchronization remain the main limitations before generating reliable delta-pose training labels.
