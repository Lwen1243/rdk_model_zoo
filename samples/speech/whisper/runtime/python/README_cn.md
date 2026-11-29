# Whisper ASR Python 示例

[English](./README.md) | 简体中文

本示例将一个英语或中文 WAV 文件转录为 UTF-8 文本。每个文件处理一个 30 秒窗口，短音频补零，长音频取前 30 秒。

## 环境依赖

请使用可加载板端 `hbm_runtime` 的 RDK X5 Python 环境运行编码器。默认的 ONNX 解码器使用 ONNX Runtime 的 CPU 后端，读取 PCM WAV 和重采样可使用 NumPy 和 SciPy。若缺少依赖，可在该环境中安装。

```bash
sudo apt install python3-numpy python3-scipy python3-pip
python3 -m pip install onnxruntime
```

## 目录结构

```text
.
|-- main.py                # 识别 WAV 文件并保存文本
|-- whisper.py             # 加载编码器、解码器并生成文本 token
|-- whisper_preprocess.py  # 处理音频并生成 log-Mel 特征
|-- README.md              # 英文使用说明
|-- README_cn.md           # 中文使用说明
`-- run.sh                 # 选择部署文件并启动 main.py
```

## 参数说明

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `--encoder-model-path` | BPU 编码器 `.bin` 模型路径。 | `../../model/whisper_encoder_tiny_80x3000_x5.bin` |
| `--decoder-model-path` | CPU ONNX 解码器或编译好的解码器。 | 优先 `../../model/whisper_decoder_tiny.onnx`，其次选可用的归档解码器 |
| `--vocab-path` | 检查点配套词表。 | 优先 `../../model/multilingual.tiktoken`，其次为 `../../model/vocab_<language>.txt` |
| `--mel-filters-path` | Mel 滤波器组数据文件路径。 | `../../model/mel_80_filters.txt` |
| `--priority` | 模型优先级，范围 `0~255`。 | `0` |
| `--bpu-cores` | 用于推理的 BPU 核索引。 | `0` |
| `--test-audio` | 测试输入音频文件路径（WAV）。 | `../../test_data/test_audio.wav` |
| `--text-save-path` | 转录文本保存路径。 | `../../test_data/result.txt` |
| `--language` | 转录语言，可选 `en` 或 `zh`。 | `en` |

## 快速运行

准备好部署文件后，在板端的本目录中执行以下命令。[模型准备说明](../../model/README_cn.md)

```bash
bash run.sh
```

也可显式指定编码器、解码器和输入音频。

```bash
python3 main.py \
    --encoder-model-path ../../model/whisper_encoder_tiny_80x3000_x5.bin \
    --decoder-model-path ../../model/whisper_decoder_tiny.onnx \
    --test-audio ../../test_data/test_audio.wav \
    --language en
```

文本默认写入 `../../test_data/result.txt`。自带 WAV 的参考文本为 `Please open the window.`。[示例参考文本](../../test_data/reference.json)

## 源码参考

`WhisperConfig` 保存模型、词表和 Mel 滤波器配置，`Whisper.predict()` 接收单声道波形并返回转录文本。[源码文档说明](../../../../../docs/source_reference/README.md)
