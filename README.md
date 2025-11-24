# AI in Cheminformatics - Lecture Examples

This repository contains examples and code for the **AI in Cheminformatics** lecture.

## Contents

- **`bbbp_analysis.ipynb`**: Complete Jupyter notebook demonstrating a machine learning pipeline for predicting Blood-Brain Barrier Penetration (BBBP) using molecular fingerprints and XGBoost
- **`Presentation.pdf`**: Lecture presentation slides
- **`Transcript.pdf`**: Transcript of the lecture

## Notebook Overview

The `bbbp_analysis.ipynb` notebook includes a complete workflow:

1. **Dataset Download**: Downloads the BBBP dataset from DeepChem
2. **Molecular Parsing**: Parses SMILES strings using RDKit and adds molecular identifiers (InChI, InChIKey, ID)
3. **Data Quality Analysis**: 
   - Lists molecules that failed to parse
   - Deduplicates by molecular ID and identifies molecules with inconsistent labels
   - Analyzes unassigned stereocenters with histogram visualization
4. **Fingerprint Generation**: Creates 9 different Morgan fingerprint configurations (3 radii × 3 lengths)
5. **Dataset Splitting**: Uses Butina clustering for train/test split (~80/20)
6. **Model Training**: Trains XGBoost models on all 9 fingerprint configurations and selects the best model
7. **Model Evaluation**: 
   - Visualizes test predictions (TP, TN, FP, FN)
   - Tests on known molecules (passing_barrier and non_passing lists)
   - Shows only incorrectly predicted molecules

## Requirements

The project uses `uv` for dependency management. Install dependencies with:

```bash
uv sync
```

Key dependencies:
- pandas
- rdkit
- xgboost
- scikit-learn
- matplotlib
- jupyter

## Usage

Open the notebook in Jupyter:

```bash
jupyter notebook bbbp_analysis.ipynb
```

Or use JupyterLab:

```bash
jupyter lab bbbp_analysis.ipynb
```

Make sure to select the Python interpreter from the `.venv` virtual environment.

## Files

- `bbbp_analysis.ipynb` - Main analysis notebook
- `pyproject.toml` - Project dependencies
- `uv.lock` - Locked dependency versions
- `Presentation.pdf` - Lecture presentation
- `Transcript.pdf` - Lecture transcript

