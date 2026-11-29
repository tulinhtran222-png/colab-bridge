# Latest Colab Cell

- Updated: 2026-11-29T08:06:20.978656+00:00
- Status: OK

## Code

```python
from IPython import get_ipython
import sys

ip = get_ipython()

# Gỡ diagnostic hooks
try:
    ip.events.unregister("pre_run_cell", _bridge_capture_pre)
except Exception:
    pass

try:
    ip.events.unregister("post_run_cell", _bridge_capture_post)
except Exception:
    pass

# Khôi phục stdout/stderr nếu chúng còn đang bị interceptor giữ
if "_bridge_capture" in globals():
    if "stdout_original" in _bridge_capture:
        sys.stdout = _bridge_capture["stdout_original"]

    if "stderr_original" in _bridge_capture:
        sys.stderr = _bridge_capture["stderr_original"]

print("Diagnostic interceptor removed.")
print("stdout:", type(sys.stdout))
print("stderr:", type(sys.stderr))
print("post_run_cell hooks:")

for hook in ip.events.callbacks.get("post_run_cell", []):
    print(hook)
```

## Output

```text
(No output captured)
```
