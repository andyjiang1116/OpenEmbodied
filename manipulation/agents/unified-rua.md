# Unified-RUA

[简体中文](unified-rua_ZH.md) · [Agent-Based Manipulation](README.md) · [Compare approaches](../analysis/agents/README.md)

> [Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent](https://arxiv.org/abs/2612.16356) · [Full paper](https://arxiv.org/html/2612.16356v1)

## When does the robot need to reason?

Consider a sorting task where a sensor reading determines the correct bin. The image shows where the bins are, but the sensor determines which one to use. Once the destination is known, the arm can approach it over several short movements. Repeating the sensor query and restating the plan before every movement would consume time without resolving any new uncertainty.

Unified-RUA gives a single vision-language model two ways to respond. It can generate text and call tools when information is missing, or decode a short continuous trajectory directly from the current context. The first capability connects it to [Fast-RUA](fast-rua.md). The second resembles the action chunks of [VLA policies](../models/vla/README.md). The design question is how to switch between them as observations change.

## Inside one decision

```mermaid
flowchart TD
  A[Images, instruction and subgoal] --> B{First token}
  B -->|Act| C[Parallel action queries]
  B -->|Deliberate| D[Reason, call tools and update subgoal]
  D --> C
  C --> E[Trajectory coefficients and gripper command]
  E --> F[Execute chunk and observe]
  F --> A
```

1. **Route the turn.** Greedy decoding selects the highest-scoring first token. An action marker starts parallel decoding immediately. The alternative path allows text and tool interaction before motion. The routing decision is learned through the output sequence.
2. **Reuse context.** A compact subgoal records the current objective across chunks. Within a turn, the transformer reuses cached attention keys and values for the shared prefix. The subgoal preserves task progress, while the cache saves repeated computation.
3. **Close the loop.** New images condition the next chunk. The model can revise the subgoal if the scene no longer matches the intended state. In the sorting example, an empty gripper after lifting would invalidate the transport step.

## From vocabulary scores to smooth motion

### Separate language and action outputs

The input embeddings and tied language head remain frozen. The model reserves 256 ordered vocabulary entries for numerical values. During ordinary text and tool generation, a mask excludes those entries before sampling. During trajectory decoding each parallel query can use only those entries. This prevents action symbols from appearing in a tool argument while letting the backbone learn how to use the same projection for motion.

### Decode coefficients in parallel

After the action marker, 25 single-arm queries are evaluated together. Each predicts a distribution over numerical bins. A two-hot training target assigns weight to the two neighboring bins around a coefficient. At inference the weighted mean converts probabilities back into a scalar. For example, probabilities of 0.25 and 0.75 at values 0.2 and 0.3 yield 0.275. This illustrative calculation explains how discrete bins can represent intermediate values.

The model represents motion relative to the tool center point (TCP) at the start of the chunk. It combines Legendre polynomial basis functions with the decoded coefficients to reconstruct motion over time. Changing a coefficient affects the shape of a segment across several time steps. The controller samples that curve at the execution rate. The bimanual configuration uses 50 queries for both arms.

One forward pass covers the parallel trajectory queries. Earlier reasoning and tool calls can still require multiple decoding steps. The [method and algorithms](https://arxiv.org/html/2612.16356v1#S3) describe both paths.

## Training and supervision

The authors adapt RoboBrain2.5-4B with LoRA and merge the adapters before evaluation. Offline supervised fine-tuning comprises 20,000 base steps and 1,200 steps for subgoal alignment. The mixture assigns 83.5% to robot trajectories, 11.5% to visual question answering and 5% to general tool schemas.

The loss adds causal cross-entropy for language and tool tokens to the mean cross-entropy across action queries. The language term teaches response order and tool syntax. The action term supervises numerical distributions in parallel. During training, stochastic attention masking and occasional removal of proprioceptive inputs discourage reliance on correlations such as a familiar arm posture always preceding the same move.

## Reading the experiments

[Tables 1 and 2](https://arxiv.org/html/2612.16356v1#S4) report the following results for Unified-RUA-4B.

| Evaluation | Sample | Result |
| --- | --- | --- |
| [LIBERO](../benchmarks/libero.md) | 2,000 episodes across four suites | 95.4% success |
| [RoboTwin 2.0](../benchmarks/robotwin-2.md) | 2,000 windows, 50 tasks, five embodiments | 6.71 mm mean absolute TCP error, 1.80° rotation error, 98.7% gripper accuracy |
| Sensor-based sorting | 20 MuJoCo episodes | 85% with or without the time limit |
| Dialogue and pick-and-place | 42 MuJoCo episodes in seven unseen scenes | 90.5% unrestricted, 85.7% within 15 s |

The bimanual metrics describe prediction quality over windows. A gripper can match its reference state while missing an object. A full-task success rate would require a separate terminal check. Likewise, zero action-token leakage over 4,933 language and tool items measures output separation. It does not establish that every answer or tool argument was correct.

## Timing a deployment

At 20 Hz the controller consumes one sample every 50 ms. Eight samples cover 400 ms. On one RTX PRO 6000 at batch size one, the paper reports a mean of 204.2 ms per chunk across episodes and a median of 95.0 ms during routine motion. These statistics cover different portions of execution. A mean below 400 ms can still hide a pause on a long reasoning turn.

For a replay, log the observation time, selected route, tool completion time, chunk readiness and last executed sample. Check whether the new chunk was ready when the previous one ended. For a failed transfer, inspect the camera views, starting TCP frame, action scaling and gripper convention before attributing the failure to task reasoning.
