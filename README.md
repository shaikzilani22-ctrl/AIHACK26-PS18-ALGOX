# Crop Disease Detection & Advisory

An offline-first, CPU-friendly, mobile-oriented tool for crop leaf disease
screening. A farmer can provide a leaf photo and receive a crop/disease
prediction, an affected-area heatmap, and conservative advice in English and
Telugu, with pre-generated audio.

> **Project status:** Phase 1 scaffold. Training data, model weights, the
> application, evaluation results, and audio are not included yet.

## Project layout

```text
app/                 Gradio user interface
assets/audio/        Pre-generated English and Telugu clips
assets/fonts/        Bundled Telugu font
configs/             Crop classes and training defaults
data/knowledge/      Advice and translated UI strings
data/sample/         Small, curated sample images
docs/                Evaluation and implementation notes
models/              Exported model and development checkpoints
notebooks/           Reproducible training notebook
scripts/             Data, training, evaluation, and audio utilities
src/                 Reusable training and inference code
tests/               Lightweight project checks
```

Raw datasets and large development checkpoints are intentionally excluded from
version control. See `.gitignore` and the data preparation documentation (to be
added in Phase 2).

## Requirements and setup

- Python 3.11
- A CPU-only machine is sufficient; inference is intended to run fully offline.
- The model and dataset downloads are development/setup steps. The inference
  path will not make network requests.

Create and activate a virtual environment, then install the pinned packages:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Copy `.env.example` to `.env` to override local paths. Do not put credentials in
`.env` or commit private data.

The app and runnable training commands will be documented here when their
implementation phases are complete.

## Data sources and licences

Dataset source links, exact versions, and licence/usage terms will be recorded
alongside the download instructions in Phase 2 and cited here before dataset
use. Check and comply with each source's terms before downloading or
redistributing images. No dataset images are included in this scaffold.

## Model and model licence

The planned classifier uses torchvision MobileNetV3-Small with ImageNet
pretrained weights, fine-tuned for the configured crop classes and exported to
ONNX. The exact weight source, applicable licence, and download reference will
be cited here when the model pipeline is implemented.

## Architecture

Architecture diagram, including the offline inference boundary and the
PyTorch-only Grad-CAM path, will be added in Phase 7.

## Screenshots

_Screenshots will be added after the app is implemented._

## Limitations

This project is decision support, not a diagnosis or a substitute for local
agricultural expertise. Accuracy may vary by crop variety, location, lighting,
camera, and disease stage. Advice must be verified against trusted local
agricultural sources before use.

## Development roadmap

1. Scaffold, configuration, and dependencies (current phase).
2. Dataset download/preparation and leakage-aware splits.
3. Baselines and two-stage CPU-friendly model training.
4. Evaluation, ONNX export, and performance report.
5. Leaf gate, Grad-CAM, knowledge base, and offline audio generation.
6. Gradio application and offline smoke test.
7. Tests, completed documentation, and demo walkthrough.
