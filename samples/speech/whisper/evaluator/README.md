# Model Evaluation

[简体中文](./README_cn.md) | English

## Whisper Tiny toolchain validation

The conversion host ran the quantized encoder ONNX with `HB_ONNXRuntime` and used the floating-point encoder as the reference. Calibration used 45 speech feature examples. [Toolchain validation report](https://github.com/Lwen1243/RDK_x5_asr_docker/blob/649dcca75e9fbeb33b32709d3d0a1635d2c219f9/README.md#本机验证)

| Check | Evaluation inputs | Result |
| --- | --- | --- |
| Encoder hidden-state cosine similarity | 5 held-out examples | Mean **0.9960**, range 0.9946–0.9972 |
| Transcript agreement with the floating-point encoder | 3 separate synthetic English clips, with the same CPU decoder for both encoders | **3/3** transcripts matched |

Dataset word error rate (WER), end-to-end latency and real-time factor (RTF) for Whisper Tiny on physical RDK X5 hardware have yet to be measured.

## Run the evaluation

Prepare the Whisper Tiny encoder `.bin` for `hbm_runtime`, the decoder `.onnx` for ONNX Runtime CPU, and the matching vocabulary and Mel filters. Then run the evaluator from this directory on RDK X5. [Model files](../model/README.md)

```bash
python3 eval.py
```

By default it compares `../test_data/test_audio.wav` against its reference text and writes the transcripts and mean utterance WER to `whisper_asr_results.json`. For a flat directory of recordings, pass `--audio-dir` and a `--ground-truth` JSON mapping filenames to reference text. Use `--json-save-path` to choose the output file. [Example reference JSON](../test_data/reference.json)
