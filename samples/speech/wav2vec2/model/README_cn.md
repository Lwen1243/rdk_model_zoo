# Wav2Vec2 Base 960h 模型文件

[English](./README.md) | 简体中文

## RDK X5 实板评测使用的模型

编译 `facebook/wav2vec2-base-960h`，将生成的 `wav2vec2_base_960h_1x65535_x5.bin` 与自带的英文 CTC 词表放在本目录。模型输入为 16 kHz 单声道音频，每次 65,535 个采样点。[模型转换步骤](../conversion/README_cn.md) · [配套词表](./vocab.json)

在板端的本目录执行以下命令，可核对实测 WER 和耗时所用的模型文件。该文件的 SHA-256 为 `a7f81ce77a3c94488b17ab074df6cd09e3d2ae5b23dc1de25e28cff9db51afbf`。[实板评测记录](../evaluator/results/librispeech-test-clean-x5/summary.json)

```bash
sha256sum wav2vec2_base_960h_1x65535_x5.bin
```

## 下载归档预编译模型

在本目录执行以下命令，可从 Model Zoo 归档下载 `wav2vec2_base_1x246000_nv12.bin`。

```bash
bash download.sh
```

Python 启动脚本先在本目录和 `/opt/hobot/model/x5/basic` 中查找实测模型文件名，再查找归档模型文件名。可用 `--model-path` 指定模型，使用其他检查点时可用 `--vocab-path` 指定对应的词表。[Python 推理说明](../runtime/python/README_cn.md)
