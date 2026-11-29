# Whisper ASR Python Example

English | [简体中文](./README_cn.md)

This example transcribes one WAV file in English or Chinese and saves the text to a UTF-8 file. It processes one 30-second window, padding shorter recordings and using the first window of longer ones.

## Environment

Use the RDK X5 Python environment that provides the board's `hbm_runtime` for the encoder. The default ONNX decoder requires ONNX Runtime's CPU provider. For PCM WAV input and resampling, the sample can use NumPy and SciPy. Install any missing dependencies in that environment.

```bash
sudo apt install python3-numpy python3-scipy python3-pip
python3 -m pip install onnxruntime
```

## Directory Structure

```text
.
|-- main.py                # Transcribe a WAV and write the result
|-- whisper.py             # Load the encoder and decoder and generate tokens
|-- whisper_preprocess.py  # Prepare audio and log-Mel features
|-- README.md              # English usage guide
|-- README_cn.md           # Chinese usage guide
`-- run.sh                 # Select deployment files and launch main.py
```

## Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `--encoder-model-path` | Path to the BPU encoder `.bin` model. | `../../model/whisper_encoder_tiny_80x3000_x5.bin` |
| `--decoder-model-path` | CPU ONNX decoder or compiled decoder. | `../../model/whisper_decoder_tiny.onnx`, then the available archive decoder |
| `--vocab-path` | Checkpoint vocabulary. | `../../model/multilingual.tiktoken`, then `../../model/vocab_<language>.txt` |
| `--mel-filters-path` | Path to the Mel filterbank data file. | `../../model/mel_80_filters.txt` |
| `--priority` | Model priority, range `0~255`. | `0` |
| `--bpu-cores` | BPU core index used for inference. | `0` |
| `--test-audio` | Path to the test input audio file (WAV). | `../../test_data/test_audio.wav` |
| `--text-save-path` | Path to save the transcribed text. | `../../test_data/result.txt` |
| `--language` | Language to transcribe, `en` or `zh`. | `en` |

## Quick Start

Prepare the deployment files, then run the example from this directory on the board. [Model preparation](../../model/README.md)

```bash
bash run.sh
```

To choose the encoder, decoder and input explicitly, run the following command.

```bash
python3 main.py \
    --encoder-model-path ../../model/whisper_encoder_tiny_80x3000_x5.bin \
    --decoder-model-path ../../model/whisper_decoder_tiny.onnx \
    --test-audio ../../test_data/test_audio.wav \
    --language en
```

The default output is `../../test_data/result.txt`. The reference text for the included WAV is `Please open the window.` [Reference transcript](../../test_data/reference.json)

## Source reference

`WhisperConfig` holds the model paths, vocabulary and Mel filterbank settings. `Whisper.predict()` accepts a mono waveform and returns the decoded text. [Source reference guide](../../../../../docs/source_reference/README.md)
