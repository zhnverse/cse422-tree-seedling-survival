# Predicting Tree Seedling Survival

CSE422 lab project. We predict whether a tree seedling dies or survives a field experiment, using its species, soil, light, root fungi and tissue chemistry.

## Results

Test set of 314 seedlings; positive class = died.

| Model | Accuracy | F1 | Balanced accuracy | AUC |
|---|---|---|---|---|
| Neural Network | 0.796 | 0.850 | 0.843 | **0.888** |
| Logistic Regression | 0.796 | 0.850 | 0.843 | 0.866 |
| Decision Tree | 0.787 | 0.842 | 0.837 | 0.861 |
| KMeans (unsupervised) | 0.796 | 0.850 | 0.843 | 0.850 |

The Neural Network has the best AUC, but its lead is small and not conclusive. Species explains most of the result: the rule "maple or cherry = died" also reaches 0.796 accuracy.

![ROC curves](figures/roc.png)

## Method

1. Explore the data and remove columns and rows that leak the outcome, including 704 harvested seedlings whose later fate is unknown.
2. Encode categories and split into train, validation and test sets, keeping identical rows together.
3. Scale features using training data only.
4. Train the four models and compare them on the test set.

## Files

- `CSE422_Project.ipynb`: full analysis with outputs
- `Dataset/`: the data
- `Report/`: report in IEEE format (LaTeX and PDF)
- `figures/`: charts produced by the notebook

## Run it

**Computer**

```bash
pip install -r requirements.txt
jupyter notebook CSE422_Project.ipynb
```

**Google Colab:** open the notebook, upload `Dataset/Tree_Sterility_Dataset.csv` in the Files panel, then choose Run all.
