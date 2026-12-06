# pusl3123-ml-coursework
Coursework for PUSL3123 AI & Machine Learning: CIFAR-10 MLP/CNN experiments and a real-time facial expression recognition app (FER2013) built with PyTorch and OpenCV.

## Assessment 1 – Prerequisites & Libraries

### System requirements
- Python 3.9 or newer
- Windows (tested on Windows 10/11)
- Sufficient RAM (≥8 GB recommended) for loading the CIFAR-10 dataset

### Python libraries
Install the required packages with:

```bash
pip install -r assessment1/requirements.txt
```

The `assessment1/requirements.txt` contains:

```
torch
torchvision
matplotlib
numpy
```

These libraries provide:
- **PyTorch** – model definition and training
- **torchvision** – transforms and CIFAR-10 data utilities
- **matplotlib / numpy** – plotting and data handling

Activate a virtual environment before installing:
```bash
python -m venv venv
venv\Scripts\activate  # Windows PowerShell
pip install -r assessment1/requirements.txt
```

## Assessment 1 – CIFAR-10 Experiments

Assessment 1 contains four Jupyter notebook exercises under `assessment1/src/`, each with its own markdown cells explaining the aim, configuration, results, and requirement verification:

| Notebook | Exercise | Description |
|---|---|---|
| `Exercise_1_MLP.ipynb` | Exercise 1 | Multi-Layer Perceptron (MLP) classifier with 3 hidden linear layers (2048, 1024), BatchNorm, Dropout, label smoothing, augmentation, and early stopping on CIFAR-10. |
| `Exercise_2_CNN.ipynb` | Exercise 2 | Convolutional Neural Network (CNN) classifier with 3 trainable conv layers, trained under identical settings to the MLP and compared against it. |
| `Exercise_3_Regularisation.ipynb` | Exercise 3 | Regularisation and generalisation study comparing model variants across dropout and augmentation settings. |
| `Exercise_4_Model_Complexity.ipynb` | Exercise 4 | Systematic study of CNN width and depth across six architectural configurations, recording parameters, training loss, and validation accuracy. |

Run a notebook by opening it in Jupyter (`jupyter notebook` or VS Code) and selecting **Kernel > Restart & Run All**. CIFAR-10 downloads automatically to `assessment1/src/data/`.

## Repository File Structure
```
.
├─ README.md                     # This file
├─ assessment1/                  # Assessment 1: CIFAR-10 MLP/CNN experiments
│   ├─ README.md                 # Overview for assessment 1
│   ├─ requirements.txt          # Python dependencies for assessment 1
│   ├─ SAMPLE.txt                # Example file (optional)
│   ├─ data/                     # CIFAR-10 dataset and train.csv
│   │   ├─ cifar-10-batches-py/
│   │   └─ train.csv
│   ├─ src/                      # Jupyter notebooks (Exercises 1-4)
│   │   ├─ __init__.py           # Package init
│   │   ├─ Exercise_1_MLP.ipynb
│   │   ├─ Exercise_2_CNN.ipynb
│   │   ├─ Exercise_3_Regularisation.ipynb
│   │   ├─ Exercise_4_Model_Complexity.ipynb
│   │   ├─ *.pth                 # Saved model checkpoints
│   │   └─ *.csv                 # Experiment results (regularisation, width/depth)
│   ├─ results/                  # Generated result figures
│   │   ├─ exercise3/
│   │   └─ exercise4/
├─ assessment2/                  # Assessment 2: model improvement & ablation study
│   ├─ README.md                 # Overview for assessment 2
│   ├─ requirements.txt          # Python dependencies for assessment 2
│   ├─ src/                      # Training, evaluation, and inference scripts
│   ├─ configs/                  # YAML configuration files
│   ├─ data/                     # Additional data (optional)
│   ├─ models/                   # Saved model checkpoints
│   ├─ notebooks/                # Exploratory Jupyter notebooks
│   └─ reports/                  # Tables/figures for the final report
├─ .gitignore                    # Git ignore patterns
└─ other project files as needed
```

The structure separates data, source code, configuration, and results for each assessment, making it easy to run experiments and generate the required reports.
