# DS4002_CS3 - SMS Spam Classification

## Before You Begin: How to Use This README

This README is your guide for understanding the project, navigating the repository, and reproducing the full SMS spam classification pipeline. Please read through it carefully before running any scripts.

## Quick Start (Read This First)

To reproduce the full SMS spam classification workflow, run the notebooks in this exact order:

1. 01_exploratory_data_clean.ipynb

2. 02_data_clean.ipynb

3. 03_splitting_dataset.ipynb

4. 04_train.ipynb

5. 05_eval_tests.ipynb

All datasets, cleaned files, model artifacts, and evaluation outputs will be created automatically in the appropriate folders as you run each notebook.

If you need more help, refer to the rest of this README, which includes the complete project structure, detailed reproduction steps, and troubleshooting tips.

## Understanding the Repository
### To get started:
1. Look at the Folder Structure section
This shows you exactly where each file lives in the repository. Understanding what data, scripts, and outputs exist will help you follow the workflow smoothly.

2. Review the Reproducing the Results section
This outlines the exact order to run the notebooks, what each notebook does, and what outputs you should expect at every step. If your results differ from what is described, you may have found an issue to troubleshoot.

3. Check the Troubleshooting Notes
The notes at the end highlight common pitfalls such as incorrect stratification, oversampling mistakes, path issues, or mismatched dependencies. If something goes wrong, this section will help you resolve it.

By reading these sections first, you will understand how the project is organized, what each component does, and how to replicate the final model performance with confidence.

## Project Background
### Motivation and Context

SMS spam is one of the most common ways attackers try to trick people into giving away personal information or clicking harmful links. Students often receive texts claiming there is a package waiting, a bank problem, a prize to claim, or an account that is about to be locked. These messages can look real, which makes it hard to quickly tell the difference between a normal notification and a phishing attempt.

Machine learning can help by automatically spotting patterns in harmful messages. If we turn the text of each message into numbers and train a model on those patterns, it can learn to recognize which messages look like spam. In this project, we test whether using TF-IDF to represent text, combined with a logistic regression classifier, can accurately classify SMS messages and perform better than simpler baseline models.

### Hypothesis

A logistic regression model trained on TF-IDF features will achieve high accuracy and outperform a Naive Bayes baseline on the SMS Spam Collection dataset.

### Research Question

To what extent can a TF-IDF based logistic regression model correctly classify SMS messages as spam or legitimate compared to baseline classification models?

## Software Requirements
### Languages and Tools
* Python 3.11
* Jupyter Notebook for exploration, preprocessing, modeling, and evaluation

### Key Packages Used
* pandas: data loading and cleaning
* scikit-learn: TF-IDF, train-test split, model training and evaluation
* imbalanced-learn: RandomOverSampler for handling class imbalance
* matplotlib / seaborn: visualizations and diagnostics
* joblib: saving and loading trained pipelines

### Environment
* Development performed on Jupyter Notebook (macOS).
* The pipeline runs on macOS, Windows, or Linux with dependencies installed.

### Dependencies
* All required packages can be installed with:
```bash
pip install -r requirements.txt
```

## Folder Structure
```bash
DS-4002-CS3
├── Supplemental Materials
│   └── ARTICLES
│       ├── Logistic Regression in Machine Learning.pdf
│       ├── Safeguarding Your Digital World.pdf
│       └── Understanding TF-IDF.pdf
│
├── DATA
│   ├── clean
│   │   └── sms_clean.csv                   # Cleaned dataset (duplicates removed)
│   │
│   ├── original_dataset
│   │   └── SMSSpamCollection               # Raw UCI SMS Spam dataset
│   │
│   ├── original_dataset_csv
│   │   └── SMSSpamCollection.csv           # Converted CSV with labels
│   │
│   └── splits
│       ├── train.csv                       # Training split (stratified)
│       ├── val.csv                         # Validation split
│       └── test.csv                        # Test split (held-out evaluation)
│
├── OUTPUT
│   ├── 01_Exploratory_Plots                # Data understanding visuals
│   │   ├── Class_Distribution.png
│   │   ├── Duplicates_By_Category.png
│   │   ├── Message_Length_Distribution.png
│   │   └── Missing_Values.png
│   │
│   ├── 04_Training_Results                 # Model training outputs
│   │   ├── logreg.joblib                   # Saved trained TF-IDF + Logistic Regression pipeline
│   │   └── train_report.json               # Training metrics (F1, precision, recall)
│   │
│   └── 05_Test_Eval                        # Final evaluation results
│       ├── confusion_matrix.png
│       └── test_report.json
│
├── SCRIPTS                                 # Run these in order
│   ├── 01_exploratory_data_clean.ipynb     # Initial EDA and duplicate analysis
│   ├── 02_data_clean.ipynb                 # Text normalization and cleaning
│   ├── 03_splitting_dataset.ipynb          # Train-val-test split creation
│   ├── 04_train.ipynb                      # Logistic Regression training with TF-IDF + oversampling
│   └── 05_eval_tests.ipynb                 # Final model evaluation
│
├── requirements.txt                        # Python dependencies
├── Case Study Rubric.pdf                   # Rubric for Case Study
├── Hook Document.pdf                       # One-page Hook Document
├── LICENSE
└── README.md                               # Overview and instructions

```

