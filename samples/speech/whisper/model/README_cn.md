# Whisper Tiny 模型文件

[English](./README.md) | 简体中文

按[转换步骤](../conversion/README_cn.md)导出 Tiny 权重并编译 X5 编码器，然后将生成的文件放在本目录。

| 文件 | 用途 |
| --- | --- |
| `whisper_encoder_tiny_80x3000_x5.bin` | X5 混合精度编码器，输入为 float32 log-Mel |
| `whisper_decoder_tiny.onnx` | ONNX Runtime CPU 解码器，支持变长 token 序列 |
| `multilingual.tiktoken` | 同一检查点的多语言词表 |

运行时还会读取自带的 Mel 滤波器文件。[Mel 滤波器](./mel_80_filters.txt)

## 下载归档预编译模型

在本目录执行以下命令，可获取归档的编码器 `whisper_encoder_tiny_80x3000_nv12.bin`、解码器 `whisper_decoder_tiny_80x3000_nv12.bin` 和分语言词表。可通过运行参数选择配套的解码器和词表。[Python 推理说明](../runtime/python/README_cn.md)

```bash
bash download.sh
```
