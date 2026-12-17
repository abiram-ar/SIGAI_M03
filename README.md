# SIGAI_M03: Steel Plates Fault Classification

Decision Tree and Random Forest on the UCI Steel Plates Faults dataset (1,941 plates, 27 features, 7 defect types). The 7 binary defect columns are merged into one label.

## Approach
- Stratified 60/20/20 train/validation/test split, seed 42. Models and settings are chosen on the validation set only; the test set is used once at the end.
- Compared a Decision Tree and a Random Forest across `max_depth` values and `class_weight="balanced"` for the rare classes.
- Chosen model: Random Forest, `max_depth=12`, `class_weight="balanced"`.

## Results (test set, run once)
Accuracy 0.776, macro-F1 0.787. The weakest class is Pastry (recall 0.53); it is most often confused with Other_Faults. The forest still overfits (train about 0.99 vs validation about 0.77), but test matches validation.

## Run
1. `pip install -r requirements.txt`
2. Put `Faults.NNA` (UCI Steel Plates Faults, not included) in the same folder.
3. Run the notebook top to bottom.

Dataset: https://archive.ics.uci.edu/dataset/198/steel+plates+faults