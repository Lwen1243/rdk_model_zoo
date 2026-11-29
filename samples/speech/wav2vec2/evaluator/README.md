# Wav2Vec2 board evaluation

English | [简体中文](./README_cn.md)

## RDK X5 results

The X5 ran Wav2Vec2 Base 960h on every LibriSpeech `test-clean` utterance that fits one model input. This covers **802 of 2,620 utterances**, all **40 speakers**, and **40.25 minutes of speech**. Each speaker contributes between 1 and 63 recordings. The other 1,818 utterances exceed 65,535 samples at 16 kHz (4.09594 s) and were excluded before inference. These figures describe the single-window subset. [Dataset and download](../../../../datasets/librispeech/README.md)

| Corpus WER | Exact transcripts | Model forward P50 | End-to-end P50 | End-to-end P95 | RTF |
| ---: | ---: | ---: | ---: | ---: | ---: |
| **5.49%** (355 / 6,464 words) | 558 / 802 | 7.78 s | 8.09 s | 8.12 s | 2.69 |

The report includes the model digest, total audio and processing times. Each TSV row records the utterance ID, sample and word counts, word edits, timings, reference, and board transcript. The reference text is from LibriSpeech (CC BY 4.0). [Summary JSON](./results/librispeech-test-clean-x5/summary.json) · [Per-utterance TSV](./results/librispeech-test-clean-x5/utterances.tsv) · [Corpus attribution](../../../../datasets/librispeech/README.md)

## Test conditions

- **Board and software** — Measured on 2026-11-29 with an RDK X5 V1.0, RDK OS 3.5.0, Linux 6.1.83 aarch64, Python 3.10.12, NumPy 1.26.4 and FFmpeg 4.4.2. `hbm_runtime` reported DNN 1.24.5 and HBRT 3.15.55.0.
- **Scheduling** — One process, batch size one, priority 0, BPU core 0. The CPU used `schedutil` with a 1.5 GHz configured maximum. The BPU used `performance` with a 1 GHz configured maximum.
- **Model and decoding** — `wav2vec2_base_960h_1x65535_x5.bin`, float32 waveform input, greedy CTC with the supplied vocabulary. Short recordings were zero-padded by the sample preprocessor. The evaluator scores every eligible recording once in utterance-ID order.
- **WER** — Sum of word substitutions, insertions and deletions divided by the total number of reference words. Scoring uses the original uppercase LibriSpeech references and whitespace-separated words.
- **Timing** — One untimed warm-up after model loading. Forward timing covers the runtime call. End-to-end timing starts before FFmpeg reads the FLAC and ends after CTC decoding. RTF divides the sum of these end-to-end times by the original duration of the scored audio. Model loading, warm-up, decoding excluded recordings, scoring and report writing are outside these timings.

## Reproduce on the board

Prepare the deployment artifact, install FFmpeg if necessary and download the test split. Run the following command from this evaluator directory. Use a fresh results directory for each run. [Model preparation](../model/README.md) · [Dataset download and checksum](../../../../datasets/librispeech/README.md)

```bash
python3 eval_librispeech.py \
  --split-dir "$HOME/datasets/openslr-12/LibriSpeech/test-clean" \
  --output-dir "$HOME/wav2vec2-test-clean-results"
```

The evaluator writes `utterances.tsv` as it runs and `summary.json` once scoring finishes. It stops on a missing reference, unreadable recording or inference error.

## Quick check with the included WAV

```bash
python3 eval.py
```

This checks `../test_data/test_audio.wav` against `../test_data/reference.json`. For a flat directory of short clips, supply `--audio-dir`, `--ground-truth` and optionally `--json-save-path`. This entry point reports mean utterance WER.