## Reproducing the Results

### Data locations (already in the repo)
- `../DATA/original_dataset/SMSSpamCollection` → raw text  
- `../DATA/original_dataset_csv/SMSSpamCollection.csv` → raw CSV  
- `../DATA/clean/sms_clean.csv` → cleaned dataset  
- `../DATA/splits/train.csv, val.csv, test.csv` → test/train/validation training data splits 

> All scripts expect columns: **Label, SMS_Message**

---

### Reproduction steps (run in this order)

**1. 01_exploratory_data_clean.ipynb**  
- Quick EDA (class balance, duplicates, length distribution, missing values).  
- Outputs → `../OUTPUT/01_Exploratory_Plots/*.png`  
- Not required for later steps, but documents data characteristics.  

**2. 02_data_clean.ipynb**  
- Cleans and normalizes dataset: lowercases labels, trims whitespace, normalizes quotes, removes duplicates.  
- Output → `../DATA/clean/sms_clean.csv`  
- Prints: row count, null counts, class distribution.  

**3. 03_splitting_dataset.ipynb**  
- Splits clean dataset into Train/Validation/Test (70/15/15) with stratification.  
- Uses `random_state=42` for reproducibility.  
- Outputs → `../DATA/splits/train.csv`, `../DATA/splits/val.csv`, `../DATA/splits/test.csv`  
- Prints: number of rows and spam ratio per split.  

**4. 04_train.ipynb**  
- Trains Logistic Regression classifier with TF-IDF → RandomOverSampler → LogisticRegression.  
- Uses GridSearchCV (5-fold, f1 score on spam).  
- Outputs →  
  - `../OUTPUT/04_Training_Results/logreg.joblib`  
  - `../OUTPUT/04_Training_Results/train_report.json`  

**5. 05_eval_tests.ipynb**  
- Final evaluation on held-out test set.  
- Loads trained pipeline and computes metrics + confusion matrix.  
- Outputs →  
  - `../OUTPUT/05_Test_Eval/test_report.json`  
  - `../OUTPUT/05_Test_Eval/confusion_matrix.png`  

---

### How to verify
- Compare `../OUTPUT/04_Training_Results/train_report.json` and `../OUTPUT/05_Test_Eval/test_report.json`.  
- Validation and test metrics should be very close.  
- Large differences suggest mistakes (e.g., missing stratification or oversampling outside training).  

---

### Clean run (optional)
- Delete `../DATA/clean/`, `../DATA/splits/`, and `../OUTPUT/`.  
- Re-run Steps **2 → 5** in order.  

---

### Important notes
- `random_state=42` used throughout (splits, oversampling, Logistic Regression).  
- Oversampling applies **only** to training data.  
- Validation/test remain untouched to avoid leakage.  
- Results assume the package versions pinned in `requirements.txt`.  


## Troubleshooting Tips

If anything goes wrong while running the notebooks, here are common issues and how to fix them.
---

### FileNotFoundError (most common)

This usually happens when a notebook cannot locate a dataset.

#### How to fix:
* Confirm that the file exists in the folder shown in the error message.
* Check that the filename matches exactly. Dataset files must be:
    * ../DATA/original_dataset/SMSSpamCollection
    * ../DATA/original_dataset_csv/SMSSpamCollection.csv
    * ../DATA/clean/sms_clean.csv
    * ../DATA/splits/train.csv, val.csv, test.csv

If your file paths are different, update the path strings inside the notebook cells.

Tip: Paths are relative to the repository root. Make sure you launch Jupyter from the top-level folder.
---

### Environment or dependency issues

If imports fail or versions behave differently:

#### Fix:

Run:

```bash
pip install -r requirements.txt
```

