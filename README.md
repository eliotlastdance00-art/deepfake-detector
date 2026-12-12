<p align="center">
  <img src="docs/assets/logo.svg" alt="Deepfake Detector logo" width="120" />
</p>

<h1 align="center">Deepfake Detector</h1>

<p align="center">
  <b>Self-hosted web app that checks whether a video, image or audio file is genuine or manipulated.</b><br/>
  Detects face swaps and synthetic voices · shows a fake probability · highlights suspicious regions · exports a PDF report
</p>

<p align="center">
  <a href="https://github.com/eliotlastdance00-art/deepfake-detector/actions/workflows/ci.yml"><img src="https://github.com/eliotlastdance00-art/deepfake-detector/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <img src="https://img.shields.io/badge/python-3.11%20%E2%80%93%203.13-3776AB?logo=python&logoColor=white" alt="Python 3.11–3.13" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/macOS%20%C2%B7%20Linux%20%C2%B7%20Windows-555" alt="macOS · Linux · Windows" />
  <img src="https://img.shields.io/badge/UI-EN%20%C2%B7%20RU%20%C2%B7%20TK-6f5cff" alt="UI in English, Russian, Turkmen" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT license" /></a>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-how-it-works">How it works</a> •
  <a href="#-measured-results">Results</a> •
  <a href="#-quick-start">Quick start</a> •
  <a href="#-limitations">Limitations</a> •
  <a href="#-development">Development</a> •
  <a href="README.tk.md">🇹🇲 Türkmençe</a>
</p>

<p align="center">
  <img src="docs/assets/screen-scan.jpg" alt="Scan page: the detective magnifier inspects a portrait while the pipeline steps and progress are shown" width="860" />
</p>

<p align="center">
  <img src="docs/assets/screen-login.jpg" alt="Login page" width="427" />
  <img src="docs/assets/screen-upload.jpg" alt="Upload page" width="427" />
</p>

<p align="center">
  <img src="docs/assets/screen-phone.png" alt="On a phone: login, upload, analysis, result" width="760" />
</p>

<p align="center"><sub>
  Screenshots from the running app. The sample portrait is <b>fully AI-generated</b>, yet the model calls it “Real”:
  it was trained to detect face swaps, not fully synthetic images. That is a real limit of the system, see <a href="#-limitations">Limitations</a>.
</sub></p>

## ✨ Features

| | Screen | What it does |
|---|---|---|
| 🔐 | **Login** | Sign in or create an account (Argon2id password hashing, JWT sessions) |
| 📤 | **Upload** | Video, image or audio by drag and drop. The file type is detected from its content, not its name; unsupported files are rejected with a clear message |
| 🔬 | **Scan** | Frame extraction → face detection and cropping → audio preparation → neural networks, with live progress for each step |
| 📊 | **Result** | Fake probability (%), a three-way verdict (**Real / Suspicious / Fake**) and per-frame and per-audio-segment charts |
| 🔥 | **Heatmaps** | Grad-CAM maps that show which facial regions drove the “fake” score |
| 📄 | **Report** | PDF report in English, Russian or Turkmen |
| 🕘 | **History** | Past scans with search, filters and statistics (SQLite) |

The interface comes in three languages, light and dark themes, and adapts to phone screens. **Everything runs on your own machine: files are never sent anywhere.**

## 🧠 How it works

```mermaid
flowchart LR
    F[/Uploaded file/] --> T{Content sniffing}
    T -->|video| V[Frames via FFmpeg / OpenCV]
    T -->|image| I[Image]
    T -->|audio| A[16 kHz mono, 4 s segments]
    V --> D[YuNet face detection + crop]
    I --> D
    V -. audio track .-> A
    D --> E[EfficientNet-B4]
    A --> S[AASIST]
    E --> G[Grad-CAM heatmaps]
    E --> R{Calibrated thresholds}
    S --> R
    R --> O([Real · Suspicious · Fake])
    O --> P[PDF report + history]
```

- **Visual (face swap):** EfficientNet-B4 trained on FaceForensics++ (c23).
- **Audio (synthetic voice):** AASIST, starting from the authors' official weights and fine-tuned jointly on ASVspoof 2019 LA and a Turkmen speech corpus.
- **Explainability:** Grad-CAM shows which parts of the face pushed the score towards “fake”.
- **Verdict:** two thresholds are chosen on validation data; scores in between are “Suspicious”. In videos, audio is supporting evidence only and can raise the verdict up to “Suspicious”. With no face and no speech, the system does not guess: it says “could not determine”.

Design and security notes: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## 📊 Measured results

Only numbers that were actually measured are listed here. Raw data: [`docs/metrics/`](docs/metrics/).

