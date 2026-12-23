# Robot Manipulation Agents Compared

[简体中文](README_ZH.md) · [Embodied Manipulation](../../README.md) · [Agent profiles](../../agents/README.md)

A robot asked to move a cup into a tray must identify the cup, approach it, grasp it and check that it moved. If the fingers close on empty space, the next decision depends on who can see the failure and who can change the motion. The five systems below assign those responsibilities differently.

## Control interfaces

| System | What the agent emits | How motion changes |
| --- | --- | --- |
| [GPT-6 Astra](../../agents/gpt-as-policy.md) | Target pose or review of a π0.5 proposal | Host checks and executes a segment |
| [π0.5 + Astra](../../agents/pi05-call-astra.md) | Recovery decision after a learned trigger | π0.5 normally acts, Astra intervenes selectively |
| [GPT-Policy](../../agents/gpt-policy.md) | Structured request conditioned on examples and feedback | An adapter interprets each request |
| [Fast-RUA](../../agents/fast-rua.md) | Python calls to perception and motion tools | Persistent session reuses measurements |
| [Unified-RUA](../../agents/unified-rua.md) | Text, tools or continuous trajectory coefficients | One model routes each turn and decodes motion |

## A missed grasp, traced across systems

The following walkthrough illustrates control flow. The papers did not evaluate a shared cup task.

### Direct control and proposal review

Astra can propose a corrected approach pose from the latest view. In hybrid mode it can instead inspect a candidate from π0.5. A proposal that still moves toward the tray assumes the cup was lifted. Rejecting that proposal can prevent a wasted transport step. To tell whether review helped, compare the proposed target with the executed one and check the next image.

### Selective intervention

With a learned CALL trigger, the first question is whether the local policy requests help. A missed trigger leaves the recovery model idle even if it could repair the grasp. Frequent unnecessary calls add waiting time. Measure missed failures, calls that led to a correction and successful recoveries separately.

### Adaptation through context

GPT-Policy uses demonstrations and interaction history with fixed model parameters. A goal photo shows the final arrangement. A video can reveal the approach direction. A robot demonstration paired with poses adds metric information. A controlled comparison varies one reference type at a time while keeping the robot, tools and starting state fixed.

### Explicit geometry and code execution

Fast-RUA can request a new mask and measurement after contact. If the cup shifted, the previous coordinates remain valid Python variables but describe an earlier scene. Comparing the mask, estimated position and executed target distinguishes a stale measurement from a controller error. Training on successful tool use changes the model parameters before deployment.

### Learned trajectory generation

Unified-RUA can revise the subgoal or generate another chunk from the new view. A correct subgoal paired with consistent lateral drift points toward action scaling or frame alignment. Repeated transport attempts with an empty gripper instead suggest that the task state needs revision. Recording the selected route alongside the executed trajectory makes these cases distinguishable.

## What changes under a deadline?

[Unified-RUA, Table 2](https://arxiv.org/html/2612.16356v1#S4) compares 42 simulated dialogue and pick-and-place episodes across seven unseen scenes. The unrestricted condition pauses simulation during deliberation. The timed condition charges inference and tool waits against 300 steps at 20 Hz.

| System | Unrestricted | Within 15 s | Median episode duration |
| --- | ---: | ---: | ---: |
| Fast-RUA-4B | 78.6% | 23.8% | 16.4 s |
| Fast-RUA-27B | 100% | 0% | 44.4 s |
| Unified-RUA-4B | 90.5% | 85.7% | 10.2 s |

Fast-RUA-27B completed every unrestricted episode yet missed every deadline in this setup. The result isolates a practical distinction between reaching a goal eventually and completing it within a time budget. It applies to this simulation configuration. Different serving hardware, draft decoding or tool backends can change waiting time.

## Designing a comparable evaluation

1. **Match information.** Record RGB, depth, calibration, demonstrations and available tools. A depth-based measurement changes what the policy can observe.
2. **Match execution.** Use the same layouts, seeds, reset rules and terminal checks. Report how long a call or chunk moves the arm. A tool call may execute several motions.
3. **Measure time end to end.** Report wall time, success before deadline, median and tail latency. Keep model decoding, perception and movement timestamps so overlapping work is counted only once.
4. **Separate recovery from initial success.** Count failures detected, corrections attempted and goals recovered. A correct diagnosis still requires an executable correction.

## Long-context VLA policies

[Ora](../../models/vla/ora.md) interleaves reasoning and action tokens. Fast-RUA executes Python tools, while Unified-RUA decodes trajectory coefficients in parallel. Compare motion duration per decision, queue underruns and total task time across these systems.
