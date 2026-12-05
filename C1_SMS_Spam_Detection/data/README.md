====================================================================
COMMIT 1 -> CREATE NEW FILE
Exact File Name Box Mein Likhein: C1_SMS_Spam_Detection/data/README.md
Commit Message: C1: initialize task folder and dataset access instructions
====================================================================
# Dataset Access: SMS Spam Collection (Task C1)

- **Source:** UCI Machine Learning Repository (ID 228)
- **URL:** https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- **License:** CC BY 4.0

## How to Load in Python
```python
import urllib.request, zipfile, io, pandas as pd
url = "[https://archive.ics.uci.edu/static/public/228/sms+spam+collection.zip](https://archive.ics.uci.edu/static/public/228/sms+spam+collection.zip)"
with zipfile.ZipFile(io.BytesIO(urllib.request.urlopen(url).read())) as zf:
    with zf.open("SMSSpamCollection") as f:
        df = pd.read_csv(f, sep="\t", header=None, names=["label", "text"])
