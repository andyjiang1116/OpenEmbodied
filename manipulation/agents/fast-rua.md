# Fast-RUA

[简体中文](fast-rua_ZH.md) · [Agent-Based Manipulation](README.md)

> **Fast-RUA: Post-Training a Real-Time Robot-Use Agent** · [Paper](https://arxiv.org/abs/2612.06021) · [Project page](https://roboterax.github.io/Fast-RUA/) · [Official repository](https://github.com/roboterax/Fast-RUA)

## Problem and system boundary

A robot-use agent receives a task, camera observations, and tool feedback, then issues executable commands through a robot interface. This differs from a VLA policy that directly predicts a dense action sequence: the agent chooses *which* perception or motion tool to call and can revise its decision after execution. The controller, perception tools, and simulator or physical robot form part of the complete system.

Fast-RUA targets two bottlenecks in this setting: dependence on proprietary frontier models and the time spent on long reasoning traces. It uses an open-weight Qwen model, explicit 3D perception tools, supervised fine-tuning (SFT) on concise teacher trajectories, and online reinforcement learning (RL) in simulation. The project reports sub-second tool-call generation; this refers to the agent decision, not the duration of a complete robot task.

## Closed-loop architecture

Each episode begins with an instruction, camera views, and a persistent Python session. The model emits a short plan and executable Python calls. The harness executes calls, returns requested observations, printed values, or errors, and retains variables for subsequent turns. This makes a sequence of calls a feedback-driven program rather than a single open-loop action.

The tool interface separates object localization and physical movement. `robot.find` proposes an object mask from a description or image location. `robot.measure` estimates position and dimensions using depth where available, or silhouettes and camera geometry in RGB-only configurations. Motion tools use those estimates to execute bounded robot actions. A subsequent view can reveal whether the object moved as intended. Camera calibration, coordinate frames, robot adapters, and execution limits therefore affect the result as much as the language model.

### What persists between decisions

The Python session retains variables, so an object mask or measured pose can be named and reused instead of being reconstructed in natural language. The observation returned after each call may contain a fresh camera image, a numerical result, or an execution error. The agent can condition its next call on all three. The task is therefore decomposed into observation, geometric estimation, physical action, and verification. A failed grasp can trigger a new observation and a revised command rather than requiring a single action sequence to succeed at first attempt.

### Why the geometry tools matter

Without a measurement tool, a VLM must infer metric depth, coordinate transforms, and reachable targets from image pixels in its generated text. Fast-RUA delegates these computations to a dedicated tool layer. `robot.find` supplies object localization; `robot.measure` turns that localization into a position or size estimate; the controller then interprets a motion request in its robot-specific frame. This division does not eliminate perception errors: inaccurate masks, camera calibration, or depth estimates can still lead to incorrect targets. It does make the error source more inspectable than an opaque coordinate emitted directly by the model.

## Post-training pipeline

1. **Teacher trajectory collection.** The authors collect tool-using demonstrations from GPT-6 Astra in RoboDojo, LIBERO-PRO, RoboTwin 2.0, and RoboCasa. Successful trajectories are selected using simulator terminal outcomes; the terminal verdict is excluded from the student's interaction history.
2. **SFT.** Each training target pairs the observation and interaction history with concise reasoning and Python calls. The reported robot-use training split contains 2,793 trajectories and 33,932 decisions across 306 task settings. General visual question answering data is mixed into training to preserve broad visual capability.
3. **Online RL.** Starting from the SFT checkpoint, the agent runs in LIBERO simulation. Groups of eight rollouts share a sampled task and initial state; binary completion rewards provide the relative signal for GRPO. The advantage is applied to generated tokens, including tool calls.
4. **Deployment.** The same agent and harness interface can serve a checkpoint locally while a robot-specific adapter handles cameras, frames, commands, and safety constraints. The physical FR3 configuration uses a separately released `Fast-RUA-27B-Real` checkpoint; it should not be confused with the LIBERO RL checkpoint.

The concise traces and explicit geometry tools reduce the amount of reasoning the model must perform at each decision. They also shorten simulation rollouts during RL. The harness is therefore a central method component, not merely an evaluation wrapper.

### Demonstration data and loss construction

The SFT action mixture is not a single benchmark. The paper lists 594 RoboDojo trajectories (11,803 decisions), 1,240 LIBERO-PRO trajectories (8,929 decisions), 482 RoboTwin 2.0 trajectories (4,341 decisions), and 477 RoboCasa trajectories (8,859 decisions). Only completed trajectories enter this split. Each retained decision supplies the student's input context and the teacher's concise response. The simulator's success verdict selects data but is not placed into that context, preventing the policy from reading an answer unavailable at deployment.

The visual question answering (VQA) component draws from FineVision and LLaVA-OneVision-1.5. For these samples, targets are produced by the base model with thinking enabled, whereas robot-use targets are trained with thinking disabled. Training samples equal numbers from the robot-use and VQA sources in each update, normalizes token losses separately, and weights the two sources equally. This is a concrete mechanism for maintaining general visual reasoning while shortening the robot-action trace.

### RL sampling and reward

The online RL stage samples eight rollouts per task and initial state over four LIBERO suites. A completed task receives reward 1 and an incomplete task reward 0. Relative differences within a group support a GRPO update; an all-success group offers little discrimination and is sampled less often. The token-level policy update changes the model's language and code decisions, while the simulator and harness execute the resulting calls. The reported ten-hour training figure is tied to the authors' distributed setup, not a single consumer GPU.

## Reported evaluation

- **LIBERO:** the project reports 88.76% task success after 30 RL updates, taking about 10 hours in its training setup. The comparison to a GPT-6 Astra reference of 80.6% is a reported result under the paper's protocol; it is not a universal model ranking.
- **RoboDojo General Pickup:** the SFT model completes 45/50 layouts. On the 40 layouts excluded from SFT, it completes 36/40. These are task-specific results.
- **Held-out RoboLab-120:** with the same harness and evaluation settings, the 27B base model reaches 20.0%, SFT 42.1%, and LIBERO RL 50.8% zero-shot success. The SFT size comparison reports 18.3% for 4B, 30.8% for 9B, and 42.1% for 27B.
- **Physical robot:** the project demonstrates seven zero-shot tasks using a Franka Research 3 with a Robotiq 2F-85 gripper. Its published examples include sorting, insertion, drawers, and multi-step reasoning tasks. These demonstrations are distinct from the simulation benchmark protocol.

When comparing results, identify the checkpoint, harness version, perception service, task split, episode count, robot embodiment, model-decision latency, and full task completion time. A sub-second tool call does not imply a sub-second physical action.

## Using the released system

The [official installation guide](https://github.com/roboterax/Fast-RUA/blob/main/docs/getting_started/installation.md) separates the 3D perception and control harness, SFT, RL and serving, and benchmark environments. The project recommends an RTX 4090/5090 class GPU for inference; 27B post-training requires a multi-GPU cluster. Its pinned installer uses a shared `WORK_DIR` and separate targets for LIBERO, RoboDojo, RoboLab, and serving. Follow the upstream guide for current commands and dependency versions rather than mixing environments.

A practical reading order is: install the harness and model-serving dependencies; obtain an official checkpoint and perception model; run a single local benchmark episode; inspect observations, tool requests, feedback, and completion criteria; then expand to distributed evaluation. The [repository quick start](https://github.com/roboterax/Fast-RUA#quick-start) provides the exact commands and checkpoint links. For physical deployment, the [FR3 guide](https://github.com/roboterax/Fast-RUA/blob/main/docs/real_robot.md) and [hardware adaptation guide](https://github.com/roboterax/Fast-RUA/blob/main/docs/real_robot_adaptation.md) document camera calibration and the robot-specific adapter. Validate command limits and emergency stop behavior before connecting a real robot.

### Single-episode simulation path

The official quick start uses `Fast-RUA-27B-RL`, a SAM3 checkpoint, and a DFlash2 draft model for local serving. After the modular installation, its example sets `MODEL_PATH`, `DRAFT_MODEL`, `SAM3_CHECKPOINT_PATH`, `TASK`, and `SEED`, then runs `examples/eval/eval_libero.sh`. The model server, segmentation service, simulator, and harness must all be available; a model checkpoint alone cannot execute an episode. For RoboLab transfer, the analogous script is `examples/eval/eval_robolab.sh`, with a RoboLab task name and shared `WORK_DIR`. The upstream [quick start](https://github.com/roboterax/Fast-RUA#quick-start) is authoritative for current paths and shell commands.

### Training and real-robot checkpoint selection

The repository publishes SFT checkpoints at 4B, 9B, and 27B sizes, an RL checkpoint for the simulation experiments, and a separate 27B real-robot checkpoint. The [FR3 deployment guide](https://github.com/roboterax/Fast-RUA/blob/main/docs/real_robot.md) states that `Fast-RUA-27B-Real` uses simulation-only traces, adding 11 FR3-aligned task families to its SFT mixture. Its stated mixture includes 2,353 action episodes and 31,327 training turns, plus 50:50 VQA co-training. These numbers describe a different dataset from the 2,793-trajectory SFT split used in the main simulation analysis. The real-robot workstation can be separate from the GPU inference server; adapting to another arm requires camera calibration and a new robot adapter.

## When this approach fits

Fast-RUA is relevant when tasks require explicit object localization, intermediate geometric measurements, multiple tool calls, and feedback-based correction. It is especially useful to study the trade-off among reasoning length, decision latency, and task success. It is less directly comparable with action-chunk VLA policies because its tool interface, controller, and physical action duration differ. Reproducing its results requires the complete harness and benchmark configuration, not only the model weights.

## References

- [Paper](https://arxiv.org/abs/2612.06021)
- [Project page and demos](https://roboterax.github.io/Fast-RUA/)
- [Official code, datasets, and checkpoints](https://github.com/roboterax/Fast-RUA)
