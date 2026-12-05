# Banknote Authentication
## Analysis of Digitally Transformed Banknote Images

### Oluwateni Talabi, Aaron White
### University of Texas at Arlington
### DATA 3461
### Fall 2026

This dataset uses the data extracted from digitally transformed images of genuine and forged banknote-like specimins to predict whether particular samples are genuine or forged. Using a support vector classifier model we are able to produce strong results in predicting genuine/forged. After dimension reduction through principal component analysis we achieved strong results again with a 25% reduction to the data requirement.

## Repository Structure
* `Data/` - [UCI Banknote Authentication](https://archive.ics.uci.edu/dataset/267/banknote+authentication)
* `Notebooks/` - Contains main notebook `final.ipynb`
* `Figures/` - Saved output of figures in `final.ipynb` in `.png` format

## Setup & Installation
1. Close this repository:
```bash
git clone https://github.com/aarondwhite/DATA-3461-Final-Project.git
cd DATA-3461-Final-Project
```
2. Install the required packages:
```bash
pip install -r requirements.txt
```

## How to Reproduce Results
1. Navigate to `Notebooks` directory. Open `final.ipynb` in Jupyter Notebook or VSCode.
2. Run all cells from top to bottom to generate all results and figures found in `Figures` directory.