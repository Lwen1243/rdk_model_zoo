# Wav2Vec2 ASR Python 示例

[English](./README.md) | 简体中文

本示例在 RDK X5 上运行编译好的 Wav2Vec2 Base 960h 模型，通过 CTC 贪心解码将一个 WAV 文件转录为英文，并将文本保存为 UTF-8 文件。

## 环境依赖

实板评测使用 RDK OS 3.5.0、Python 3.10.12 和 X5 的 `hbm_runtime`。请使用板端系统 Python。读取 WAV 和重采样需要 NumPy 和 SciPy，缺少时可执行以下命令。

```bash
sudo apt install python3-numpy python3-scipy
```

## 目录结构

```text
.
|-- main.py              # 识别音频文件并保存文本
|-- compare_accuracy.py  # 对比浮点与量化模型的 CTC 输出
|-- wav2vec2.py          # 加载模型、预处理波形并执行 CTC 解码
|-- README.md            # 英文使用说明
|-- README_cn.md         # 中文使用说明
`-- run.sh               # 选择部署模型并启动 main.py
```

## 参数说明

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `--model-path` | 量化 `.bin` 模型文件路径。 | `../../model/wav2vec2_base_960h_1x65535_x5.bin` |
| `--priority` | 模型优先级，范围 `0~255`。 | `0` |
| `--bpu-cores` | 用于推理的 BPU 核索引。 | `0` |
| `--test-audio` | 测试输入音频文件路径（WAV）。 | `../../test_data/test_audio.wav` |
| `--text-save-path` | 转录文本保存路径。 | `../../test_data/result.txt` |
| `--language` | 检查点的语言标签。Base 960h 识别英语。 | `en` |
| `--blank-id` | CTC 空白 token ID。 | `0` |
| `--vocab-path` | CTC 词表路径。 | 模型目录内的 `vocab.json` 或随样例提供的词表 |

## 快速运行

准备好模型文件后，在板端的本目录中执行以下命令。[模型准备说明](../../model/README_cn.md)

```bash
bash run.sh
```

也可显式指定模型、输入音频和输出文件。

```bash
python3 main.py \
    --model-path ../../model/wav2vec2_base_960h_1x65535_x5.bin \
    --test-audio ../../test_data/test_audio.wav \
    --text-save-path ../../test_data/result.txt
```

使用自带的 WAV 时，板端会将 `THE TRAIN IS COMING` 写入 `../../test_data/result.txt`。示例将输入混合为单声道，重采样至 16 kHz，每个文件处理一个窗口。实测模型对短音频补零，对超长音频只取前 65,535 个采样点（4.096 秒）。[示例参考文本](../../test_data/reference.json)

## 源码参考

`Wav2Vec2Config` 保存模型和解码配置，`Wav2Vec2.predict()` 接收单声道波形并返回识别文本。[源码文档说明](../../../../../docs/source_reference/README.md)

## 板端精度损失验证

`compare_accuracy.py` 对比浮点 ONNX 模型与 X5 编译模型的 CTC logits，输出以下指标。

- **余弦相似度（cosine similarity）**：工具链常用的量化损失指标，通常 `>= 0.95` 认为可接受；
- **逐帧 argmax 一致率**：直接预测贪心 CTC 解码结果是否变化，非空白帧一致率更有参考价值；
- **token 级 CER**：对比两条解码 token 序列的编辑距离；
- 数值误差统计（MAE / 最大绝对误差）。

### 第一步：在转换 PC 上导出浮点参考

转换完成得到 `wav2vec2_base.onnx` 后，在 PC 上运行一次，把浮点 logits 保存为 `.npz`（无需 BPU）：

```bash
python3 compare_accuracy.py \
    --float-onnx ../../model/wav2vec2_base.onnx \
    --test-audio ../../test_data/test_audio.wav \
    --save-float-logits ../../test_data/float_logits.npz
```

### 第二步：在板端对比

把 `float_logits.npz` 与编译产物 `.bin` 一起拷到板端后运行：

```bash
python3 compare_accuracy.py \
    --float-logits ../../test_data/float_logits.npz \
    --bin-model ../../model/wav2vec2_base_960h_1x65535_x5.bin \
    --test-audio ../../test_data/test_audio.wav
```

板端 CPU 性能足够时，也可以直接指定 `--float-onnx` 让 onnxruntime 在线计算浮点参考。

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `--float-onnx` | 浮点 ONNX 模型路径（opset 11）。 | 无 |
| `--float-logits` | 预先导出的浮点 logits `.npz`。 | 无 |
| `--bin-model` | BPU 量化 `.bin` 模型路径，省略则只导出浮点 logits。 | 无 |
| `--test-audio` / `--audio-dir` | 单条测试音频 / 音频目录（目录模式下结果为均值）。 | `../../test_data/test_audio.wav` |
| `--save-float-logits` | 浮点 logits 保存路径。 | 无 |
| `--cos-threshold` | 余弦相似度 PASS 阈值。 | `0.95` |
| `--blank-id` | CTC 空白 token ID。 | `0` |
| `--vocab-path` | CTC 词表路径。 | 模型目录内的 `vocab.json` 或随样例提供的词表 |
| `--priority` | X5 模型调度优先级。 | `0` |
| `--bpu-cores` | BPU 核索引。 | `0` |
| `--report-path` | JSON 报告保存路径。 | `../../test_data/wav2vec2_accuracy_report.json` |

运行结束会输出逐样本指标、多样本均值以及 `PASS/FAIL` 判定；当余弦相似度低于阈值时，建议检查校准数据是否具有代表性，或调整编译参数。
