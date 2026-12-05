====================================================================
COMMIT 1 -> CREATE NEW FILE: A3_Dry_Bean_Varieties/data/README.md
Commit Message: A3: initialize task folder and dataset access README
====================================================================
# Dataset Access: Dry Bean Dataset (Task A3)

- **Source:** UCI Machine Learning Repository (ID 602)
- **URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **License:** CC BY 4.0

## How to Load in Python
```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features
y = dry_bean.data.targets
