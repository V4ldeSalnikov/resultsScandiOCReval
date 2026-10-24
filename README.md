# ScandiOCR evaluation results

Full prediction reports for the [ScandiOCR benchmark](https://v4ldesalnikov.github.io/OCR-eval/). Evaluation code and website source: [OCR-eval](https://github.com/V4ldeSalnikov/OCR-eval).

**22 model configurations · 9 datasets · 11 tasks · 222 reports · 140,494 predictions.**

## Files

- [`index.json`](index.json): report paths, SHA256 checksums, counts and scores.
- [`leaderboard.json`](leaderboard.json): the matching website snapshot, including model and dataset metadata.
- `reports/<model>/<task>/<dataset>.json`: complete references and saved predictions, per-example and corpus CER/WER, image hashes, failure labels and recorded inference settings.

| Model configuration | Task reports | Predictions |
|---|---:|---:|
| [datalab-to/chandra-ocr-2](reports/datalab-to--chandra-ocr-2/) | 11 | 6,477 |
| [EasyOCR/Scandinavian](reports/EasyOCR--Scandinavian/) | 6 | 5,977 |
| [google/gemma-3-4b-it](reports/google--gemma-3-4b-it/) | 11 | 6,477 |
| [google/gemma-4-E2B-it](reports/google--gemma-4-E2B-it/) | 11 | 6,477 |
| [google/gemma-4-E4B-it](reports/google--gemma-4-E4B-it/) | 11 | 6,477 |
| [HuggingFaceTB/SmolVLM2-2.2B-Instruct](reports/HuggingFaceTB--SmolVLM2-2.2B-Instruct/) | 11 | 6,477 |
| [Mistral/mistral-ocr-4-1](reports/Mistral--mistral-ocr-4-1/) | 11 | 6,477 |
| [OpenAI/gpt-6.1-sol](reports/OpenAI--gpt-6.1-sol/) | 11 | 6,477 |
| [PaddlePaddle/PaddleOCR-VL-1.6](reports/PaddlePaddle--PaddleOCR-VL-1.6/) | 6 | 5,977 |
| [Qwen/Qwen2-VL-2B-Instruct](reports/Qwen--Qwen2-VL-2B-Instruct/) | 11 | 6,477 |
| [Qwen/Qwen2-VL-7B-Instruct](reports/Qwen--Qwen2-VL-7B-Instruct/) | 11 | 6,477 |
| [Qwen/Qwen3-VL-2B-Instruct](reports/Qwen--Qwen3-VL-2B-Instruct/) | 11 | 6,477 |
| [Qwen/Qwen3-VL-4B-Instruct](reports/Qwen--Qwen3-VL-4B-Instruct/) | 11 | 6,477 |
| [Qwen/Qwen3.5-2B](reports/Qwen--Qwen3.5-2B/) | 11 | 6,477 |
| [Qwen/Qwen3.5-4B](reports/Qwen--Qwen3.5-4B/) | 11 | 6,477 |
| [Riksarkivet/trocr-base-handwritten-hist-swe-2](reports/Riksarkivet--trocr-base-handwritten-hist-swe-2/) | 6 | 5,977 |
| [Sprakbanken/TrOCR-norhand-v3](reports/Sprakbanken--TrOCR-norhand-v3/) | 6 | 5,977 |
| [stepfun-ai/GOT-OCR-2.0-hf](reports/stepfun-ai--GOT-OCR-2.0-hf/) | 11 | 6,477 |
| [Tesseract/tessdata_best-dan](reports/Tesseract--tessdata_best-dan/) | 11 | 6,477 |
| [Tesseract/tessdata_best-nor](reports/Tesseract--tessdata_best-nor/) | 11 | 6,477 |
| [Tesseract/tessdata_best-swe](reports/Tesseract--tessdata_best-swe/) | 11 | 6,477 |
| [zai-org/GLM-OCR](reports/zai-org--GLM-OCR/) | 11 | 6,477 |

## Reading the reports

CER and WER are fractions: `0.1` means 10%. Lower is better, and insertion errors can make scores exceed 100%. Scoring normalizes Unicode to NFC and collapses whitespace, preserving case and punctuation.

Every selected image has an attempt record. The 1,515 failed attempts remain in these reports as empty predictions and contribute errors against their reference text. A completed report means every selected sample was attempted. Model/task combinations that were not evaluated have no report.

Reports contain the original saved text. An inference setting recorded as `null` was not retained by that run; it has not been guessed from the current implementation. Input images and private runtime logs are not included. See [dataset sources and attribution](DATASETS.md) to obtain the original material.

All 222 reports were checked against the frozen sample manifests and website scores. Per-example and corpus CER/WER were recomputed from the saved texts before publication. Report hashes in the index allow downloads to be checked.

This repository contains the canonical completed evaluations used by the leaderboard. Abandoned attempts, smoke tests and API caches are not additional benchmark results.

## Reproducing the export

From the evaluator checkout, with the original frozen runs available locally:

```sh
python scripts/export_all_results.py --output ../resultsScandiOCReval
```

Source texts remain subject to their original dataset terms. See [DATASETS.md](DATASETS.md); this repository does not grant new rights to the underlying material.
