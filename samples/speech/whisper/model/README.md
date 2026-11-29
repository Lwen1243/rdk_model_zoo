# Whisper Tiny model files

English | [简体中文](./README_cn.md)

Follow the [conversion guide](../conversion/README.md) to export Tiny and compile the X5 encoder. Place the resulting files in this directory.

| File | Purpose |
| --- | --- |
| `whisper_encoder_tiny_80x3000_x5.bin` | Mixed-precision X5 encoder with float32 log-Mel input |
| `whisper_decoder_tiny.onnx` | ONNX Runtime CPU decoder with a variable-length token sequence |
| `multilingual.tiktoken` | Multilingual vocabulary for the same checkpoint |

The runtime also reads the supplied Mel filterbank. [Mel filters](./mel_80_filters.txt)

## Prebuilt archive models

From this directory, run the following command to fetch the archive encoder and decoder (`whisper_encoder_tiny_80x3000_nv12.bin` and `whisper_decoder_tiny_80x3000_nv12.bin`) and their language-specific vocabularies. Select the matching decoder and vocabulary with the runtime options. [Python inference guide](../runtime/python/README.md)

```bash
bash download.sh
```
