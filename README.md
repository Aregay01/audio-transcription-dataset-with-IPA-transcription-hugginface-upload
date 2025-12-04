# Tigrinya Audio Dataset Processor & IPA Converter

A ready-to-run pipeline that loads an audio + Geʽez (Tigrinya) transcription dataset from Google Drive or local disk, converts transcriptions to IPA using **Epitran**, builds a `datasets.Dataset` with `audio`, original text, and IPA columns, then uploads the dataset (audio files with Git LFS) to the Hugging Face Hub.

---

## Quickstart (one-minute)

1. Put your `metadata.csv` and audio folder (e.g. `waves/`) under a root folder (example: `/MyDrive/formated/`).
2. Configure the **USER CONFIG** block at the top of the script (set `LOCAL_ROOT`, `CSV_REL_PATH`, `TARGET_DATASET_REPO`, etc.).
3. Run the script in Colab or locally (instructions below).
4. Your dataset will appear at `https://huggingface.co/datasets/<your-repo>`.

---

## Requirements

Install (Colab or local):

```bash
pip install huggingface_hub datasets pandas soundfile epitran
```

> In Colab you may use:
> `!pip install -q huggingface_hub datasets pandas soundfile epitran`

---

## Example repository files

```
project/
├─ prepare_and_push.py      # your script (the one you pasted)
└─ README.md                # this file
```

---

## Example `metadata.csv` (required columns)

```csv
audio_file,no_extra_space_text,raw
waves/audio_001.wav,ሰላም እንታይ ኣለኻ?,...
waves/audio_002.wav,ሰላም ደሓን ነይር?,...
```

* `audio_file` — filename or path (basenames are resolved relative to `LOCAL_ROOT/AUDIO_DIR_REL`)
* `no_extra_space_text` — the Tigrinya/Geʽez transcription
* `IPA_transcription` — will be created by the script if missing (empty if Epitran is not installed or fails)
* `raw` — example of a column you may drop (config `COLUMNS_TO_REMOVE`)

---

## USER CONFIG (edit at the top of your script)

```python
# Mode: "drive" (Colab) or "local"
INPUT_MODE = "drive"

DRIVE_MOUNT_POINT = "/content/drive"
LOCAL_ROOT = "/content/drive/MyDrive/formated"   # root folder containing CSV and audio
CSV_REL_PATH = "metadata.csv"

# CSV column names
AUDIO_FILENAME_COL = "audio_file"
TG_COL = "no_extra_space_text"
IPA_COL = "IPA_transcription"

AUDIO_DIR_REL = "waves"
DROP_MISSING = True

COLUMNS_TO_REMOVE = ["raw"]

# Hugging Face dataset repo: "your-username/your-repo-name"
TARGET_DATASET_REPO = "username/tigrinya-speech"
PRIVATE = False
```

> Make sure `TARGET_DATASET_REPO` is set before running the upload step.

---

## Run in Google Colab

1. Open a new Colab notebook.
2. Install deps:

```python
!pip install -q huggingface_hub datasets pandas soundfile epitran
```

3. Upload your script (or paste it into a notebook cell). Set `INPUT_MODE = "drive"` and `LOCAL_ROOT` to your Drive path containing the dataset.
4. Run the script cell. When it calls `notebook_login()` an interactive Hugging Face login prompt will appear — sign in.
5. Wait for the `dataset.push_to_hub(...)` to complete (LFS upload). The notebook prints the dataset URL when finished.

---

## Run locally (Linux/macOS/Windows)

1. Install deps:

```bash
pip install huggingface_hub datasets pandas soundfile epitran
```

2. Authenticate with Hugging Face (choose one):

* CLI:

```bash
huggingface-cli login
```

* or set environment variable (use a token from [https://huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)):

```bash
export HF_TOKEN="hf_xxx..."        # Linux/macOS
setx HF_TOKEN "hf_xxx..."          # Windows (PowerShell)
```

3. Edit the script to `INPUT_MODE = "local"` and set `LOCAL_ROOT` to your dataset folder. Ensure `TARGET_DATASET_REPO` is set.
4. Run:

```bash
python prepare_and_push.py
```

---

## What the script does (summary)

1. (If `INPUT_MODE == "drive"`) mounts Google Drive (Colab).
2. Loads the CSV at `LOCAL_ROOT / CSV_REL_PATH`.
3. Creates `IPA_transcription` column if missing.
4. Attempts Tigrinya → IPA transliteration with **Epitran** (`tir-Ethi`); if Epitran is missing or fails, IPA cells remain blank for manual correction.
5. Resolves audio file paths (relative to `LOCAL_ROOT/AUDIO_DIR_REL`) and optionally drops missing audio rows.
6. Builds a `datasets.Dataset` with features: `audio` (Audio), `no_extra_space_text` (string), `IPA_transcription` (string).
7. Logs in to Hugging Face and creates/uses `TARGET_DATASET_REPO`.
8. Pushes the dataset to the Hub (uploads files via git-LFS).

---

## Output on Hugging Face

Resulting dataset has columns:

* `audio` — local audio files uploaded with LFS
* `no_extra_space_text` — original Geʽez transcription
* `IPA_transcription` — IPA transliteration (may be blank if Epitran not available)

Visit: `https://huggingface.co/datasets/<your-username>/<repo-name>`

---

## Troubleshooting

* **Epitran errors / missing IPA**: ensure you installed `epitran` and its language data. If Epitran can't initialize for `tir-Ethi`, IPA stays blank — you can later fill it manually or use a custom G2P script.
* **Missing audio files**: verify `audio_file` paths in the CSV and the `AUDIO_DIR_REL` setting.
* **Push hangs / slow**: large audio uploads depend on your network; the push uses git-LFS. For many large files, expect this to take time.
* **Authentication errors**: run `huggingface-cli login` locally or `notebook_login()` in Colab.

---

## Tips

* For reproducibility, keep the generated CSV copy (`*_with_ipa.csv`) that the script writes.
* If you want automatic IPA for languages not supported by Epitran, consider training a G2P model or using other grapheme→IPA tools.

---

## License & Credits

* Include your chosen license and credit the tools used (Epitran, Hugging Face `datasets`, `huggingface_hub`, etc.)

---

## Contact / Support

If you want, I can:

* Create a Colab notebook version with UI cells and widgets.
* Add automatic HF token detection (env var fallback).
* Add a script mode to only *validate* files without pushing.

---
