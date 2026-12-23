# Ora · Amazon Frontier AI & Robotics

[English](ora.md) · [VLA 模型](README_ZH.md) · [Agent 技术路线对比](../../analysis/agents/README_ZH.md)

> [Ora: Real-Time, Long-Context Robot Intelligence](https://ora-omni.github.io/) · [GitHub](https://github.com/amazon-far/Ora) · [BF16 policy](https://huggingface.co/Amazon-FAR/Ora-BF16)

## 为什么双臂操作需要长上下文？

以清理桌面上的塑料瓶为例。一条机械臂挡住俯视相机时，另一只夹爪松开了瓶子。下一帧只拍到空夹爪，很难判断瓶子进了回收箱还是掉在箱外。结合遮挡前的画面、先前的动作和任务要求，模型可以判断接下来应检查哪里，再用新观测确认结果。

Amazon FAR 将 Ora 称为 Realtime Omni Action Model（ROMA）。[模型卡](https://huggingface.co/Amazon-FAR/Ora-BF16)标明其基础模型为 Qwen3.5-9B。Ora 在同一序列中交错处理视觉上下文、语言与动作词元。策略直接生成机器人控制指令，因此归入 VLA。它还能决定何时推理，这一点与 [Unified-RUA](../../agents/unified-rua_ZH.md) 有关。

## 策略结构与执行闭环

```mermaid
flowchart TD
  A[俯视与左右腕部画面] --> B[相机图像处理器]
  B --> C[共享交互历史]
  D[任务指令] --> C
  C --> E[Ora 9B 策略]
  F[可选的 DFlash2 候选词元] -.-> E
  E -->|文本推理| C
  E -->|动作词元| G[动作解码]
  G --> H[YAM 双臂执行端]
  H --> A
```

*依据[官方实现](https://github.com/amazon-far/Ora)和[运行指南](https://github.com/amazon-far/Ora/blob/main/docs/playground-quickstart.md)绘制的系统结构图。图中展示组件间的数据流，未展开模型内部的注意力连接。*

1. **获取观测。** YAM 系统使用一台俯视相机和两台腕部相机。俯视画面提供回收箱与双臂的相对位置。当手指遮住瓶口时，腕部视角可补充近距离接触信息。
2. **更新上下文。** 策略权重附带相机处理器、文本分词器和动作分词器。部署时应使用与权重配套的组件，否则即使服务可以生成词元，解码端也可能将其解释成错误的控制量。
3. **推理与执行。** 策略可以在运动过程中生成与当前任务相关的文本，例如将子目标从“接近瓶子”更新为“检查瓶子是否入箱”。动作解码器把策略生成的动作表示还原为执行端可用的指令。
4. **核对结果。** 将指令与后续观测对照。松开夹爪只说明发出了释放指令，后续画面中瓶子稳定留在箱内，才说明这一步完成。回看失败轨迹时应分别检查这两件事。

## 控制频率、推理预算与上下文窗口

[官方介绍](https://github.com/amazon-far/Ora)给出了 30 Hz 控制频率、167 毫秒单步预算和最多 100 万词元的上下文容量。三个数值分别对应执行、计算和历史信息。

| 指标 | 实际含义 |
| --- | --- |
| 30 Hz | 执行端约每 33.3 毫秒消费一次控制指令。 |
| 167 毫秒 | 这段时间约覆盖 5 个控制周期。仅凭这个比值无法确定动作分词器的片段长度。 |
| 100 万词元 | 团队估计可覆盖约 5 至 10 分钟交互。图像输入频率与推理文本长度都会改变实际覆盖时长。 |
| 131,072 词元 | 官方仿真与真机预设采用这一上下文上限，每轮文本上限为 2,048 词元。 |

**推理与执行的重叠时间决定是否停顿。** 假设开始下一轮推理时，队列中还有 120 毫秒的动作。若新指令在 150 毫秒后到达，即使推理耗时低于 167 毫秒，执行端仍会出现 30 毫秒空档。这个算例说明，记录延迟时还要保留图像采集、推理开始、指令到达和上一段动作结束的时间戳，并统计空档次数与持续时间。

## 推测解码与权重精度

DFlash2 先提出一组候选词元，Ora 主策略负责验证并确定最终输出。如果多个候选连续通过验证，一次主模型计算就可以推进多个词元。被拒绝的候选也会消耗算力，因此在同一台 GPU、同一任务和种子下分别开启与关闭草稿模型，才能判断实际收益。

| 官方选项 | 权重与运行条件 |
| --- | --- |
| `bf16` | 量化前的参考权重，可用于检查降低精度后的数值变化。 |
| `fp8` | 部分投影层使用 FP8，每个输出行有独立缩放因子。官方体验环境默认采用该配置。 |
| `mixed` | MLP 权重采用 NVFP4，部分投影层采用 FP8。官方运行指南要求使用 Blackwell GPU。 |

[权重列表](https://github.com/amazon-far/Ora#checkpoints)为每种策略精度提供匹配的草稿模型。官方采用 SGLang 提高多工作站共享 GPU 时的总吞吐量，采用 TensorRT-LLM 降低单台机器人等待动作的延迟。比较后端时应固定精度、上下文长度、草稿模型和工作站数量。

## 训练方法与公开范围

团队披露了真实机器人动作数据训练和同策略强化学习（on-policy RL）。同策略学习使用当前策略与环境交互产生的轨迹，因此能遇到自身行为导致的状态，例如示教中很少出现的夹持偏差。[训练章节](https://github.com/amazon-far/Ora#training)和[模型卡](https://huggingface.co/Amazon-FAR/Ora-BF16)尚未给出完整训练配方、奖励定义与强化学习实现。现有权重可用于推理和评测。

## 运行 YAM 双臂仿真

[快速入门](https://github.com/amazon-far/Ora/blob/main/docs/playground-quickstart.md)要求使用 x86-64 Linux、NVIDIA GPU、CUDA 13 驱动及工具包，并能访问仿真资源和 Hugging Face。SGLang 首次启动需要用 `nvcc` 编译内核。以下命令在 GPU 主机执行。

```bash
nvidia-smi
nvcc --version
git clone --recurse-submodules https://github.com/amazon-far/Ora.git
cd Ora
git rev-parse HEAD
scripts/playground.sh --setup --gpus 0 --stations 1 --engine sglang --precision fp8 --drafter none
```

上面的配置先运行单个策略服务，关闭推测解码。使用远程 GPU 时，在本地电脑执行下列命令，将 `gpu-host` 替换为实际 SSH 地址。

```bash
ssh -N -L 18770:127.0.0.1:8770 gpu-host
```

1. 通过隧道打开 `http://127.0.0.1:18770` ，在主机本地则打开 `http://127.0.0.1:8770` 。在 **Scene** 面板中选择塑料瓶回收任务及场景变体，首次运行保留原始指令。
2. 点击 **Play** ，对照推理文本、三路画面和双臂运动。观察瓶子最后一次清晰可见的位置、抬升时是否随夹爪移动，以及释放后的落点。
3. 停止工作站，再用下列命令启用配套草稿模型。保持场景与指令一致，观察等待时间的变化。

```bash
scripts/playground.sh --stop
scripts/playground.sh --setup --gpus 0 --stations 1 --engine sglang --precision fp8
```

其他评测服务使用同一张 GPU 前，执行 `scripts/playground.sh --stop` 。内核编译失败时检查 `CUDA_HOME` 和 `nvcc` ，场景加载失败时检查子模块与资源下载，网页无法连接时检查 SSH 转发和远端监听端口。

## 分别评测视觉推理与操作能力

下面的 [ERQA 示例](https://github.com/amazon-far/Ora#run-lmms-evaluations)运行一道图像问答题。打开终端输出目录下的 `result.json` 查看评分。单题结果仅用于检查推理和打分链路。

```bash
CUDA_VISIBLE_DEVICES=0 bash scripts/eval/run_ora_lmms_eval.sh --setup --backend sglang --precision fp8 --tasks erqa --limit 1
```

闭环操作评测按[无界面 ABC 指南](https://github.com/amazon-far/Ora/blob/main/docs/workflows/evaluations.md)启动专用工作站，先以种子 0 运行 `put_plastic_bottles_in_bin` ，查看 `seed-000.json` 。先检查 `status` 再统计 `success` 。仿真启动异常和完整执行后抓取失败需要分别排查。

全套评测包含 29 个任务，每项 20 个种子，共 580 次试验。运行器会跳过已有结果文件，包括记录错误的文件。不同精度、推理后端和草稿模型配置应分别使用独立输出目录。汇总时将 `report.json` 与预期回合数对照，分开报告运行异常和任务失败。

## 迁移到实体机器人

[真机流程](https://github.com/amazon-far/Ora#use-the-real-robot-playground)将 GPU 服务与连接双臂的控制主机分开。真机预设使用对应的相机图像尺寸。启用运动前需核对 CAN 适配器与左右臂的映射、腕部相机顺序、实测关节位置和初始姿态。左右腕画面互换时，两幅图像可能都正常，但所属机械臂已经错位。迁移到其他本体还需适配执行端与动作约定。
