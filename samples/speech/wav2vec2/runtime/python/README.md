# Wav2Vec2 ASR Python Example

English | [简体中文](./README_cn.md)

This example transcribes one WAV file to English text on RDK X5 and saves it to a UTF-8 file. It uses the compiled Wav2Vec2 Base 960h model and greedy CTC decoding.

## Environment

The board evaluation used RDK OS 3.5.0 and Python 3.10.12 with the X5 `hbm_runtime` package. Use the board's system Python. For WAV input and resampling, install NumPy and SciPy if they are missing.

```bash
sudo apt install python3-numpy python3-scipy
```

## Directory Structure

```text
.
|-- main.py              # Transcribe a file and save the text
|-- compare_accuracy.py  # Compare floating-point and quantized CTC outputs
|-- wav2vec2.py          # Load the model, prepare the waveform and decode CTC
|-- README.md            # English usage guide
|-- README_cn.md         # Chinese usage guide
`-- run.sh               # Select the model and launch main.py
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `--model-path` | Path to the quantized `.bin` model file. | `../../model/wav2vec2_base_960h_1x65535_x5.bin` |
| `--priority` | Model priority, range `0~255`. | `0` |
| `--bpu-cores` | BPU core index used for inference. | `0` |
| `--test-audio` | Path to the test input audio file (WAV). | `../../test_data/test_audio.wav` |
| `--text-save-path` | Path to save the transcribed text. | `../../test_data/result.txt` |
| `--language` | Checkpoint language label. Base 960h recognizes English. | `en` |
| `--blank-id` | CTC blank token ID. | `0` |
| `--vocab-path` | CTC vocabulary JSON. | The model directory or the bundled Base 960h vocabulary |

## Quick Start

Prepare the model files and run this command from the current directory on the board. [Model preparation](../../model/README.md)

```bash
bash run.sh
```

To specify the model, input and output explicitly, run the following command.

```bash
python3 main.py \
    --model-path ../../model/wav2vec2_base_960h_1x65535_x5.bin \
    --test-audio ../../test_data/test_audio.wav \
    --text-save-path ../../test_data/result.txt
```

For the included WAV, the board writes `THE TRAIN IS COMING` to `../../test_data/result.txt`. The runner mixes channels to mono, resamples to 16 kHz and processes one window. With the benchmark model, it zero-pads shorter recordings and uses the first 65,535 samples (4.096 s) of longer recordings. [Reference transcript](../../test_data/reference.json)

## Source reference

`Wav2Vec2Config` holds the checkpoint and decoding settings. `Wav2Vec2.predict()` accepts a mono waveform and returns the decoded text. [Source reference guide](../../../../../docs/source_reference/README.md)

## Quantization Accuracy Verification

`compare_accuracy.py` compares CTC logits from the floating-point ONNX model and the compiled X5 model. It reports the following metrics.

- **Cosine similarity**: the standard quantization-loss metric of the toolchain; a value `>= 0.95` is usually acceptable.
- **Per-frame argmax match rate**: directly predicts whether greedy CTC decoding changes; the non-blank match rate is the more informative number.
- **Token-level CER**: edit distance between the two decoded token sequences.
- Numerical error statistics (MAE / max absolute error).

### Step 1: Dump the float reference on the conversion PC

After the ONNX export, run once on the PC to dump the float logits to an `.npz` (no BPU needed):

```bash
python3 compare_accuracy.py \
    --float-onnx ../../model/wav2vec2_base.onnx \
    --test-audio ../../test_data/test_audio.wav \
    --save-float-logits ../../test_data/float_logits.npz
```

### Step 2: Compare on the board

Copy `float_logits.npz` together with the compiled `.bin` to the board, then run:

```bash
python3 compare_accuracy.py \
    --float-logits ../../test_data/float_logits.npz \
    --bin-model ../../model/wav2vec2_base_960h_1x65535_x5.bin \
    --test-audio ../../test_data/test_audio.wav
```

If the board CPU is fast enough, `--float-onnx` can also be used to compute the float reference online via onnxruntime.

| Parameter | Description | Default |
| --- | --- | --- |
| `--float-onnx` | Path to the float ONNX model (opset 11). | none |
| `--float-logits` | Path to a previously dumped float logits `.npz`. | none |
| `--bin-model` | Path to the BPU quantized `.bin`; omit to only dump float logits. | none |
| `--test-audio` / `--audio-dir` | Single test audio / directory of audios (averaged). | `../../test_data/test_audio.wav` |
| `--save-float-logits` | Where to save the float logits. | none |
| `--cos-threshold` | Cosine similarity threshold for the PASS verdict. | `0.95` |
| `--blank-id` | CTC blank token ID. | `0` |
| `--vocab-path` | CTC vocabulary JSON. | The model directory or the bundled Base 960h vocabulary |
| `--priority` | X5 scheduling priority. | `0` |
| `--bpu-cores` | BPU core indices. | `0` |
| `--report-path` | JSON report path. | `../../test_data/wav2vec2_accuracy_report.json` |

The run prints per-sample metrics, the average over all samples, and a `PASS/FAIL` verdict. If the cosine similarity is below the threshold, check whether the calibration data is representative or adjust the compile options.
