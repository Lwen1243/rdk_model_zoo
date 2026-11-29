# Wav2Vec2 Base 960h model files

English | [简体中文](./README_cn.md)

## Model used in the RDK X5 benchmark

Compile `facebook/wav2vec2-base-960h` and copy `wav2vec2_base_960h_1x65535_x5.bin` into this directory beside the included English CTC vocabulary. Its input is 65,535 mono samples at 16 kHz. [Conversion instructions](../conversion/README.md) · [Vocabulary](./vocab.json)

To identify the exact binary used for the reported WER and latency, run this command in the model directory on the board. The recorded SHA-256 is `a7f81ce77a3c94488b17ab074df6cd09e3d2ae5b23dc1de25e28cff9db51afbf`. [Benchmark record](../evaluator/results/librispeech-test-clean-x5/summary.json)

```bash
sha256sum wav2vec2_base_960h_1x65535_x5.bin
```

## Prebuilt archive model

To fetch `wav2vec2_base_1x246000_nv12.bin` from the Model Zoo archive, run the following command in this directory.

```bash
bash download.sh
```

The Python runner searches this directory and `/opt/hobot/model/x5/basic` for the benchmark filename first, then for the archive filename. Use `--model-path` to select a binary explicitly and `--vocab-path` when using a different checkpoint's vocabulary. [Python inference guide](../runtime/python/README.md)
