# Galaxy morphology classification

[![Notebook structure](https://github.com/gustavorubim/galaxy-morphologies-deeplearning/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gustavorubim/galaxy-morphologies-deeplearning/actions/workflows/ci.yml)

A notebook-based research study classifying galaxy images as **uncertain, elliptical, or spiral** with a convolutional neural network. This repository archives experimental notebooks, a project report, and recorded evaluation outputs.

![CNN architecture](output/galaxy_cnn_architecture.png)

## Recorded results

The committed [classification report](output/classification%20report.txt) records the following rounded scores (a historical run, not a new replication).

| Split | Images | Accuracy | Macro F1 |
|---|---:|---:|---:|
| Training | 467,466 | 0.83 | 0.76 |
| Validation | 100,192 | 0.82 | 0.75 |
| Test | 100,175 | 0.82 | 0.76 |

![Recorded test confusion matrix](output/confusion_matrix_test.png)

The test-set elliptical recall was 0.52; aggregate accuracy obscures important per-class differences. See the classification report for precision, recall and support.

## Explore the study

- [Project report (PDF)](galaxy-morphologies.pdf)
- [v04 training notebook](CNN_Trainer_v04_with_profiler_Resnet18_nonewieghts_wc.ipynb)
- [v05 smaller model](CNN_Trainer_v05_smaller.ipynb)
- [v05 metrics-adjusted notebook](CNN_Trainer_v05_smaller_metrics%20adjusted.ipynb)

These are experiment snapshots, not an independently reproducible turnkey package. The notebooks reference Galaxy Zoo 1 labels (`GalaxyZoo1_DR_table2.csv`) and local image/checkpoint paths; the original data and execution environment are not bundled. Review each notebook's data configuration, exact split, and dependencies before running. Dependencies visible in the notebook include PyTorch/torchvision, pandas, NumPy, Pillow, scikit-learn, matplotlib, TensorBoard, tqdm, Albumentations, OpenCV and seaborn. GPU/CUDA was used in the recorded training.

The lightweight CI validates notebook JSON structure only; it does not execute notebook code or reproduce the training metrics.

## Contributing and usage

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Data and third-party materials retain their applicable terms; no repository-wide license file has been established. Confirm data, paper and code rights before redistribution.
