# 模型评测

[English](./README.md) | 简体中文

## Whisper Tiny 工具链验证

在转换主机上使用 `HB_ONNXRuntime` 运行量化编码器 ONNX，以浮点编码器输出为参照。校准使用了 45 条语音特征。[工具链验证记录](https://github.com/Lwen1243/RDK_x5_asr_docker/blob/649dcca75e9fbeb33b32709d3d0a1635d2c219f9/README.md#本机验证)

| 验证项 | 验证输入 | 结果 |
| --- | --- | --- |
| 编码器隐藏状态的余弦相似度 | 5 条未参与校准的样本 | 均值 **0.9960**，范围 0.9946～0.9972 |
| 量化与浮点编码器的转录一致性 | 另取 3 条合成英语语音，两种编码器使用同一 CPU 解码器 | **3/3** 条转录逐字一致 |

Whisper Tiny 在 RDK X5 实板上的数据集词错误率（WER）、端到端延迟和实时因子（RTF）仍待测量。

## 运行评测

准备好 Whisper Tiny 的编码器 `.bin`（`hbm_runtime`）、解码器 `.onnx`（ONNX Runtime CPU）、配套词表和 Mel 滤波器后，在 RDK X5 的本目录执行以下命令。[部署文件说明](../model/README_cn.md)

```bash
python3 eval.py
```

默认将 `../test_data/test_audio.wav` 的识别结果与参考文本对照，把逐条转录和各条 WER 的算术平均值写入 `whisper_asr_results.json`。评测自己的数据时，用 `--audio-dir` 指定存放录音的同一目录，用 `--ground-truth` 指定以文件名为键、参考文本为值的 JSON。可通过 `--json-save-path` 更改输出路径。[参考文本格式示例](../test_data/reference.json)