Restart the Jupyter kernel and re-run all cells.

If that does not work, run pip install for all the requirements at the top of each file in the SCRIPTS folder.

---

### Columns not found (KeyError)
Your scripts expect two columns named:
Label and SMS_Message

#### Fix:
Open the CSV file and confirm column names.

If they differ (for example, lowercase names), rename them manually or adjust the code in 02_data_clean.ipynb.

---

### Stratification Errors in Splitting Notebook

If you see an error like:

ValueError: The least populated class has only 1 member

#### Fix:

Confirm that the cleaned dataset (sms_clean.csv) has at least one spam and one ham message.

If you accidentally cleaned away too many rows, re-run the cleaning notebook without modifying filters.

---

### Oversampling error (RandomOverSampler)

If oversampling is incorrectly applied to validation or test sets, you may see mismatched shapes.

#### Fix:

Ensure only the training set is oversampled.
Inside 04_train.ipynb, oversampling must occur after splitting and before fitting the model.

---

### Unexpectedly low test performance

If the test F1 score is far below the training F1 score:

Possible causes:

Oversampling applied to validation/test sets

Data leakage (you vectorized the full dataset before splitting)

Missing stratification during splitting

#### Fix:

Re-run notebooks in the correct order

Confirm that TF-IDF vectorization happens inside the model pipeline

---

### Confusion matrix mismatch (wrong orientation)

If confusion matrix labels look reversed:

#### Fix:

Ensure labels=['ham','spam'] or whatever mapping you use is consistent between training and evaluation.

---

### Notebook ran out of order

If outputs look wrong or variables disappear:

#### Fix:

Restart kernel

Run the entire notebook top to bottom without skipping cells

Follow the correct sequence in the README:

1. 01 exploratory
2. 02 clean
3. 03 split
4. 04 train
5. 05 test

---

### Jupyter cannot find modules like imblearn

Install missing packages:
```bash
pip install imbalanced-learn
```
---

### Saved model cannot be loaded

If loading logreg.joblib fails:

#### Fix:

Delete the file inside ../OUTPUT/04_Training_Results

Re-run 04_train.ipynb to regenerate a compatible version using your current environment.

## References
[1] M. Mishra, “NLP-Text-Classification — Binary Classification using TF-IDF,” ReadyTensor.ai. Accessed: Dec. 7, 2025. [Online]. Available: https://app.readytensor.ai/publications/nlp-text-classification-binary-classification-using-tf-idf-rrtjoVv5MGXh

[2] “Safeguarding Your Digital World: Cybersecurity and the Battle Against Spam Text Messages,” UtahTrooper.com. Accessed: Dec. 7, 2025. [Online]. Available: https://www.utahtrooper.com/safeguarding-your-digital-world-cybersecurity-and-the-battle-against-spam-text-messages/

[3] C. Ellis and R. Brandl, “Spam Statistics 2025: New Data on Junk Email, AI Scams & Phishing,” EmailToolTester, Oct. 16, 2024. [Online]. Available: https://www.emailtooltester.com/en/blog/spam-statistics/ [Accessed: Sept. 12, 2025].

[4] T. Almeida and J. M. Hidalgo, “SMS Spam Collection [Dataset],” UCI Machine Learning Repository. [Online]. Available: https://archive.ics.uci.edu/dataset/228/sms+spam+collection [Accessed: Sept. 12, 2025].

[5] V. Metsis, I. Androutsopoulos, and G. Paliouras, “Spam Filtering with Naive Bayes – Which Naive Bayes?” in Proc. CEAS 2006 – The Third Conf. on Email and Anti-Spam, Mountain View, CA, USA, Jul. 27-28, 2006. [Online]. Available: https://www.researchgate.net/publication/221650814_Spam_Filtering_with_Naive_Bayes_-_Which_Naive_Bayes [Accessed: Sept. 12, 2025].

[6] M. F. Johari, K. L. Chiew, A. R. Hosen, K. S. C. Yong, A. Shahid Khan, I. A. Abbasi, et al., “Key insights into recommended SMS spam detection datasets,” Scientific Reports, vol. 15, Art. no. 8162, Mar. 2025. [Online]. Available: https://www.nature.com/articles/s41598-025-92223-1 [Accessed: Sept. 12, 2025].

[7] “Logistic Regression in Machine Learning,” GeeksforGeeks. [Online]. Available: https://www.geeksforgeeks.org/machine-learning/understanding-logistic-regression/ [Accessed: Sept. 12, 2025].