| Model | Dataset | AUC | EER | Note |
|---|---|---|---|---|
| Visual · EfficientNet-B4 | FaceForensics++ c23, official test split (840 videos) | **0.9914** | **3.00 %** | per video |
| Audio · AASIST (English) | ASVspoof 2019 LA eval (71 237 recordings) | **0.9952** | **3.40 %** | |
| Audio · AASIST (Turkmen) | Turkmen test split (6031 recordings) | 0.759 | 31.1 % | provisional; verdict capped at “Suspicious” |

<details>
<summary><b>Detailed tables</b></summary>

<br>

### Visual · EfficientNet-B4

Trained on FaceForensics++ (c23) with `training/train_visual.py` on Kaggle 2×T4 for 12 epochs (best: epoch 7). The **official split** was used: 4320 training, 840 validation and 840 test videos, with each person in one split only. Temperature and thresholds were chosen on validation; the numbers below are on the **unseen test split** (140 real + 700 fake videos; 2240 + 11 200 frames).

| Metric | Frame | Video |
|---|---|---|
| AUC | 0.9832 | 0.9914 |
| EER | 5.27 % | 3.00 % |
| Accuracy (threshold 0.5) | 95.10 % | 96.55 % |

Per-video verdicts on the test split (thresholds: ≤ 52.6 % Real, ≥ 82.8 % Fake):

| Ground truth | Real | Suspicious | Fake |
|---|---|---|---|
| Real videos (140) | 93.6 % | 5.7 % | 0.7 % |
| Fake videos (700) | 2.3 % | 4.1 % | 93.6 % |

Per-method video AUC: Deepfakes 0.997, FaceShifter 0.996, Face2Face 0.992, FaceSwap 0.991, NeuralTextures 0.982 (hardest).

These numbers hold for FaceForensics++ only. No cross-dataset evaluation (for example Celeb-DF) was run; accuracy of such models usually drops noticeably on unfamiliar data.

### Audio · AASIST fine-tuned for Turkmen (provisional)

The official weights only knew English studio speech and failed on Turkmen. The model was fine-tuned on ASVspoof 2019 LA plus a Turkmen corpus (real: Common Voice and broadcast speech; fake: 9 generators) with `training/train_audio.py` on Kaggle T4 for **6 epochs** (time-limited; loss was still falling). The test split contains 2 generators never seen in training.

| Metric | Before (official weights) | After |
|---|---|---|
| Turkmen test · AUC | 0.393 | 0.759 |
| Turkmen test · EER | 57.9 % | 31.1 % |
| Seen generators · EER | — | 26.2 % |
| Unseen generators · EER | — | 37.9 % |
| ASVspoof 2019 LA eval · AUC | 0.9991¹ | 0.9952 |
| ASVspoof 2019 LA eval · EER | 1.62 %¹ | 3.40 % |

¹ measured on a 3000-recording subset of eval.

**Takeaway:** a large improvement on Turkmen speech, but not yet reliable: 8.3 % of real speech is still scored “Fake”, so the app never lets the audio verdict go above “Suspicious” (`max_verdict` in the model card). Strong against MMS-TTS synthesis (99 % caught); weak against neural codec or vocoder resynthesis (DAC 22 %, unseen Vocos 8 %).

</details>

## 🚀 Quick start

Model weights are included in the repository, so there is nothing extra to download.

