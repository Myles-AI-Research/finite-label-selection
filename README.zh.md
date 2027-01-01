# 有限标签与共享随机性下的无偏候选选择

[English](README.md)

[阅读论文（PDF）](paper/output/pdf/finite-labels-en.pdf) · [LaTeX 源文件](paper/paper.tex) · [重新编译预印本](paper/BUILD.md) · [Lean 证明](lean/README.md) · [有理数证书](paper/LEAN.md) · [复现数学结果](paper/README.md) · [CPU](runtime/README.md) · [GPU](runtime/GPU.md) · [MIT 和 CC BY 4.0](LICENSING.md)

语言模型可以为下一个词元提出多个候选。验证器可以复用其中一个，也可以重新抽样来替换，但每个词元最终出现的概率必须与目标模型赋予它的概率完全一致。如果验证器对每个候选都只能看到一个简短的标签，会损失多少直接复用的机会？

在有**两个独立候选和三个标签**时，与掌握完整信息的选择器相比，最优固定编码方案的损失至多为 **4 个百分点**，且这个界无法改进。让编码器和选择器共享随机种子，可以把最坏情况下的精确损失降至**约 3.76351 个百分点**。哪怕只是抛硬币在两条规则之间选择，也已有帮助。要达到最优的通用划分分布，可选方案的数量须达到连续统的基数。

![两个独立候选和三个标签下的损失曲线。共享规则降低了最大损失。](loss.svg)

*虚线有三个峰。共享随机性将风险分摊到整个区间，降低了最高点。这个保证针对最坏情况。对于某些输入，固定规则可能更好。*

[预印本](paper/output/pdf/finite-labels-en.pdf)现采用 JMLR 预印本样式。定理编号、数学结论和实验记录均未改变。[旧版源文件](paper/paper.typ)仍可用于对照。

## 结果与依据

| 问题 | 结论 | 核验位置 |
| --- | --- | --- |
| 共享随机性何时有帮助？ | 对于任意固定的独立候选数 $k\ge 2$，当且仅当标签预算 $m\ge 3$ 时有帮助。 | 定理 4C 和[有限情形核验](paper/checks/threshold.py) |
| 只在有限个选项间随机抽选，代价有多大？ | 对于两个候选和三个标签，当公开可选的方案至多有 $s$ 种时，额外损失的量级为 $1/s^2$。 | 定理 4A、推论 4B 和[有理数证书](paper/checks/saddle.py) |
| 哪些部分已完成形式化？ | 独立候选情形的极小极大恒等式、两个极限、三标签情形的精确鞍点及其唯一性，以及共享随机性起作用的阈值，都有 Lean 证明。命题 6 只完成了部分形式化。 | [定理索引](lean/README.md)、[内核审计](lean/audit.txt)和[早期证书](paper/LEAN.md) |
| 能加快生成吗？ | 在配对的 TinyStories 上下文中，固定标签提高了直接返回候选的概率。在 CPU 和 GPU 上，仅使用目标模型生成都快于所有受测的推测解码方法。 | 附录 E 和 F、[CPU 核验](runtime/validation.txt)和 [GPU 核验](runtime/gpu-check.txt) |

两个分布都已知。给定共享种子后，所有位置都使用相同的编码规则，每次出现候选时都使用新的私有随机性，即使候选重复也不例外。不同位置若使用不同规则，可能取得更好的结果。直接返回一个候选与重新抽样替换时碰巧抽中某个候选，是两个不同的事件。附录 C 讨论了连续三次不放回抽样的一种特定投影。

## 减少等待次数，能让推测解码更快吗？

当请求的长度固定为 40 个词元时，主机可以先将若干轮任务排入队列，再查询 GPU 已经生成了多少个词元。我们把同样的做法也用于普通生成。在一台笔记本电脑的 GPU 上，分别使用 TinyStories 8M 和 28M 作为目标模型，八标签方案的吞吐量都提高了约 4%。**普通生成的增幅更大**，速度仍然最快。使用 28M 时，普通生成每秒输出 553.23 个词元，八标签方案为 483.61 个。两种调度方式下，全部 144 对输出的摘要值和计数器都一致。实验没有测试即时停止或流式输出的延迟。

