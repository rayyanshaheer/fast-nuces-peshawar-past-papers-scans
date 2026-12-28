# FAST-NUCES Peshawar Past Papers — Raw Scans Vault

Sibling repository storing **compressed original exam scans** (`max 2000 px`, JPEG quality `85`, EXIF-oriented) referenced by [`fast-nuces-peshawar-past-papers`](https://github.com/rayyanshaheer/fast-nuces-peshawar-past-papers).

## Current Vault Status
- **76 courses · 671 paper folders · 1,456 compressed scan images** (1-to-1 matched with the archive repo)
- **Option A canonical naming:** `courses/<CODE>-<slug>/<canonical_slug>/<canonical_slug>_page_XX.jpg`, kept in sync post-merge via `exam-ocr sync-scans`
- **`manifest.json`:** maps every image's `sha256` hash to its canonical repo path to prevent cross-source duplicates (Facebook, GitHub, Drive, Dropbox)

## Auto-Queue OCR (How New Scans Are Processed)
Contributors run [`exam-ocr-pipeline`](https://github.com/rayyanshaheer/exam-ocr-pipeline) (no local `./input` folder needed):
- **Cloud GPU (Colab / Kaggle, highest accuracy):** auto-selects **`qwen3-vl` Instruct** (`qwen3-vl:32b-instruct` on A100/G4, `30b-a3b-instruct` on L4, `8b-instruct` on T4) — used for `655 / 671` papers in the archive.
- **Local Docker / PC:** auto-selects **`qwen2.5vl:3b`** (CPU) or **`qwen2.5vl:7b`** (≥5.25 GB usable VRAM), overridable via `--model qwen3-vl:...`.
- Pending papers are detected automatically by comparing this repo's Git tree against the archive repo's live **`index` branch** `data/catalog.json`.

## Contributing New Scans
1. Add compressed JPEG scans (`max 2000 px`, quality `85`, EXIF-oriented) under `courses/<CODE>-<slug>/<year>-<sem>-<exam>/page_01.jpg` (or open a PR).
2. Do **not** commit personal student details if avoidable — `exam-ocr-pipeline` automatically scrubs handwritten student PII and solutions during transcription.
3. Once an OCR PR is merged into `fast-nuces-peshawar-past-papers`, maintainers run `exam-ocr sync-scans` to rename the folder and images to Option A canonical filenames and update `manifest.json`.
