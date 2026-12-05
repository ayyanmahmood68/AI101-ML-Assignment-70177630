====================================================================
COMMIT 1 -> CREATE NEW FILE: B2_Online_News_Popularity/data/README.md
Commit Message: B2: initialize task folder and dataset access instructions
====================================================================
# Dataset Access: Online News Popularity (Task B2)

- **Source:** UCI Machine Learning Repository (ID 332)
- **URL:** https://archive.ics.uci.edu/dataset/332/online+news+popularity
- **License:** CC BY 4.0

## How to Load in Python
```python
from ucimlrepo import fetch_ucirepo
news = fetch_ucirepo(id=332)
X = news.data.features
y = news.data.targets
