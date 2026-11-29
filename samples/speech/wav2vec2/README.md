# Wav2Vec2 Model Description

English | [简体中文](./README_cn.md)

This Python sample transcribes English speech on RDK X5 with Wav2Vec2 Base 960h. It reads a WAV file, runs the compiled model, and writes the text produced by greedy CTC decoding.

## Algorithm Introduction

Wav2Vec2 is a self-supervised speech representation learning model developed by Meta AI. It learns contextualized speech representations from raw audio via a convolutional feature encoder and a Transformer-based context network, fine-tuned on labeled data with CTC for automatic speech recognition (ASR).

- **Paper**: [wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations](https://arxiv.org/abs/2006.11477)
- **Official Implementation**: [facebookresearch/fairseq](https://github.com/facebookresearch/fairseq)

### Algorithm Features

- **Self-supervised Pre-training**: Learns speech representations from unlabeled audio data via contrastive learning.
- **Convolutional Encoder**: Maps raw audio waveforms to latent feature sequences using temporal convolutions.
- **Transformer Context Network**: Builds contextualized representations over the latent features.
- **CTC Decoding**: Fine-tuned with Connectionist Temporal Classification (CTC) loss for sequence-to-sequence ASR.

## Directory Structure

```text
.
|-- conversion/       # ONNX export, calibration and X5 compilation
|-- evaluator/        # Board benchmark, scoring scripts and per-utterance results
|-- model/            # Deployment artifacts, vocabulary and provisioning guide
|-- runtime/python/   # Python inference entry point and run script
`-- test_data/        # Example waveform and reference transcript
```

## Quick Start

### Python

Prepare the model files, then run these commands from this sample directory on RDK X5. The script selects a local or board-installed model and transcribes the included WAV. [Model preparation](./model/README.md)

```bash
cd runtime/python
bash run.sh
```

## Model Conversion

If you already have the compiled model and its vocabulary, go directly to inference. To build the 65,535-sample model used in the board benchmark, follow the [conversion guide](./conversion/README.md).

## Model Inference

The Python runner processes one input window per file. The runtime guide explains how to select the model, pass your own audio and set the output path. [Python inference guide](./runtime/python/README.md)

## Model Evaluation

Of the 2,620 LibriSpeech `test-clean` recordings, 802 fit the compiled model's single input window of 65,535 samples at 16 kHz. The RDK X5 evaluated all 802 recordings from 40 speakers. The transcripts matched the reference exactly for 558 recordings.

| Corpus word error rate (WER) | Model forward P50 | End-to-end P50 | End-to-end P95 | Real-time factor (RTF) |
| ---: | ---: | ---: | ---: | ---: |
| **5.49%** (355 word edits / 6,464 reference words) | 7.78 s | 8.09 s | 8.12 s | 2.69 |

The evaluation guide records the board configuration, timing boundaries and commands for reproducing the run. [Evaluation guide and per-utterance results](./evaluator/README.md)

## Example output

For `test_data/test_audio.wav`, the RDK X5 wrote **THE TRAIN IS COMING** to `test_data/result.txt`. The transcript matches the supplied reference and the X5 toolchain simulation. [Reference transcript](./test_data/reference.json)

## License

The sample follows the [Model Zoo license](../../../LICENSE).
