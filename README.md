# Jet Search OCR packs

[![Jet Search](https://img.shields.io/github/v/release/eknowledger/jet-search?label=Jet%20Search&color=8b7cf8)](https://github.com/eknowledger/jet-search)
[![Obsidian plugin](https://img.shields.io/badge/Obsidian-community%20plugin-7c3aed)](https://community.obsidian.md/plugins/jet-search)
[![Packs](https://img.shields.io/badge/packs-v2-2ea44f)](https://github.com/eknowledger/jet-search-packs/tree/v2/packs)
[![Licenses](https://img.shields.io/badge/licenses-Apache--2.0%20%7C%20MIT%20%7C%20BSD--2--Clause-blue)](#sources-and-licenses)

Optical character recognition (OCR) engines, models and language data for [Jet Search](https://github.com/eknowledger/jet-search), a search plugin for [Obsidian](https://obsidian.md) ([community plugin page](https://community.obsidian.md/plugins/jet-search)).

Jet Search indexes the text of PDF, Office and other files in a vault. Its optional **Search text in scans and images** feature reads text that exists only as pixels: scanned PDF pages, photos, screenshots and slides. That feature runs entirely on the local machine, inside Obsidian, using the files in this repository. They are kept out of the plugin itself so that its download stays small, and each pack is fetched only when the feature is enabled and its language is selected.

This repository holds redistributed third-party files only. No model here was trained or fine-tuned for Jet Search; from `v2` on, the PP-OCR models have their inputs and outputs adapted (their weights are unchanged) and are also published in half precision (float16), as listed under [Modifications](#modifications).

## Contents

- [Packs](#packs)
- [Integrity and versioning](#integrity-and-versioning)
- [Pack format](#pack-format)
- [Sources and licenses](#sources-and-licenses)
- [Building the packs](#building-the-packs)
- [Issues](#issues)

## Packs

The `v2` tag holds 50 packs (download sizes; most files are stored gzipped): 40 packs, 133.4 MB in total, and a [half-precision copy](#half-precision-pp-ocr-packs) of each of the 10 PP-OCR packs, 50.0 MB in total. Jet Search uses two OCR engines: Tesseract for scanned document pages, and PaddleOCR (PP-OCR) models on ONNX Runtime for photos and images. A pack holds an engine and its base model, or one additional language or script.

### Engines and base models

| Pack | Contents | Used for | Size |
|---|---|---|---|
| [`scan`](packs/scan) | Tesseract 5.3.0 (tesseract-wasm 0.11.0, WebAssembly build), English `tessdata_fast` model, OpenJPEG decoder from pdf.js 5.6.205 | Scanned PDF pages, including JPEG 2000 page images | 2.8 MB |
| [`photo`](packs/photo) | ONNX Runtime Web 1.31.1 (WebAssembly and WebGPU), PP-OCRv6 small detector and recogniser | Images; Chinese and Japanese scans; Latin-script text | 33.2 MB |
| [`checker`](packs/checker) | PP-OCRv6 tiny detector; runs on the ONNX Runtime in `photo` | Deciding quickly whether an image contains any text before it is read | 1.7 MB |
| [`photo-det5`](packs/photo-det5) | PP-OCRv5 mobile detector; runs on the ONNX Runtime in `photo` | Text detection for the script packs below | 4.7 MB |

### Scripts for images (PP-OCRv5 mobile recognisers)

Each pack holds one recogniser (`rec.onnx`, its weights in `rec.data`) and its character list (`dict.txt`), and requires `photo` and `photo-det5`.

| Pack | Script | Upstream model | Size |
|---|---|---|---|
| [`photo-arabic`](packs/photo-arabic) | Arabic script (Arabic, Persian, Urdu and others) | [`arabic_PP-OCRv5_mobile_rec_onnx`](https://huggingface.co/PaddlePaddle/arabic_PP-OCRv5_mobile_rec_onnx) | 7.9 MB |
| [`photo-cyrillic`](packs/photo-cyrillic) | Cyrillic, East Slavic (Russian, Ukrainian, Belarusian) | [`eslav_PP-OCRv5_mobile_rec_onnx`](https://huggingface.co/PaddlePaddle/eslav_PP-OCRv5_mobile_rec_onnx) | 7.8 MB |
| [`photo-devanagari`](packs/photo-devanagari) | Devanagari (Hindi, Marathi, Nepali and others) | [`devanagari_PP-OCRv5_mobile_rec_onnx`](https://huggingface.co/PaddlePaddle/devanagari_PP-OCRv5_mobile_rec_onnx) | 7.8 MB |
| [`photo-greek`](packs/photo-greek) | Greek | [`el_PP-OCRv5_mobile_rec_onnx`](https://huggingface.co/PaddlePaddle/el_PP-OCRv5_mobile_rec_onnx) | 7.7 MB |
| [`photo-korean`](packs/photo-korean) | Korean | [`korean_PP-OCRv5_mobile_rec_onnx`](https://huggingface.co/PaddlePaddle/korean_PP-OCRv5_mobile_rec_onnx) | 8.3 MB |
| [`photo-tamil`](packs/photo-tamil) | Tamil | [`ta_PP-OCRv5_mobile_rec_onnx`](https://huggingface.co/PaddlePaddle/ta_PP-OCRv5_mobile_rec_onnx) | 7.8 MB |
| [`photo-thai`](packs/photo-thai) | Thai | [`th_PP-OCRv5_mobile_rec_onnx`](https://huggingface.co/PaddlePaddle/th_PP-OCRv5_mobile_rec_onnx) | 7.8 MB |

### Half-precision PP-OCR packs

Each PP-OCR pack is also published as `<id>-f16`: the same files and the same runtime, with every model in half precision (float16). Jet Search uses this set where WebGPU on the machine supports `shader-f16`, and the packs above everywhere else; a half-precision pack requires the half-precision copies of the packs its full-precision one requires (for example, `photo-arabic-f16` requires `photo-f16` and `photo-det5-f16`). The `scan` packs serve both. Measured in Obsidian on 280 photos, the half-precision models used 180 MB less GPU memory at the 90th percentile and were 17% faster, with the same text read or better on four test sets.

| Pack | Half precision of | Size |
|---|---|---|
| [`photo-f16`](packs/photo-f16) | `photo` | 19.9 MB |
| [`checker-f16`](packs/checker-f16) | `checker` | 0.9 MB |
| [`photo-det5-f16`](packs/photo-det5-f16) | `photo-det5` | 1.8 MB |
| [`photo-arabic-f16`](packs/photo-arabic-f16) | `photo-arabic` | 3.5 MB |
| [`photo-cyrillic-f16`](packs/photo-cyrillic-f16) | `photo-cyrillic` | 3.9 MB |
| [`photo-devanagari-f16`](packs/photo-devanagari-f16) | `photo-devanagari` | 3.9 MB |
| [`photo-greek-f16`](packs/photo-greek-f16) | `photo-greek` | 3.9 MB |
| [`photo-korean-f16`](packs/photo-korean-f16) | `photo-korean` | 4.3 MB |
| [`photo-tamil-f16`](packs/photo-tamil-f16) | `photo-tamil` | 3.9 MB |
| [`photo-thai-f16`](packs/photo-thai-f16) | `photo-thai` | 3.9 MB |

### Languages for scanned pages (Tesseract `tessdata_fast`)

Each pack holds one Tesseract language model and requires `scan`. English is included in `scan`.

| Pack | Language | Upstream file | Size |
|---|---|---|---|
| [`scan-ara`](packs/scan-ara) | Arabic | [`ara.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ara.traineddata) | 0.7 MB |
| [`scan-ben`](packs/scan-ben) | Bengali | [`ben.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ben.traineddata) | 0.5 MB |
| [`scan-cat`](packs/scan-cat) | Catalan | [`cat.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/cat.traineddata) | 0.6 MB |
| [`scan-ces`](packs/scan-ces) | Czech | [`ces.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ces.traineddata) | 1.7 MB |
| [`scan-dan`](packs/scan-dan) | Danish | [`dan.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/dan.traineddata) | 1.3 MB |
| [`scan-nld`](packs/scan-nld) | Dutch | [`nld.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/nld.traineddata) | 3.0 MB |
| [`scan-est`](packs/scan-est) | Estonian | [`est.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/est.traineddata) | 2.0 MB |
| [`scan-fra`](packs/scan-fra) | French | [`fra.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/fra.traineddata) | 0.6 MB |
| [`scan-deu`](packs/scan-deu) | German | [`deu.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/deu.traineddata) | 0.9 MB |
| [`scan-ell`](packs/scan-ell) | Greek | [`ell.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ell.traineddata) | 0.7 MB |
| [`scan-heb`](packs/scan-heb) | Hebrew | [`heb.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/heb.traineddata) | 0.5 MB |
| [`scan-hin`](packs/scan-hin) | Hindi | [`hin.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/hin.traineddata) | 0.9 MB |
| [`scan-ind`](packs/scan-ind) | Indonesian | [`ind.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ind.traineddata) | 0.6 MB |
| [`scan-ita`](packs/scan-ita) | Italian | [`ita.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ita.traineddata) | 1.3 MB |
| [`scan-lat`](packs/scan-lat) | Latin | [`lat.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/lat.traineddata) | 1.7 MB |
| [`scan-msa`](packs/scan-msa) | Malay | [`msa.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/msa.traineddata) | 1.2 MB |
| [`scan-mal`](packs/scan-mal) | Malayalam | [`mal.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/mal.traineddata) | 2.1 MB |
| [`scan-mar`](packs/scan-mar) | Marathi | [`mar.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/mar.traineddata) | 1.0 MB |
| [`scan-nor`](packs/scan-nor) | Norwegian | [`nor.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/nor.traineddata) | 2.0 MB |
| [`scan-fas`](packs/scan-fas) | Persian | [`fas.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/fas.traineddata) | 0.3 MB |
| [`scan-rus`](packs/scan-rus) | Russian | [`rus.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/rus.traineddata) | 1.6 MB |
| [`scan-spa`](packs/scan-spa) | Spanish | [`spa.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/spa.traineddata) | 1.1 MB |
| [`scan-swe`](packs/scan-swe) | Swedish | [`swe.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/swe.traineddata) | 2.5 MB |
| [`scan-syr`](packs/scan-syr) | Syriac | [`syr.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/syr.traineddata) | 1.6 MB |
| [`scan-tam`](packs/scan-tam) | Tamil | [`tam.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/tam.traineddata) | 1.3 MB |
| [`scan-tha`](packs/scan-tha) | Thai | [`tha.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/tha.traineddata) | 0.9 MB |
| [`scan-ukr`](packs/scan-ukr) | Ukrainian | [`ukr.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ukr.traineddata) | 1.6 MB |
| [`scan-urd`](packs/scan-urd) | Urdu | [`urd.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/urd.traineddata) | 1.0 MB |
| [`scan-vie`](packs/scan-vie) | Vietnamese | [`vie.traineddata`](https://github.com/tesseract-ocr/tessdata_fast/blob/main/vie.traineddata) | 0.4 MB |

## Integrity and versioning

- **Pinned manifests.** Every pack has a `manifest.json` listing each file with its size and SHA-256. Jet Search pins the SHA-256 of every manifest in its source code ([`src/files/ocr/pins.ts`](https://github.com/eknowledger/jet-search/blob/main/src/files/ocr/pins.ts)). A downloaded pack is accepted only if its manifest matches the pin and every file matches the manifest; anything else is discarded before it is stored or run.
- **Immutable tags.** Jet Search downloads from a fixed tag (`https://raw.githubusercontent.com/eknowledger/jet-search-packs/v2/packs/`; `v1` stays as it was, and no released version of the plugin used it). Tags are never moved or deleted, so commits to `main` cannot change what a released version of the plugin downloads. A change to any pack is published under a new tag together with a plugin release that pins it.
- **Upstream files.** Language data and the engines' WebAssembly are byte-identical to their upstream releases; the SHA-256 of each uncompressed file is recorded in the manifest as `rawSha256`. The changes to code and to the PP-OCR models' inputs and outputs are listed under [Modifications](#modifications).
- **No network use at run time.** The engines run in a Web Worker inside Obsidian and receive their WebAssembly and model files as bytes. They do not fetch anything themselves.

## Pack format

```
packs/<id>/
  manifest.json        id, format version, description, sources, and the file list
  <name>[.gz]          one entry per file; ".gz" when stored gzipped
```

Fields of each entry in `manifest.json` `files`:

| Field | Meaning |
|---|---|
| `name` | File name after download and decompression |
| `path` | File name in this repository |
| `bytes`, `sha256` | Size and SHA-256 of the file as stored here |
| `gzip` | `true` if the stored file is gzip-compressed |
| `rawBytes`, `rawSha256` | Size and SHA-256 after decompression (gzipped files only) |

Files are gzipped only when that saves at least 10 %.

## Sources and licenses

Each component keeps its original license. Full license texts are in [`LICENSES/`](LICENSES). The `scan` pack also carries the tesseract-wasm, OpenJPEG and pdf.js notices next to the code they cover.

| Component | Version | Used in | License | Source |
|---|---|---|---|---|
| PaddleOCR PP-OCRv6 models (tiny detector, small detector and recogniser) | Hugging Face revisions of 2026-06-18 | `checker`, `photo` and their `-f16` copies | Apache-2.0 | [`PP-OCRv6_tiny_det_onnx`](https://huggingface.co/PaddlePaddle/PP-OCRv6_tiny_det_onnx), [`PP-OCRv6_small_det_onnx`](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_det_onnx), [`PP-OCRv6_small_rec_onnx`](https://huggingface.co/PaddlePaddle/PP-OCRv6_small_rec_onnx); project: [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) |
| PaddleOCR PP-OCRv5 mobile models (detector, script recognisers) | PP-OCRv5 | `photo-det5`, `photo-<script>` and their `-f16` copies | Apache-2.0 | [`PP-OCRv5_mobile_det_onnx`](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx) and the recognisers linked above |
| ONNX Runtime Web | 1.31.1 | `photo`, `photo-f16` | MIT | [onnxruntime.ai](https://onnxruntime.ai), npm [`onnxruntime-web@1.31.1`](https://www.npmjs.com/package/onnxruntime-web/v/1.31.1) |
| Tesseract OCR engine | 5.3.0, as built by tesseract-wasm 0.11.0 | `scan` | Apache-2.0 | [tesseract-ocr/tesseract](https://github.com/tesseract-ocr/tesseract) |
| tesseract-wasm | 0.11.0 | `scan` | BSD-2-Clause | [robertknight/tesseract-wasm](https://github.com/robertknight/tesseract-wasm), npm [`tesseract-wasm@0.11.0`](https://www.npmjs.com/package/tesseract-wasm/v/0.11.0) |
| tessdata_fast language models | commit `8741641` (2024-08-01) | `scan`, `scan-<language>` | Apache-2.0 | [tesseract-ocr/tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast) |
| OpenJPEG (JPEG 2000 decoder) | as built by pdf.js 5.6.205 | `scan` | BSD-2-Clause | [uclouvain/openjpeg](https://github.com/uclouvain/openjpeg) |
| pdf.js OpenJPEG build and loader | 5.6.205 | `scan` | BSD-2-Clause (OpenJPEG build); pdf.js is Apache-2.0 | [mozilla/pdf.js](https://github.com/mozilla/pdf.js), npm [`pdfjs-dist@5.6.205`](https://www.npmjs.com/package/pdfjs-dist/v/5.6.205) |

PaddleOCR, PP-OCR, Tesseract, ONNX Runtime, OpenJPEG and pdf.js are the names of their respective projects; Jet Search is not affiliated with or endorsed by them.

### Modifications

The language data is unmodified. From `v2` on, every PP-OCR model is changed at its input or its output, by [`scripts/packs/adapt-models.py`](https://github.com/eknowledger/jet-search/blob/main/scripts/packs/adapt-models.py) in the Jet Search repository (onnx 1.23.2); the weights and every other node are as PaddleOCR published them. Each model's weights are stored in a file beside it (`det.data` or `rec.data`, ONNX external data), which WebGPU uploads without passing them through the runtime's memory. The changes move work onto the GPU so that less memory crosses between the GPU and Obsidian's window: on 236 photos with known text the text read is the same as with the unmodified models, and the window and the GPU each held 130 to 170 MB less.

| Files | Change |
|---|---|
| Detectors: `photo/det.onnx`, `checker/det.onnx`, `photo-det5/det.onnx` | The input is the picture's 8-bit BGR planes (`uint8`); three nodes in front (Cast, Mul, Sub) do the normalisation `(x / 255 - mean) / std` that the plugin did before |
| Recognisers: `photo/rec.onnx`, `photo-<script>/rec.onnx` | Two outputs instead of the per-step character probabilities: `best`, each step's most likely character (ArgMax, as `int32`), and `best_p`, its probability (ReduceMax) |
| Every model in the `-f16` packs | The adapted model converted to float16 (onnxconverter-common), with the same input and output types. Weights larger than float16's largest value (65504) are kept at it, and each recogniser's last steps (Softmax, ArgMax, ReduceMax) stay float32 |

Three code files are repackaged so that they can run from bytes inside a Web Worker:

| File | Upstream | Change |
|---|---|---|
| `scan/tesseract.js` | `tesseract-wasm/dist/lib.js` | Bundled with esbuild into a classic script that sets `self.tesseractWasm`; `import.meta.url` replaced by a fixed placeholder URL that is never fetched |
| `scan/openjpeg.js` | pdf.js `build/pdf.worker.mjs` | The OpenJPEG loader cut out of the worker, with `export default OpenJPEG` added, then bundled as a classic script that sets `self.OpenJPEGModule` |
| `photo/ort-wasm.mjs` | `onnxruntime-web/dist/ort-wasm-simd-threaded.jsep.mjs` | `import.meta.url` replaced by the same placeholder URL |

The other engine files (`tesseract-core.wasm`, `openjpeg.wasm`, `ort.js` from `ort.all.min.js`, `ort-wasm.wasm` from `ort-wasm-simd-threaded.jsep.wasm`) are unmodified. When Jet Search loads ONNX Runtime it makes a few changes to `ort.js` and `ort-wasm.mjs` in memory, to use less memory on the GPU and in the window ([`src/files/ocr/runtime-code.ts`](https://github.com/eknowledger/jet-search/blob/main/src/files/ocr/runtime-code.ts)); the files stored here are as listed above.

## Building the packs

The PP-OCR models are first adapted by [`scripts/packs/adapt-models.py`](https://github.com/eknowledger/jet-search/blob/main/scripts/packs/adapt-models.py), which checks each downloaded model against a pinned SHA-256 and also writes the half-precision copies. The packs are then built by [`scripts/packs/build-packs.mjs`](https://github.com/eknowledger/jet-search/blob/main/scripts/packs/build-packs.mjs) in the Jet Search repository. It checks every input (the adapted models included) against a pinned SHA-256, writes the packs and their manifests, and writes the manifest pins used by the plugin.

## Issues

This repository does not take pull requests for pack contents. Report problems with OCR or with a pack in the [Jet Search issue tracker](https://github.com/eknowledger/jet-search/issues).
