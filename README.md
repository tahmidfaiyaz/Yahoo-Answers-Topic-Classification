# Yahoo Answers Topic Classification

CSE440: Natural Language Processing II — Lab Project

## Objective

Classify community questions and their best answers into 10 topic categories using traditional machine learning, recurrent neural networks and transformer-based models.

## Dataset

[Yahoo Answers 10 Categories for NLP](https://huggingface.co/datasets/yassiracharki/Yahoo_Answers_10_categories_for_NLP)

## Planned experiments

- TF-IDF and Word2Vec; BERT tokenization and contextual representations.
- Random Forest, Logistic Regression and Multinomial Naive Bayes.
- SimpleRNN, GRU, LSTM, Bidirectional SimpleRNN, Bidirectional GRU, Bidirectional LSTM and BERT Base.
- At least three manual hyperparameter configurations per model, selected on validation data.
- Accuracy, macro-F1, confusion matrices and full classification reports on the test set.
- Optional input ablation and deployment after mandatory experiments.

## Project structure

| Folder | Purpose |
| --- | --- |
| `notebooks/` | EDA, preprocessing, representations, model training and evaluation |
| `src/` | Reusable configuration, data loading, preprocessing and evaluation code |
| `data/` | Local raw and processed datasets and split files |
| `models/` | Local trained model weights |
| `results/` | Figures, tuning tables and comparison results |
| `report/` | ACL-style research report |
| `deployment/` | Optional prediction application |
| `submission/` | Final integrated notebook and deliverables |

Planned notebooks (to be created during development):

```text
01_EDA.ipynb
02_Preprocessing.ipynb
03_Text_Representations.ipynb
04_Machine_Learning.ipynb
05_Recurrent_Networks.ipynb
06_Bidirectional_Networks.ipynb
07_BERT.ipynb
08_Model_Evaluation.ipynb
```

## Development workflow

Use Google Colab for experiments and VS Code / PowerShell for Git. The dependency list is preliminary; record tested versions during development. Do not install all dependencies locally unless needed.

To initialize the repository after extracting this folder, create an empty repository on GitHub (without a README, license or gitignore), open a terminal in this folder and run:

```powershell
git init
git branch -M main
git add .
git commit -m "Initialize NLP project structure and documentation"
git remote add origin https://github.com/YOUR_USERNAME/Yahoo-Answers-Topic-Classification.git
git push -u origin main
```

Replace YOUR_USERNAME with your GitHub username. Subsequent updates:

```powershell
git status
git add .
git commit -m "Describe your changes"
git push
```

Use individual branches and pull requests for team experiments. Share a reproducible dataset revision, seed and split-generation procedure; all models must use the same splits. Fit vocabulary and representations on training data only. Do not commit large datasets or model weights. Preserve notebook outputs and merge the experiment notebooks into one final submission notebook.

## Project status

Phase 1: initial folder structure only. Dataset loading, experiments, and evaluation are not yet implemented.
