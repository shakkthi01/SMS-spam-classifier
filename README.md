# SMS Spam Classifier

A logistic regression spam filter, built as a learning project to practice
text classification and honest evaluation on an imbalanced dataset.

## Dataset

**SMS Spam Collection** 
Almeida, T. & Hidalgo, J. (2011). SMS Spam Collection [Dataset]. 
UCI Machine Learning Repository. https://doi.org/10.24432/C5CC84.

It contains 5,572 English SMS messages labeled `ham` (legitimate) or `spam`.
The file has two tab-separated columns: the label and the message text.

**How to get it**

1. Download the dataset from the UCI link above and unzip it.
2. Put the file named `SMSSpamCollection` in the same folder as the notebook.
3. Open the notebook from that folder and run all cells.

The dataset belongs to its authors and is not modified here. Please see the
UCI page for its terms of use.

## Method

1. **Cleaning:** removed 403 exact duplicate messages (5,572 to 5,169 rows).
   The dataset is imbalanced: 4,516 ham and 653 spam (12.6% spam).
2. **Split before processing:** 80/20 train/test split, stratified by label,
   `random_state=42` (4,135 train / 1,034 test). Both sets have about 12.6% spam.
   A check confirms that no message appears in both sets.
3. **Features:** bag of words with `CountVectorizer`. The vocabulary
   (7,680 words) is learned from the training set only.
4. **Model:** `LogisticRegression(max_iter=1000)` from scikit-learn.

## Results

Evaluated on the held-out test set (903 ham, 131 spam):

| Class | Precision | Recall |  F1  |
|-------|-----------|--------|------|
| ham   |   0.98    |  1.00  | 0.99 |
| spam  |   0.97    |  0.85  | 0.90 |

Macro-F1: **0.94**. Accuracy: 0.98.

Since about 87% of the messages are ham, accuracy alone looks better than the
filter really is, so the spam precision and recall are the numbers to read.

- Of 115 messages flagged as spam, 111 really were spam (precision 0.97).
- Of 131 real spam messages, 111 were caught and 20 slipped through (recall 0.85).
- Only 4 real messages were wrongly flagged as spam.


## Limitations

- The test set has only 131 spam messages, so each one moves recall by about
  0.8 percentage points. Results from a single split are noisy.
- Bag of words ignores word order and context.
- Only exact duplicates were removed. Near-duplicates such as "Ok." and
  "Ok..." are still in the data.
- Short repeated replies were removed as duplicates, which makes the task
  slightly harder than real message traffic.


## Credit

Dataset: Almeida, T.A., Gómez Hidalgo, J.M., Yamakami, A. (2011).
*Contributions to the study of SMS spam filtering: new collection and results.*
Proceedings of the 2011 ACM Symposium on Document Engineering (DocEng'11).