| Option | Best for | You need |
|---|---|---|
| 💻 [Local install](#-local-install) | running on your own computer | Python 3.11–3.13, Git |
| 🐳 [Docker](#-docker) | one command, nothing installed on the host | Docker |
| ☁️ [GitHub Codespaces](#%EF%B8%8F-github-codespaces) | trying it in the browser | a free GitHub account |

**Requirements:** 2 GB free RAM (the app uses about 1.2 GB), about 2 GB disk, internet for the first install (about 300 MB). No GPU and no separate FFmpeg install needed.

### 💻 Local install

```bash
git clone --depth 1 https://github.com/eliotlastdance00-art/deepfake-detector.git
cd deepfake-detector
python3 -m venv .venv
source .venv/bin/activate        # Windows (PowerShell): py -m venv .venv; .venv\Scripts\Activate.ps1
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install -e .
dfd serve                        # open http://localhost:8000
```

On Intel Macs use Docker (recent PyTorch builds no longer support them). If you have Python 3.14 or newer, install 3.13 (`brew install python@3.13`); 3.14 is not tested yet.

### 🐳 Docker

```bash
git clone --depth 1 https://github.com/eliotlastdance00-art/deepfake-detector.git
cd deepfake-detector
docker compose up --build        # open http://localhost:8000
```

Data is kept in the `dfd-data` volume. To change settings: `cp .env.example .env` and edit it.

### ☁️ GitHub Codespaces

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/eliotlastdance00-art/deepfake-detector?quickstart=1)

The dev container installs everything and starts the server on port 8000 (first start takes 4–5 minutes). The URL and the admin password are printed in the terminal; run `bash scripts/codespace.sh info` to see them again.

### After installing

| Task | How |
|---|---|
| First login | Create an account on the login page; **the first account becomes the administrator** |
| Different port | `dfd serve --port 8080` |
| Create a user from the terminal | `dfd create-user <name> --admin` |
| List installed models | `dfd models` |
| Update | `git pull`, then `pip install -e .` |

<details>
<summary><b>⚙️ Settings</b> (all optional, via environment variables or <code>.env</code>)</summary>

<br>

| Variable | Default | Meaning |
|---|---|---|
| `DFD_ADMIN_USERNAME`, `DFD_ADMIN_PASSWORD` | — | Administrator created at startup. If unset, the first account becomes admin |
| `DFD_ALLOW_REGISTRATION` | `true` | Allow sign-up on the login page |
| `DFD_MAX_UPLOAD_MB` | `200` | Maximum file size |
| `DFD_MAX_DURATION_S` | `600` | Maximum video or audio length (seconds) |
| `DFD_VIDEO_FRAMES` | `24` | Number of frames sampled from a video |
| `DFD_DEVICE` | `auto` | `auto`, `cpu` or `cuda` |
| `DFD_DATA_DIR` | `data` | Folder for the database and uploaded files |

Full list: [.env.example](.env.example). Troubleshooting for slow or unstable internet (resumable downloads with `scripts/fetch_wheels.py`) is in the [Turkmen README](README.tk.md#troubleshooting).

</details>

## ⚠️ Limitations

- The result is an automated model estimate, not proof. Important decisions need an expert review.
- The visual model learned the five manipulation methods in FaceForensics++. Accuracy can be much lower on material made with other methods: fully generated images, diffusion models, newer face-swap tools.
- Heavily compressed, tiny or dark videos may make a genuine file look “Suspicious”.
- The Turkmen audio model is **not yet reliable** (AUC 0.76), so its verdict is capped at “Suspicious”. Longer training is planned.
- The audio model is trained on **speech**. Do not trust its output on music, noise or pure tones.
- Only faces are analysed visually; with no face, there is no visual verdict.

## 🛠 Development

```bash
make install     # CPU PyTorch + project + dev tools
make check       # ruff + mypy (strict) + pytest
make run
```

The test suite (118 tests) runs the real pipeline (FFmpeg, OpenCV, PyTorch, Grad-CAM, PDF) on synthetic media with tiny random networks, so it needs neither internet nor a GPU. On every push GitHub Actions runs lint, type checks and tests, then builds the Docker image, starts it and checks it with `scripts/smoke_test.py`.

Retraining (Kaggle GPU): `training/train_visual.py`; audio fine-tuning and evaluation: `training/train_audio.py`, `training/eval_audio.py`; launching on Kaggle: `scripts/kaggle_run.py`.

### Architecture

Clean Architecture: the domain knows nothing about FastAPI, SQLite or PyTorch.

```
src/dfd/domain          pure logic: rules, verdict, ports
src/dfd/application     use cases: authentication, scanning
src/dfd/infrastructure  SQLite, FFmpeg, models, Grad-CAM, PDF, security
src/dfd/presentation    FastAPI + web UI (plain HTML/CSS/JS, no external assets)
training/               model training and evaluation
tests/                  unit and API tests
weights/                models and their model cards (model_card.json)
```

**Stack:** Python · FastAPI · SQLAlchemy / SQLite · PyTorch + timm · OpenCV (YuNet) · FFmpeg · fpdf2 · Docker · GitHub Actions · ruff · mypy (strict)

## 🤝 Contributing

Found a bug, a file that was judged wrongly, or have an idea? [Open an issue](https://github.com/eliotlastdance00-art/deepfake-detector/issues/new/choose) in English, Russian or Turkmen.

| | |
|---|---|
| 🧭 How to contribute | [CONTRIBUTING.md](CONTRIBUTING.md) |
| 🔒 Reporting a vulnerability | [SECURITY.md](SECURITY.md) |
| 📝 Changes | [CHANGELOG.md](CHANGELOG.md) |
| 📚 Citing | [CITATION.cff](CITATION.cff) |

## 📜 License

Code: [MIT](LICENSE). Third-party models and datasets keep their own licences: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

<p align="center"><sub>Built by <a href="https://github.com/eliotlastdance00-art">Osman</a> · Need an AI-powered tool or a Python backend? <a href="https://www.fiverr.com/s/zAzbLoe">Hire me on Fiverr</a></sub></p>
