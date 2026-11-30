# Jet Search OCR packs

The optional packs that [Jet Search](https://github.com/eknowledger/jet-search) downloads when you turn on **Search text in scans and images**. Nothing here is downloaded before you confirm in Jet, and only the packs for the languages you choose are fetched.

## How Jet checks them

Each pack is a folder with a `manifest.json` that lists every file with its size and SHA-256. Jet pins the SHA-256 of every manifest in its own code, so it accepts a pack only when the manifest matches its pin and every file matches the manifest. Bytes that fail either check are never stored and never run. Jet reads the packs from the `v1` tag of this repository, so a later commit here cannot change what an installed version downloads.

## Packs

| Pack | What it reads | Size |
|---|---|---|
| `checker` | Is there text in this picture: the PP-OCR v6-tiny detector | 1.5 MB |
| `photo` | Images and Chinese/Japanese scans: PP-OCR v6-small (Latin, Chinese, Japanese) and its runtime | 31.6 MB |
| `photo-arabic` | Images in arabic script: a PP-OCR v5-mobile recogniser | 7.6 MB |
| `photo-cyrillic` | Images in cyrillic script: a PP-OCR v5-mobile recogniser | 7.5 MB |
| `photo-det5` | The PP-OCR v5-mobile detector, shared by the script packs | 4.6 MB |
| `photo-devanagari` | Images in devanagari script: a PP-OCR v5-mobile recogniser | 7.5 MB |
| `photo-greek` | Images in greek script: a PP-OCR v5-mobile recogniser | 7.4 MB |
| `photo-korean` | Images in korean script: a PP-OCR v5-mobile recogniser | 7.9 MB |
| `photo-tamil` | Images in tamil script: a PP-OCR v5-mobile recogniser | 7.5 MB |
| `photo-thai` | Images in thai script: a PP-OCR v5-mobile recogniser | 7.5 MB |
| `scan` | Scanned PDF pages: Tesseract (one thread) and English | 2.7 MB |
| `scan-ara` | Scanned pages in ara: a tessdata_fast language file | 0.7 MB |
| `scan-ben` | Scanned pages in ben: a tessdata_fast language file | 0.5 MB |
| `scan-cat` | Scanned pages in cat: a tessdata_fast language file | 0.6 MB |
| `scan-ces` | Scanned pages in ces: a tessdata_fast language file | 1.6 MB |
| `scan-dan` | Scanned pages in dan: a tessdata_fast language file | 1.2 MB |
| `scan-deu` | Scanned pages in deu: a tessdata_fast language file | 0.8 MB |
| `scan-ell` | Scanned pages in ell: a tessdata_fast language file | 0.7 MB |
| `scan-est` | Scanned pages in est: a tessdata_fast language file | 1.9 MB |
| `scan-fas` | Scanned pages in fas: a tessdata_fast language file | 0.3 MB |
| `scan-fra` | Scanned pages in fra: a tessdata_fast language file | 0.6 MB |
| `scan-heb` | Scanned pages in heb: a tessdata_fast language file | 0.5 MB |
| `scan-hin` | Scanned pages in hin: a tessdata_fast language file | 0.9 MB |
| `scan-ind` | Scanned pages in ind: a tessdata_fast language file | 0.6 MB |
| `scan-ita` | Scanned pages in ita: a tessdata_fast language file | 1.2 MB |
| `scan-lat` | Scanned pages in lat: a tessdata_fast language file | 1.7 MB |
| `scan-mal` | Scanned pages in mal: a tessdata_fast language file | 2.0 MB |
| `scan-mar` | Scanned pages in mar: a tessdata_fast language file | 1.0 MB |
| `scan-msa` | Scanned pages in msa: a tessdata_fast language file | 1.1 MB |
| `scan-nld` | Scanned pages in nld: a tessdata_fast language file | 2.8 MB |
| `scan-nor` | Scanned pages in nor: a tessdata_fast language file | 1.9 MB |
| `scan-rus` | Scanned pages in rus: a tessdata_fast language file | 1.5 MB |
| `scan-spa` | Scanned pages in spa: a tessdata_fast language file | 1.1 MB |
| `scan-swe` | Scanned pages in swe: a tessdata_fast language file | 2.4 MB |
| `scan-syr` | Scanned pages in syr: a tessdata_fast language file | 1.5 MB |
| `scan-tam` | Scanned pages in tam: a tessdata_fast language file | 1.3 MB |
| `scan-tha` | Scanned pages in tha: a tessdata_fast language file | 0.9 MB |
| `scan-ukr` | Scanned pages in ukr: a tessdata_fast language file | 1.5 MB |
| `scan-urd` | Scanned pages in urd: a tessdata_fast language file | 1.0 MB |
| `scan-vie` | Scanned pages in vie: a tessdata_fast language file | 0.4 MB |

## Sources and licenses

The packs hold third-party engines and models, stored gzipped. The only change is to the JPEG 2000 decoder, which is cut out of pdf.js's worker with an export added so Jet can load it. Each keeps its own license:

- OpenJPEG (BSD-2-Clause) as built by pdf.js 5.6.205 (Mozilla wrapper, BSD-style)
- PaddleOCR PP-OCR models (Apache-2.0)
- Tesseract (tesseract-wasm 0.11.0, BSD-2-Clause wrapper; Tesseract engine Apache-2.0)
- onnxruntime-web 1.31.1 (MIT)
- tessdata_fast (Apache-2.0)