参见[配对实验及其局限](runtime/BATCH.md)和附录 F.5。运行 `python -B runtime/batch_check.py`，即可离线检查记录并试运行调度循环。

## 帮助完成形式化

*我需要一个能依靠的人（I need someone to Lean on.）*

请从[定理 1](lean/FiniteLabels/Minimax.lean)和[它的两个极限](lean/FiniteLabels/Limits.lean)开始。对于连续的三标签博弈，[定理 4A](lean/FiniteLabels/Unique.lean) 证明了最优划分分布的唯一性。[定理 4C](lean/FiniteLabels/Threshold.lean) 确定了何时仅有两个公开选项就足以改善最坏情况下的保证。

接下来，我们希望有人能证明连续三次抽样时**命题 6 中的上界**。[投影](lean/FiniteLabels/Projection.lean)、[压缩界](lean/FiniteLabels/GroupCuts.lean)和[选择器](lean/FiniteLabels/Selecting.lean)已分别通过核验。尚缺的一步，是把压缩后低概率词元的容量转化为一条对观测到的标签列表可行的规则。[证明指南](lean/README.md)列出了接口和另外两个尚待证明的下界。欢迎提交规模小、内容自足的拉取请求。

若要使用 Lean 4.33.1 重放 Mathlib 证明，请从仓库根目录开始。进入 Lean 目录后，前两条 Lake 命令会下载依赖及其缓存。

```sh
cd lean
lake update
lake exe cache get
lake env python3 -B audit.py --replay
```

## 离线核验发布版本

在刚检出的仓库副本中，使用标准 Python 并保持断言开启，运行以下命令。参考环境使用 Python 3.13.7。脚本会核验文件清单，重新计算有限示例，并在临时目录中审计已记录的实验。无需模型、网络连接或 GPU。

```sh
python -B check.py
```

若要检查独立的整数证书，请使用 Lean 4.8.0，在仓库根目录运行 `python -B check.py --lean`，或直接运行 `lean -j 1 paper/FiniteLabels.lean`。这个独立文件只导入 Init。离线命令不会重新编译 Mathlib 证明。若要编译论文，请先按[配置说明](paper/BUILD.md)完成设置，再加上 `--pdf`。JMLR 官方样式需单独下载，并通过 SHA-256 核验。清单按文件的精确字节内容记录。修改或重新计时时请使用干净的副本。

## 实现与局限

[线性时间的双候选验证器](runtime/ALGORITHM.md)提供[精确有理数参考实现](runtime/rational.py)、[CPU 实现](runtime/selector.cpp)和 [CUDA 实现](runtime/device.cu)。计时所用的实现采用固定编码器。对于连续的共享随机抽选方案，我们评估了直接返回候选的概率，未测量速度。有限精度可能导致部分情形无法判定。[CPU 回归测试](runtime/edges.py)和 [GPU 测试规程](runtime/GPU.md)说明了开发时发现的数值失败情形和检查的覆盖范围。

## 工作来源

这是一篇由 AI 生成、供独立审阅的研究稿件。OpenAI Codex 推导了数学论证，编写并运行了程序，用 Lean 形式化了部分结果，并起草了正文。这些检查均在内部完成。该工作尚未经过外部同行评审。

论文注明了多草稿采样、拍卖、量化和主序理论方面的前人工作。特别是，[Prajapati 早期的原型](https://github.com/infinityscroll/speculative-decoding-counterexamples/tree/ded77311d1d233e217dfb25ebcce2a0818eb8e79)研究了分组、选择性替换以及连续提出候选时的一种投影。第 2 节、第 8 节和附录 C 说明了相关工作之间的关系。这里不分发上游代码归档、模型检查点、分词器或私人工作日志。

## 许可

原创软件和 Lean 证明源文件采用 [MIT 许可证](LICENSE)。原创论文、说明文字、图和表采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。署名时请注明作品标题、版本或提交记录以及来源链接，附上许可链接，并标明改动。

具体范围见[许可与署名](LICENSING.md)。第三方材料、依赖项、模型和分词器保留各自的条款。独立的 CSV 和 JSON 记录、日志及清单不在上述授权范围内。
