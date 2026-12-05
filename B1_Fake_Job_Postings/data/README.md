====================================================================
COMMIT 1 -> CREATE NEW FILE: B1_Fake_Job_Postings/data/README.md
Commit Message: B1: initialize task folder and dataset access instructions
====================================================================
# Dataset Access: EMSCAD Fake Job Postings (Task B1)

- **Source:** Employment Scam Aegean Dataset (EMSCAD) via Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **License:** CC BY-SA 4.0

## How to Load in Python
```python
import kagglehub, glob, os, pandas as pd
path = kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")
df = pd.read_csv(glob.glob(os.path.join(path, "*.csv"))[0])
