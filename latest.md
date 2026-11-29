# Latest Colab Cell

- Updated UTC: 2026-11-29T08:17:55.467027+00:00
- Execution count: 32
- Status: SUCCESS
- Snapshot cells: 29

## Code

```python
from google.colab import _message

nb = _message.blocking_request("get_ipynb", timeout_sec=15)["ipynb"]

print("Cell count:", len(nb["cells"]))

for c in nb["cells"][-3:]:
    print("Execution:", c.get("execution_count"))
    print("Source:", "".join(c.get("source", []))[:100])
    print("Outputs:", c.get("outputs", []))
```

## Output

```text
(No output captured)
```
