====================================================================
COMMIT 1 -> CREATE NEW FILE
Exact File Name Box Mein Likhein: C3_20Newsgroups_Topic_Classification/data/README.md
Commit Message: C3: initialize task folder and dataset access instructions
====================================================================
# Dataset Access: 20 Newsgroups (Task C3)

- **Source:** Hugging Face (`SetFit/20_newsgroups`) / Scikit-Learn (`sklearn.datasets.fetch_20newsgroups`)
- **Original Archive:** http://qwone.com/~jason/20Newsgroups/
- **Leakage Control:** Metadata-stripped corpus (`headers`, `footers`, and `quotes` removed)

## How to Load in Python
```python
from datasets import load_dataset
ds = load_dataset("SetFit/20_newsgroups")
