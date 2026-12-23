# Ora · Amazon Frontier AI & Robotics

[简体中文](ora_ZH.md) · [VLA models](README.md) · [Agent comparison](../../analysis/agents/README.md)

> [Ora: Real-Time, Long-Context Robot Intelligence](https://ora-omni.github.io/) · [GitHub](https://github.com/amazon-far/Ora) · [BF16 policy](https://huggingface.co/Amazon-FAR/Ora-BF16)

## Why retain the interaction history?

Imagine a robot clearing bottles from a table. One arm briefly blocks the overhead camera while the other releases a bottle. A single frame may show an empty gripper without revealing whether the bottle reached the bin. Earlier views, the instruction and the preceding movement help distinguish a completed placement from a dropped object. A fresh observation is still needed to verify the outcome.

Amazon FAR calls Ora a Realtime Omni Action Model (ROMA). The [model card](https://huggingface.co/Amazon-FAR/Ora-BF16) identifies Qwen3.5-9B as the base. Ora interleaves visual context, language and action tokens in one sequence. The policy produces robot commands directly, which places it alongside VLA policies. Its ability to decide when to reason also connects it to [Unified-RUA](../../agents/unified-rua.md).

## Policy and execution loop

```mermaid
flowchart TD
  A[Overhead and wrist views] --> B[Camera processor]
  B --> C[Shared interaction history]
  D[Task instruction] --> C
  C --> E[Ora 9B policy]
  F[Optional DFlash2 proposals] -.-> E
  E -->|Text| C
  E -->|Action tokens| G[Action decoder]
  G --> H[Bimanual YAM station]
  H --> A
```

*Functional diagram based on the [release](https://github.com/amazon-far/Ora) and [playground guide](https://github.com/amazon-far/Ora/blob/main/docs/playground-quickstart.md). It shows data flow across components. The internal attention layout is omitted.*

1. **Observe.** The YAM setup has an overhead camera and one camera on each wrist. The overhead view locates the bin relative to the arms. A wrist view can resolve contact when the fingers obscure the target from above.
2. **Update context.** The policy release includes the camera processor and separate text and action tokenizers. Keeping these assets aligned with the checkpoint matters because the same token index must retain its meaning when commands are decoded.
3. **Reason and act.** The policy can generate task-relevant text between movements. For example, the goal can change from reaching for a bottle to checking its placement. The action decoder converts the policy’s action representation into commands for the station.
4. **Verify.** Compare the command with the next observation. A commanded release shows intent. Seeing the bottle remain inside the bin supplies evidence of task progress. This distinction matters when reviewing a failed trial in the playground.

## Three different timing and memory limits

The [official overview](https://github.com/amazon-far/Ora#ora-real-time-long-context-robot-intelligence) describes 30 Hz control, a 167 ms step budget and a context of up to one million tokens. They measure different parts of the system.

| Quantity | Practical interpretation |
| --- | --- |
| 30 Hz | The actuator interface consumes a command about every 33.3 ms. |
| 167 ms | About five control periods fit in this budget. This arithmetic alone does not determine the action tokenizer’s chunk length. |
| 1M tokens | The team estimates 5–10 minutes of interaction at the reported input rates. Image frequency and text length affect how much time fits. |
| 131,072 tokens | The published simulation and real presets use this context limit and allow 2,048 text tokens per turn. |

**Overlap matters.** Suppose 120 ms of motion remains queued when the next inference starts. If new commands arrive after 150 ms, the queue runs dry for 30 ms even though inference finished within 167 ms. This example explains why a useful trace includes image capture, inference start, command arrival and the end of the previous motion. Report the frequency and duration of gaps alongside average latency.

## Speculative decoding and weight formats

DFlash2 proposes a block of tokens. Ora verifies the proposal and determines the accepted output. When several candidates are accepted together, one verification pass can advance generation by several tokens. Rejected proposals still consume compute. Comparing the same task with and without the drafter helps determine whether the extra work pays off for a particular GPU and workload.

| Release option | What changes |
| --- | --- |
| `bf16` | Reference weights before quantization. Useful for isolating numerical changes. |
| `fp8` | Selected projections use FP8 with a scale per output row. The playground defaults to this format. |
| `mixed` | NVFP4 for MLP weights and FP8 for selected projections. The release requires Blackwell GPUs for this path. |

The [checkpoint list](https://github.com/amazon-far/Ora#checkpoints) pairs each policy format with a matching drafter. SGLang targets aggregate throughput across stations. TensorRT-LLM targets low latency for an individual robot. To isolate the backend effect, hold precision, context length, drafter and station count constant.

## Training evidence

The authors describe training on real robot actions and on-policy reinforcement learning. In on-policy learning, the current policy visits states induced by its own actions, including imperfect grasps that a demonstration may rarely contain. The [training section](https://github.com/amazon-far/Ora#training) and [model card](https://huggingface.co/Amazon-FAR/Ora-BF16) leave the full recipe, reward definition and RL implementation pending. The released checkpoints support inference experiments independently of those training details.

## Run the simulated YAM station

The [quickstart](https://github.com/amazon-far/Ora/blob/main/docs/playground-quickstart.md) specifies x86-64 Linux, an NVIDIA GPU, CUDA 13 drivers and toolkit, and access to the simulator assets and Hugging Face. The first SGLang launch compiles kernels with `nvcc`. Run the following on the GPU host.

```bash
nvidia-smi
nvcc --version
git clone --recurse-submodules https://github.com/amazon-far/Ora.git
cd Ora
git rev-parse HEAD
scripts/playground.sh --setup --gpus 0 --stations 1 --engine sglang --precision fp8 --drafter none
```

This starts a single policy without speculative decoding. For a remote GPU host, replace `gpu-host` with its SSH address and run the tunnel on the local computer.

```bash
ssh -N -L 18770:127.0.0.1:8770 gpu-host
```

1. Open `http://127.0.0.1:18770` through the tunnel or `http://127.0.0.1:8770` on the host. In **Scene** choose the bottle collection task, select a variation and retain the original instruction for the first run.
2. Press **Play** and compare the chat, three camera views and simulated arms. Note where the bottle was last visible, whether it moved with the gripper and where it landed.
3. Stop the station, then start the same configuration with the matching drafter enabled. Repeat the same variation before changing the instruction.

```bash
scripts/playground.sh --stop
scripts/playground.sh --setup --gpus 0 --stations 1 --engine sglang --precision fp8
```

Stop the playground with `scripts/playground.sh --stop` before running another service on the same GPU. If startup fails, check `CUDA_HOME` and `nvcc` for compilation errors, the pinned submodule and asset downloads for scene errors, and SSH forwarding for browser connection errors.

## Evaluate reasoning and manipulation separately

The following [ERQA example](https://github.com/amazon-far/Ora#run-lmms-evaluations) checks a single image question. Inspect `result.json` in the printed output directory. One question checks the inference and scoring path only.

```bash
CUDA_VISIBLE_DEVICES=0 bash scripts/eval/run_ora_lmms_eval.sh --setup --backend sglang --precision fp8 --tasks erqa --limit 1
```

For closed-loop evaluation follow the [headless ABC guide](https://github.com/amazon-far/Ora/blob/main/docs/workflows/evaluations.md). Start its dedicated station, run `put_plastic_bottles_in_bin` with seed 0 and inspect `seed-000.json`. Check `status` before counting `success`. A simulator startup error and a completed failed grasp require different remedies.

The full matrix contains 29 tasks × 20 seeds = 580 trials. The runner skips existing result files, including errors. Use separate output directories for each precision, backend and drafter configuration. Compare `report.json` against the expected trial count and report errors separately from completed failures.

## Transfer to physical hardware

The [real YAM workflow](https://github.com/amazon-far/Ora#use-the-real-robot-playground) separates the GPU server from the computer connected to both arms. The real preset uses different camera shapes. Verify the CAN mapping, wrist camera order, measured joint positions and home pose before enabling motion. A swapped wrist view can produce plausible images attached to the wrong arm. A new robot requires a compatible station adapter and action convention.
