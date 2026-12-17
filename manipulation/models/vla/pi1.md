# π₁ · Physical Intelligence

[简体中文](pi1_ZH.md) · [VLA models](README.md) · [π₀ and openpi](openpi.md)

> [π₁: Expanding the Horizon of Physical Autonomy](https://www.pi.website/blog/pi1) · [Technical report](https://www.pi.website/download/pi1.pdf)

## From instructions to physical constraints

A packing order asks a robot to put two rolls of tape flat inside the tall box on the right and fold the flaps down. Selecting the right box requires language and vision. Placing a roll flat requires control over its orientation. Closing the box requires evidence that both rolls are already inside. If the second roll catches on the rim, the next action depends on what actually happened.

π₁ is a vision-language-action model that learns from robot actions alongside language, images and video during multimodal pretraining. At execution time it connects a task plan to short descriptions of movements and then to continuous actions. The packing example below follows the [official demonstration](https://www.pi.website/blog/pi1). The diagrams summarize the published design at the component level.

## Architecture and training signals

```mermaid
flowchart TD
  A[Images, video and language] --> B[Vision-language backbone]
  B --> C[Generation expert]
  B --> D[Value expert]
  E[Recorded actions] -.-> C
  C --> F[Continuous actions]
  C --> G[Future video frames]
  D --> H[State and action values]
  H --> I[Advantage conditioning]
```

*Functional view of the Mixture of Transformers. Arrows show dependencies and supervision, not a layer-by-layer attention mask.*

### What action-native pretraining changes

A caption may correctly identify a roll of tape even when its rim is partially occluded. A grasp depends on details the caption can omit, such as the exposed edge and the clearance between a finger and the box. Action supervision gives the model a reason to preserve those differences while learning visual representations. Video prediction adds information about how the scene evolves after contact.

The authors tested this idea by replacing the backbone with a similarly sized Qwen3-VL model and applying the same downstream action training. They report better results with the π₁ backbone. This comparison tests the combined pretraining recipe. It cannot isolate the contribution of any single dataset.

### Generation expert and flow matching

The generation expert learns to produce actions and video frames through flow matching. A simplified training construction starts with noise x₀ and a recorded target x₁. At a sampled time t, the intermediate point is xₜ = (1 − t)x₀ + tx₁. For this straight path the target velocity is x₁ − x₀. The network learns how to move the current sample toward a plausible target given the scene and instruction.

At inference, repeated updates turn a noise sample into a proposed motion. The time variable in this construction describes the generation process. The robot has a separate clock for executing the resulting commands. Video supervision helps distinguish a roll that stays in the gripper from one that slips. The training objective alone does not establish that a video must be rendered before every movement.

### Value expert and reinforcement learning

The value expert estimates the expected return from a state V(s) and from taking an action there Q(s,a). The standard advantage A(s,a) = Q(s,a) − V(s) compares an action with the expected outcome at that state. A small retreat can have positive advantage if it frees the gripper from the rim and improves the chance of finishing the order.

Advantage conditioning supplies information about action quality during policy training. In the authors’ short dexterous tasks, removing this signal reduced progress and completions per hour. The value estimates serve the learning process. A separate online search over candidate actions cannot be inferred from the presence of a value expert.

## How the robot updates its plan

```mermaid
flowchart TD
  A[Instruction and scene] --> B[Task reasoning and progress]
  B --> C[Current subgoal]
  C --> D[Motion reasoning]
  D --> E[Asynchronous action generation]
  E --> F[Execute and observe]
  F -->|Update motion| D
  F -->|Reassess progress| B
```

1. **Task reasoning** tracks the order, the target box and completed steps. With only the blue roll inside, the next subgoal is to place the yellow roll. Closing the flaps would make the remaining step harder.
2. **Motion reasoning** describes the immediate physical constraints. Lift the roll clear of the table, maintain the grasp and move above the opening. A change in clearance can alter this description while the destination remains fixed.
3. **Asynchronous generation** uses the latest available reasoning outputs. The two reasoning levels update at different rates, so the model can keep generating motion while a longer task assessment is underway.
4. **Feedback** determines whether to advance. If the roll slipped outside the box, the task state must reflect the failed placement. If it landed correctly but a flap obstructs the gripper, the remaining problem is local motion.

<a name="usage"></a>

## How to use π₁

The [π₁ announcement](https://www.pi.website/blog/pi1) documents the research model and demonstrations. The public [Pi API beta](https://www.pi.website/blog/api-beta) describes hosted fine-tuning and inference. Neither page specifies a public π₁ checkpoint or an API identifier that every account can use. Confirm the model version available to your organization before preparing a training job.

### 1. Confirm access and robot compatibility

Apply through the [Pi API waitlist](https://www.pi.website/waitlist). Describe the robot, camera setup, task, demonstration data and whether inference must run locally. Once access is granted, check the exact base model, supported embodiments, observation schema, action units, deployment region and serving options in the account documentation. Requesting local inference in the form does not establish access to weights.

If π₁ is available, record the provider’s model identifier and the deployed revision separately. A fine-tuned deployment can have a different identifier from its base model. If access only covers another version, label results with that version throughout the experiment.

### 2. Prepare a packing demonstration

Start with one roll and an open box. Add a second roll, distractor boxes and flap closure in separate trials. This progression distinguishes an incorrect target selection from a failed grasp or a premature close. The following fields describe a local recording checklist. Use the provider’s schema for upload.

| Record | Check before training |
| --- | --- |
| Instruction and episode ID | Match the actual order, target box and final state. Keep all frames from one trial in the same split. |
| Camera frames and timestamps | Replay synchronized views around contact. Verify left and right cameras and check for dropped frames. |
| Robot state and issued commands | Distinguish measured positions from targets. Record joint order, units, reference frame and absolute or relative control. |
| Gripper and outcome | Check which value means closed. Mark whether each roll stayed inside after release and whether the lid closed. |

Hold out complete layouts or object combinations for evaluation. Adjacent video frames are nearly identical, so randomly splitting frames can put the same grasp into both training and evaluation.

### 3. Fine-tune and validate hosted inference

The following workflow applies when the account supports the selected model and robot. The [API overview](https://www.pi.website/blog/api-beta) describes the managed stages. The replay and validation steps below are engineering checks for the packing example.

1. **Validate a small upload.** Convert a few complete episodes first. Check decoded images, episode lengths and state dimensions against the originals before converting the full dataset.
2. **Launch fine-tuning.** Select the authorized base model and training split. Save the dataset version, normalization settings, job ID and resulting checkpoint or deployment ID. Keep the held-out layouts separate.
3. **Replay without actuating.** Send a recorded observation and instruction to the hosted deployment with robot output disconnected. Inspect the returned dimensions, numerical range, gripper convention and timing. Compare against the demonstration around approach, grasp and release.
4. **Test the feedback loop.** Start in a simulator or a bounded test setup. Capture fresh observations after execution. Reject stale responses and stop on timeout. Replay verifies the interface, while closed-loop trials reveal whether the policy recovers after a displaced object.

### 4. Run a public baseline with π₀.₅ and LIBERO

This example runs the **π₀.₅ LIBERO checkpoint** through [openpi](https://github.com/Physical-Intelligence/openpi/tree/main/examples/libero). It exercises the observation, inference and simulation loop independently of Pi API access. Its results apply to π₀.₅ only.

Use a Linux host with Docker Compose, an NVIDIA GPU configured for containers and network access to the checkpoint storage. Run the following in a separate working directory. If openpi is already cloned, start in its root and update submodules with `git submodule update --init --recursive`.

```bash
git clone --recurse-submodules https://github.com/Physical-Intelligence/openpi.git
cd openpi
git rev-parse HEAD
export SERVER_ARGS="--env LIBERO policy:checkpoint --policy.config pi05_libero --policy.dir gs://openpi-assets/checkpoints/pi05_libero"
export CLIENT_ARGS="--args.task-suite-name libero_spatial --args.num-trials-per-task 1"
docker compose -f examples/libero/compose.yml up --build
```

The server loads the policy. The client resets each task in the spatial suite, sends observations and executes the returned actions. One trial per task is a smoke test across the suite. Inspect the server log for the exact checkpoint and the client log for episode outcomes. Stop with Ctrl+C, then run `docker compose -f examples/libero/compose.yml down` from the same directory.

- **No connection** often means the server is still downloading weights or failed to initialize. Check its logs before changing the client address.
- **Rendering fails** before the first observation if the simulator cannot initialize its graphics backend. Check GPU access inside the container and the upstream EGL or GLX instructions.
- **The arm moves in the wrong direction** when coordinate conventions or scaling differ. Compare one recorded command before and after conversion, including the gripper channel.

For custom data conversion, normalization statistics and policy serving, see the [openpi walkthrough](openpi.md).

## Reading the physical task horizon

The [official evaluation](https://www.pi.website/blog/pi1) covers roughly 300 generated instructions, over 10,000 episodes and 600 hours across multiple models and development versions. Evaluation scenes were held out and objects were acquired for testing. Prompt novelty varied by duration. The authors found training overlap for 49% of the shortest quartile and none for the longest quartile.

| Measure | Interpretation |
| --- | --- |
| Reference duration | Time an expert needs to teleoperate the same robot through the task |
| Task progress | Credit for successfully completed steps within an episode |
| Physical task horizon | Reference duration where the fitted progress curve reaches 50% |
| Throughput | Successful completions per hour of operation |

The reported horizons are **8 seconds for π₀.₅, 39 seconds for π₀.₇ and just under 7 minutes for π₁**. A seven-minute reference task can receive partial credit even if the final step fails. The threshold measures expected progress, so it cannot be read as a 50% probability of completing every step or as the robot’s uninterrupted runtime.

The household demonstrations include tasks lasting up to 30 minutes after additional skill adaptation. They illustrate behavior on selected tasks. The fitted horizon summarizes a distribution of instructions. Both results can hold at the same time.

## Comparing π₁ with existing policies

- **[π₀ and π₀.₅](openpi.md)** provide concrete examples of action normalization, robot adapters and policy serving. The π₁ publication describes a separate model. The openpi commands on that page apply to the listed checkpoints only.
- **[Fast-WAM](../wam/fast-wam.md)** also uses video supervision. Compare what the video branch learns and which computations run at execution time. π₁ additionally exposes task and motion reasoning as distinct parts of control.
- **[Unified-RUA](../../agents/unified-rua.md)** routes a turn toward deliberation or direct trajectory decoding. π₁ updates reasoning at multiple rates and generates actions asynchronously. A timing comparison needs the age of the observation used for each command as well as inference latency.
