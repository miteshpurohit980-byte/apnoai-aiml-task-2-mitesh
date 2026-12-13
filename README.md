# ApnoAI Internship — Task 2: Train Your First Model

Executed Jupyter notebook for ApnoAI Task 2 (AI/ML track), December 2026 cohort.

**Notebook:** `ApnoAI_AIML_Task2_Model.ipynb`

## What it does

Trains a Decision Tree classifier on the Iris dataset and walks through the concepts the task asks for:

1. **Load the data** — 150 flowers, 4 measurements, 3 species, 50 of each.
2. **Train/test split** — `test_size=0.2`, stratified, `random_state=42`, so 120 flowers train and 30 are held out.
3. **Train the model** — a `DecisionTreeClassifier` with no depth limit: 100% training accuracy, 93.33% test accuracy.
4. **Experiments** — the same model re-trained at `test_size` 0.1, 0.2, 0.3, 0.4 and 0.5, with train/test accuracy and sample counts side by side.
5. **Confusion matrix** — setosa is never confused; the only two mistakes are versicolor ↔ virginica, one each way, plus the full classification report.
6. **Bonus** — a Random Forest (100 trees) on the same split, scoring 90.00% against the single tree's 93.33%.

## The three insights (also in the notebook)

1. Training accuracy was 100% at every split size, because an unlimited-depth tree can memorise its training data. Only the test score says whether the model learned something useful.
2. Test-set size changes how much the score can be trusted: 86.67% on 15 flowers at `test_size=0.1` versus 95.00% on 60 flowers at `test_size=0.4`. One flower flipping moves a small test set by about 7 points.
3. The confusion matrix shows the model fails only between the two species that overlap in petal size — versicolor and virginica — not randomly across all three.

## Run it

All cells are saved with their outputs. To re-run: open the notebook in Google Colab or Jupyter and run top to bottom. Needs `pandas`, `scikit-learn` and `matplotlib`; `random_state=42` keeps the numbers identical.

Colab link: https://colab.research.google.com/github/miteshpurohit980-byte/apnoai-aiml-task-2-mitesh/blob/main/ApnoAI_AIML_Task2_Model.ipynb
