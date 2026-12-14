# Amazon recommendation model

## Check the Notion connection

Install `notion-client` and set `NOTION_TOKEN` in your local environment. Keep the token out of source control.

```python
import os
from notion_client import Client

notion = Client(auth=os.environ["NOTION_TOKEN"])
notion.users.list()
print("Notion connection successful")
```
