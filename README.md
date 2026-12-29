# Traffic Sign Recognition (TSR) System

Deep learning experiments for traffic sign classification and detection using a Convolutional Neural Network (CNN) and YOLOv8 models, trained in Google Colab with run artifacts stored in Google Drive.

## Key Results

| Model / Experiment | Dataset | Key Metric | Score |
| :--- | :--- | :--- | :--- |
| Standalone CNN | GTSDB | Accuracy | 98.6% |
| YOLOv8 (Model 1 & Model 2) | Traffic Sign Detection | mAP@50 (Peak) | 98.9% |

## Repository Contents

- **Notebook:** Training and evaluation code exported from Google Colab (`.ipynb`).
- **Results (`results/`):** Selected training curves, confusion matrices, and sample predictions copied from Google Drive `runs/`.
- **Project Report:** Full methodology, preprocessing details, hyperparameter notes, and complete evaluation are available in the project report file in this repository.

## Notes

- Heavy raw datasets and large weight checkpoints are kept outside the repository (e.g., Google Drive) to keep GitHub fast and clean.
