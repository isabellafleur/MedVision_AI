# MedVision AI

A browser-based classroom prototype that uses a small convolutional neural network to classify examples from the PneumoniaMNIST chest X-ray benchmark. It demonstrates the path from a public dataset to reproducible training, held-out scoring and an interactive Gradio interface.

**Educational only. Not for diagnosis, screening, triage or patient care. Do not upload clinical images or personal information.** The two outputs are uncalibrated model scores, not probabilities that a patient is ill.

## Run the demo

Install Python 3.12. Open the source folder, then run:

```shell
python3.12 -m venv .venv
source .venv/bin/activate         # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
python app.py
```

Open **http://127.0.0.1:7860**. Choose a built-in benchmark example, confirm the educational-use notice and click **Analyze X-ray**. A trained checkpoint is included, so no dataset download or retraining is needed after dependencies are installed. No public Gradio tunnel is opened.

## Interface

![MedVision demo classifying a public PneumoniaMNIST test example](docs/ui-pneumonia.png)

## Results

The included run scored **85.10% (531/624)** held-out accuracy, compared with **62.5%** for the majority-class baseline. ROC AUC was **0.928**, sensitivity **96.4%**, and specificity **66.2%** at threshold 0.5. The confusion matrix (rows: actual, columns: predicted, ordered Normal then Pneumonia) is `[[155,79],[14,376]]`. These are benchmark results only; see [architecture and limits](docs/ARCHITECTURE.md) and [the measured results](artifacts/metrics.json).

The examples use the first test image of each label. The **Normal**-labeled example is deliberately not hidden: the model predicts Pneumonia, illustrating that a high score can be wrong. The test labels are dataset annotations, not new clinical readings.

## Reproduce and test

```shell
python train.py
python -m pip install pytest==8.4.2
python -m pytest -q
```

Training verifies the official archive checksum, keeps the 4,708 / 524 / 624 train/validation/test splits, and saves the checkpoint with lowest validation loss across five training epochs. The test split is evaluated after checkpoint selection. It builds on the original MedVision Colab proof of concept and preserves the same two-convolution architecture. The revised run uses a fixed seed and a separate reported metrics file; exact results can vary by platform.

| File | Role |
| --- | --- |
| `train.py` | Verified dataset, batched training, checkpoint selection and held-out metrics |
| `app.py` | Image input and preprocessing, model loading, inference and Gradio UI |
| `artifacts/medvision_model.keras` | Trained checkpoint |
| `artifacts/metrics.json` | Run configuration, evaluation and example indices |
| `examples/` | Two attributed examples from the official test split |
| `docs/ARCHITECTURE.md` | Training and inference diagrams, limitations and scaling path |

## Data credits

[PneumoniaMNIST / MedMNIST](https://medmnist.com/) by Yang et al., distributed via [Zenodo](https://doi.org/10.5281/zenodo.10519652). PneumoniaMNIST is licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original pediatric X-ray collection is from [Kermany et al., Cell (2018)](https://doi.org/10.1016/j.cell.2018.02.010). The two PNG examples were extracted unchanged at 28 × 28 pixels from test indices 1 (Normal) and 0 (Pneumonia); the UI enlarges them only for viewing. The full dataset is not bundled.
