# ScandiOCR evaluation results

Full prediction reports for the [ScandiOCR benchmark](https://v4ldesalnikov.github.io/OCR-eval/). Evaluation code and website source: [OCR-eval](https://github.com/V4ldeSalnikov/OCR-eval).

**53 model configurations · 10 datasets · 12 tasks · 590 reports · 336,701 predictions.**

The [Danish Fraktur task](https://v4ldesalnikov.github.io/OCR-eval/?benchmark=danish&sample=page-transcription%2Fdanish-fraktur&metric=cer)
covers 20 pages. The initial five models were selected by saved Swedish
Fraktur CER. The remaining 12 configurations with scores on the original 11 tasks have now also completed Danish Fraktur. See the
[dataset card](https://github.com/V4ldeSalnikov/OCR-eval/tree/main/ocr_datasets/data/danish_fraktur)
for selection, reference review and attribution.

## Files

- [`index.json`](index.json): report paths, SHA256 checksums, counts and scores.
- [`leaderboard.json`](leaderboard.json): the matching website snapshot, including model and dataset metadata.
- `reports/<model>/<task>/<dataset>.json`: complete references and saved predictions, per-example and corpus CER/WER, image hashes, failure labels and recorded inference settings.

| Model configuration | Task reports | Predictions |
|---|---:|---:|
| [anthropic/claude-opus-5.5](reports/anthropic--claude-opus-5.5/) | 12 | 6,497 |
| [anthropic/claude-sonnet-5.5](reports/anthropic--claude-sonnet-5.5/) | 12 | 6,497 |
| [datalab-to/chandra-ocr-2](reports/datalab-to--chandra-ocr-2/) | 12 | 6,497 |
| [datalab-to/indra-ocr](reports/datalab-to--indra-ocr/) | 12 | 6,497 |
| [deepseek/deepseek-v4.1-flash-1214](reports/deepseek--deepseek-v4.1-flash-1214/) | 12 | 6,497 |
| [EasyOCR/Scandinavian](reports/EasyOCR--Scandinavian/) | 6 | 5,977 |
| [google/gemini-4-neon](reports/google--gemini-4-neon/) | 12 | 6,497 |
| [google/gemma-3-4b-it](reports/google--gemma-3-4b-it/) | 12 | 6,497 |
| [google/gemma-4-26b-a4b-it](reports/google--gemma-4-26b-a4b-it/) | 12 | 6,497 |
| [google/gemma-4-31b-it](reports/google--gemma-4-31b-it/) | 12 | 6,497 |
| [google/gemma-4-E2B-it](reports/google--gemma-4-E2B-it/) | 12 | 6,497 |
| [google/gemma-4-E4B-it](reports/google--gemma-4-E4B-it/) | 12 | 6,497 |
| [HuggingFaceTB/SmolVLM2-2.2B-Instruct](reports/HuggingFaceTB--SmolVLM2-2.2B-Instruct/) | 12 | 6,497 |
| [ibm-granite/granite-docling-v2-500m](reports/ibm-granite--granite-docling-v2-500m/) | 12 | 6,497 |
| [lightonai/LightOnOCR-2-1B](reports/lightonai--LightOnOCR-2-1B/) | 12 | 6,497 |
| [lightonai/LightOnOCR-3-0.8B](reports/lightonai--LightOnOCR-3-0.8B/) | 12 | 6,497 |
| [lightonai/LightOnOCR-3-1B](reports/lightonai--LightOnOCR-3-1B/) | 12 | 6,497 |
| [lightonai/LightOnOCR-3-4B](reports/lightonai--LightOnOCR-3-4B/) | 12 | 6,497 |
| [llamaindex/OCRia-nano-1.0](reports/llamaindex--OCRia-nano-1.0/) | 12 | 6,497 |
| [llamaindex/OCRia-nano-1.5](reports/llamaindex--OCRia-nano-1.5/) | 12 | 6,497 |
| [meta/muse-wonder](reports/meta--muse-wonder/) | 12 | 6,497 |
| [Mistral/mistral-ocr-4-1](reports/Mistral--mistral-ocr-4-1/) | 12 | 6,497 |
| [nvidia/nemotron-ocr-v2](reports/nvidia--nemotron-ocr-v2/) | 12 | 6,497 |
| [OpenAI/gpt-6.1-sol](reports/OpenAI--gpt-6.1-sol/) | 12 | 6,497 |
| [PaddlePaddle/PaddleOCR-VL-1.6](reports/PaddlePaddle--PaddleOCR-VL-1.6/) | 6 | 5,977 |
| [PaddlePaddle/PaddleOCR-VL-1.8](reports/PaddlePaddle--PaddleOCR-VL-1.8/) | 12 | 6,497 |
| [PleIAs/Pleias-OCR](reports/PleIAs--Pleias-OCR/) | 12 | 6,497 |
| [PleIAs/Pleias-OCR-Extended](reports/PleIAs--Pleias-OCR-Extended/) | 12 | 6,497 |
| [PleIAs/Pleias-OCR-Handwriting](reports/PleIAs--Pleias-OCR-Handwriting/) | 4 | 3,977 |
| [PleIAs/Pleias-OCR-Handwriting-LM](reports/PleIAs--Pleias-OCR-Handwriting-LM/) | 4 | 3,977 |
| [Qwen/Qwen2-VL-2B-Instruct](reports/Qwen--Qwen2-VL-2B-Instruct/) | 12 | 6,497 |
| [Qwen/Qwen2-VL-7B-Instruct](reports/Qwen--Qwen2-VL-7B-Instruct/) | 12 | 6,497 |
| [Qwen/Qwen3-VL-2B-Instruct](reports/Qwen--Qwen3-VL-2B-Instruct/) | 12 | 6,497 |
| [Qwen/Qwen3-VL-4B-Instruct](reports/Qwen--Qwen3-VL-4B-Instruct/) | 12 | 6,497 |
| [Qwen/Qwen3.5-2B](reports/Qwen--Qwen3.5-2B/) | 12 | 6,497 |
| [qwen/qwen3.5-397b-a17b](reports/qwen--qwen3.5-397b-a17b/) | 12 | 6,497 |
| [Qwen/Qwen3.5-4B](reports/Qwen--Qwen3.5-4B/) | 12 | 6,497 |
| [qwen/qwen3.8-27b](reports/qwen--qwen3.8-27b/) | 12 | 6,497 |
| [qwen/qwen3.8-flash](reports/qwen--qwen3.8-flash/) | 12 | 6,497 |
| [qwen/qwen4-35b-a3b](reports/qwen--qwen4-35b-a3b/) | 12 | 6,497 |
| [qwen/qwen4-max](reports/qwen--qwen4-max/) | 12 | 6,497 |
| [Riksarkivet/swedish-lion-trocr-large-handwritten-char](reports/Riksarkivet--swedish-lion-trocr-large-handwritten-char/) | 6 | 5,977 |
| [Riksarkivet/trocr-base-handwritten-hist-swe-2](reports/Riksarkivet--trocr-base-handwritten-hist-swe-2/) | 6 | 5,977 |
| [Sprakbanken/TrOCR-norhand-v3](reports/Sprakbanken--TrOCR-norhand-v3/) | 6 | 5,977 |
| [stepfun-ai/GOT-OCR-2.0-hf](reports/stepfun-ai--GOT-OCR-2.0-hf/) | 12 | 6,497 |
| [Tesseract/tessdata_best-dan](reports/Tesseract--tessdata_best-dan/) | 12 | 6,497 |
| [Tesseract/tessdata_best-nor](reports/Tesseract--tessdata_best-nor/) | 12 | 6,497 |
| [Tesseract/tessdata_best-swe](reports/Tesseract--tessdata_best-swe/) | 12 | 6,497 |
| [thinkingmachines/inkling-2-mini](reports/thinkingmachines--inkling-2-mini/) | 12 | 6,497 |
| [thinkingmachines/inkling-2-small](reports/thinkingmachines--inkling-2-small/) | 12 | 6,497 |
| [Yesianrohn/OpenOCRv2-AR](reports/Yesianrohn--OpenOCRv2-AR/) | 12 | 6,497 |
| [Yesianrohn/OpenOCRv2-CTC](reports/Yesianrohn--OpenOCRv2-CTC/) | 12 | 6,497 |
| [zai-org/GLM-OCR](reports/zai-org--GLM-OCR/) | 12 | 6,497 |

## Reading the reports

CER and WER are fractions: `0.1` means 10%. Lower is better, and insertion errors can make scores exceed 100%. Scoring normalizes Unicode to NFC and collapses whitespace, preserving case and punctuation.

Danish Fraktur pages and Swedish Fraktur lines treat long s (`ſ`) as `s` in both the prediction and reference when calculating CER and WER. All reports preserve the original text.

Every selected image has an attempt record. The 2,670 failed attempts remain in these reports as empty predictions and contribute errors against their reference text. A completed report means every selected sample was attempted. Model/task combinations that were not evaluated have no report.

LightOnOCR reports combine 13,214 local attempts and 12,774 on Hugging Face. They include 497 failures, including 40 EU pages affected by local resource limits on the 4B model. All LightOnOCR-3-1B reports use the corrected checkpoint mapping.

Pleias-OCR and Extended use automatic routing. The two Handwriting configurations use the same Latin handwriting reader directly on four handwritten line tasks. Handwriting uses greedy decoding and Handwriting-LM uses Engram. Both automatic pipelines returned blank text on the same 130 Swedish archival lines. The standalone reader returned text on all 1,000 lines. [Compare one example](https://v4ldesalnikov.github.io/OCR-eval/compare/?model=PleIAs%2FPleias-OCR-Extended&model=PleIAs%2FPleias-OCR-Handwriting-LM&view=examples&task=line-recognition&dataset=riksarkivet-ood&example=75f9254f6bf7c85e8f0e).

OpenOCRv2 CTC and AR read cropped lines directly. For pages, both used the same detector and layout reading order. Each example records the active parameter count, and each page includes the number of detected regions.

GPT-6.1 Sol combines 6,477 predictions from the direct OpenAI API with 20 Danish Fraktur pages via OpenRouter. Both runs requested low reasoning and original image detail. Other OpenRouter evaluations retain the model ID, token limits, routing settings and provider counts in each task report.

Reports contain the original saved text. An inference setting recorded as `null` was not retained by that run; it has not been guessed from the current implementation. Input images and private runtime logs are not included. See [dataset sources and attribution](DATASETS.md) to obtain the original material.

All 584 reports were checked against the frozen sample manifests and website scores. Per-example and corpus CER/WER were recomputed from the saved texts before publication. Report hashes in the index allow downloads to be checked.

This repository contains the canonical completed evaluations used by the leaderboard. Abandoned attempts, smoke tests and API caches are not additional benchmark results.

## Reproducing the export

From the evaluator checkout, with the original frozen runs available locally:

```sh
python scripts/publish_danish_fraktur.py --output ../resultsScandiOCReval
python scripts/publish_lighton_pleias.py --output ../resultsScandiOCReval
python scripts/publish_openrouter.py --output ../resultsScandiOCReval
python scripts/publish_small_ocr.py --output ../resultsScandiOCReval
python scripts/publish_small_ocr.py --run openocrv2_20261215 --output ../resultsScandiOCReval
python scripts/publish_danish_fraktur.py --complete --output ../resultsScandiOCReval
```

Source texts remain subject to their original dataset terms. See [DATASETS.md](DATASETS.md); this repository does not grant new rights to the underlying material.
