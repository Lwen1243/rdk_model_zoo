# Wav2Vec2 模型说明

[English](./README.md) | 简体中文

本 Python 示例在 RDK X5 上使用 Wav2Vec2 Base 960h 识别英语语音。示例读取 WAV 文件，运行编译好的模型，通过 CTC 贪心解码将识别文本写入文件。

## 算法介绍

Wav2Vec2 是 Meta AI 开发的自监督语音表示学习模型，通过卷积特征编码器和基于 Transformer 的上下文网络从原始音频中学习上下文化的语音表示，并通过标注数据结合 CTC 进行微调用于自动语音识别（ASR）。

- **论文**: [wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations](https://arxiv.org/abs/2006.11477)
- **官方实现**: [facebookresearch/fairseq](https://github.com/facebookresearch/fairseq)

### 算法特点

- **自监督预训练**：通过对比学习从未标注音频数据中学习语音表示。
- **卷积编码器**：使用时域卷积将原始音频波形映射为潜在特征序列。
- **Transformer 上下文网络**：在潜在特征上构建上下文化表示。
- **CTC 解码**：使用连接时序分类（CTC）损失进行序列到序列 ASR 微调。

## 目录结构

```text
.
|-- conversion/       # 导出 ONNX、准备校准数据、编译 X5 模型
|-- evaluator/        # 板端评测、评分脚本与逐条识别结果
|-- model/            # 部署模型、词表和获取说明
|-- runtime/python/   # Python 推理入口和运行脚本
`-- test_data/        # 示例 WAV 与对应转录文本
```

## 快速体验

### Python

准备好模型文件后，在 RDK X5 的本示例目录下执行以下命令。脚本会选取示例目录或板端已安装的模型，识别自带的 WAV。[模型准备说明](./model/README_cn.md)

```bash
cd runtime/python
bash run.sh
```

## 模型转换

已有编译模型和配套词表时，可直接运行推理。要编译本次实板评测使用的 65,535 采样点模型，请参阅[模型转换说明](./conversion/README_cn.md)。

## 模型推理

Python 示例对每个音频文件处理一个输入窗口。模型选择、自定义音频和输出路径的用法见 [Python 推理说明](./runtime/python/README_cn.md)。

## 模型评估

LibriSpeech `test-clean` 共 2,620 条录音，其中 802 条能完整放入模型的单个输入窗口（16 kHz、65,535 个采样点）。RDK X5 实板评测了这 802 条，覆盖 40 位说话人，有 558 条的识别文本与参考文本完全一致。

| 语料级词错误率（WER） | 模型前向 P50 | 端到端 P50 | 端到端 P95 | 实时因子（RTF） |
| ---: | ---: | ---: | ---: | ---: |
| **5.49%**（355 次词编辑 / 6,464 个参考词） | 7.78 秒 | 8.09 秒 | 8.12 秒 | 2.69 |

评测说明中列出了板端配置、计时范围和复现命令。[评测说明与逐条结果](./evaluator/README_cn.md)

## 推理结果

运行自带的 `test_data/test_audio.wav` 后，RDK X5 将 **THE TRAIN IS COMING** 写入 `test_data/result.txt`，与参考文本及 X5 工具链量化仿真一致。[示例参考文本](./test_data/reference.json)

## License

本示例遵循 [Model Zoo 顶层许可证](../../../LICENSE)。
