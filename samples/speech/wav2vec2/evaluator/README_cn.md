# Wav2Vec2 板端评测

[English](./README.md) | 简体中文

## RDK X5 实测结果

在 RDK X5 上用 Wav2Vec2 Base 960h 逐条识别 LibriSpeech `test-clean` 中能完整放进一次模型输入的全部录音。共测 **802 / 2,620 条**，覆盖全部 **40 位说话人**，语音总长 **40.25 分钟**。每位说话人有 1 至 63 条录音入选。其余 1,818 条超过 16 kHz 下的 65,535 个采样点（4.09594 秒），在推理前排除。下表统计范围为这个单窗口子集。[数据集与下载方法](../../../../datasets/librispeech/README_cn.md)

| 语料级词错误率 WER | 整句完全正确 | 模型前向 P50 | 端到端 P50 | 端到端 P95 | 实时因子 RTF |
| ---: | ---: | ---: | ---: | ---: | ---: |
| **5.49%**（355 次词编辑 / 6,464 个参考词） | 558 / 802 | 7.78 秒 | 8.09 秒 | 8.12 秒 | 2.69 |

汇总文件包含模型哈希、语音总时长和处理总耗时。逐条记录包含录音 ID、采样点数、参考词数、错词数、耗时、参考文本和板端转录。参考文本来自 LibriSpeech，使用 CC BY 4.0 许可。[汇总 JSON](./results/librispeech-test-clean-x5/summary.json) · [逐条结果 TSV](./results/librispeech-test-clean-x5/utterances.tsv) · [语料来源及署名](../../../../datasets/librispeech/README_cn.md)

## 测试条件与指标口径

- **板卡与软件** — 实测日期为 2026-11-29。RDK X5 V1.0，RDK OS 3.5.0，Linux 6.1.83 aarch64，Python 3.10.12，NumPy 1.26.4，FFmpeg 4.4.2。`hbm_runtime` 报告的 DNN 版本为 1.24.5，HBRT 版本为 3.15.55.0。
- **调度** — 单进程、批大小 1、优先级 0、BPU 核 0。CPU 使用 `schedutil` 策略，配置上限为 1.5 GHz。BPU 使用 `performance` 策略，配置上限为 1 GHz。
- **模型与解码** — `wav2vec2_base_960h_1x65535_x5.bin` 接收 float32 波形，短录音按示例预处理补零，使用配套词表做 CTC 贪心解码。评测按录音 ID 排序，每条符合条件的录音计一次。
- **词错误率** — 全部替换、插入、删除的词数之和除以参考总词数。使用 LibriSpeech 原始大写参考文本，按空白字符分词。
- **耗时** — 加载模型后预热一次。前向耗时统计运行时调用，端到端耗时从 FFmpeg 开始读取 FLAC 到 CTC 解码完成。RTF 为端到端耗时总和除以入选录音的原始总时长。模型加载、预热、读取超长录音、计算评分和写报告均在计时范围外。

## 在板端复现

准备好模型和测试集，板上需有 FFmpeg。在本评测目录执行以下命令，每次运行使用新的结果目录。[模型准备](../model/README_cn.md) · [数据集下载与校验](../../../../datasets/librispeech/README_cn.md)

```bash
python3 eval_librispeech.py \
  --split-dir "$HOME/datasets/openslr-12/LibriSpeech/test-clean" \
  --output-dir "$HOME/wav2vec2-test-clean-results"
```

评测过程中逐条写入 `utterances.tsv`，全部完成后生成 `summary.json`。遇到标注缺失、音频读取或推理错误时，程序会报错退出。

## 用自带 WAV 快速检查

```bash
python3 eval.py
```

此命令对照 `../test_data/reference.json` 检查 `../test_data/test_audio.wav`。评测自行整理的短录音目录可传入 `--audio-dir`、`--ground-truth` 和可选的 `--json-save-path`，此入口保留原有的逐句 WER 平均值口径。
