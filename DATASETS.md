# Dataset sources and attribution

The reports contain reference transcriptions from the sources below. The original source terms apply. Each report records the source revision, split and frozen-manifest hash; each prediction records the input image hash and available source identifiers. Images are not included.

| Dataset | Attribution | Reuse terms / source |
| --- | --- | --- |
| NorHand v2 | TEKLIA and the Hugin-Munin project; source contributors | [Dataset card (MIT)](https://huggingface.co/datasets/Teklia/NorHand-v2-line), [original release](https://zenodo.org/records/10555698), [MIT license text](licenses/MIT.txt) |
| Historical Danish handwriting | Aarhus City Archives and contributing archives | [Dataset](https://huggingface.co/datasets/aarhus-city-archives/historical-danish-handwriting), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Modern Danish handwriting | Danish National Archives | [Dataset](https://huggingface.co/datasets/RA-Data-Science/modern-danish-handwriting), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Danish diplomatic reports | EHRI dataset contributors; originals held by the Danish National Archives; line dataset by V4ldeLund | [Dataset and license](https://huggingface.co/datasets/V4ldeLund/ehri-danish-typewritten-lines/blob/main/LICENSE.md), [original EHRI dataset](https://github.com/FloChiff/ehri-dataset), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Swedish Fraktur | Språkbanken and the Swedish National Archives | [Dataset card (Apache 2.0 metadata)](https://huggingface.co/datasets/Riksarkivet/swedish_fraktur), [license text](licenses/Apache-2.0.txt) |
| Danish Fraktur pilot | Søren Kierkegaard and Hans Christian Andersen; scans by the Royal Danish Library, via Wikimedia Commons; transcriptions by Danish Wikisource contributors | [Dataset card and attribution](https://github.com/V4ldeSalnikov/OCR-eval/tree/main/ocr_datasets/data/danish_fraktur), public-domain scans, [CC BY-SA 4.0 transcriptions](https://creativecommons.org/licenses/by-sa/4.0/), [licence and adaptation notice](licenses/danish-fraktur.txt) |
| Riksarkivet out-of-domain handwriting | Swedish National Archives | [Source dataset](https://huggingface.co/datasets/Riksarkivet/eval_htr_out_of_domain_lines). The source release does not state a license. |
| OJ4OCRMT Danish and Swedish | Paul McNamee, Kevin Duh, Cameron Carpenter, Ron Colaianni, Nolan King and Kenton Murray; JHU HLTCOE; European Union source documents | [Dataset](https://huggingface.co/datasets/hltcoe/OJ4OCRMT), [publication](https://aclanthology.org/2025.mtsummit-1.9/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Nasjonalt vitenarkiv | Original publication authors; dataset by Danish Foundation Models | [Dataset](https://huggingface.co/datasets/danish-foundation-models/nasjonalt-vitenarkiv). Only documents recorded as [CC0](https://creativecommons.org/publicdomain/zero/1.0/) are included; individual publication links accompany each example. |

The linked source materials retain their own terms. No common license is imposed on all reference texts.

Danish Fraktur references remove wiki formatting and apply the corrections in the
dataset's `review.json`. Each prediction retains the exact Wikisource revision,
contributor-history URL and image source metadata. Its additional scan review was
performed by an AI assistant; the 20-page reference set remains a draft.
