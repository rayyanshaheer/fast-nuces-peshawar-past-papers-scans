# FAST-NUCES Peshawar Past Papers — Raw Scans Vault

Sibling repository storing **compressed original exam scans** (`max 2000 px`, JPEG quality `85`, EXIF-oriented) referenced by [`fast-nuces-peshawar-past-papers`](https://github.com/rayyanshaheer/fast-nuces-peshawar-past-papers).

- `manifest.json` maps every file's `sha256` hash to its canonical path to prevent cross-source duplicates (Facebook, GitHub, Drive, Dropbox).
- **Auto-Queue OCR:** Contributors run [`exam-ocr-pipeline`](https://github.com/rayyanshaheer/exam-ocr-pipeline) locally — it automatically detects any newly pushed paper here that is missing from the archive's `data/catalog.json`.
