# Latest Colab Cell

- Updated: 2026-11-29T08:04:24.960966+00:00
- Status: OK

## Code

```python
import sys
import io
import json
from IPython import get_ipython

ip = get_ipython()

print("=== IPYTHON STATUS ===")
print("IPython:", type(ip))
print("stdout:", type(sys.stdout))
print("stderr:", type(sys.stderr))

print("\n=== HOOK STATUS ===")
hooks = ip.events.callbacks.get("post_run_cell", [])

for i, hook in enumerate(hooks):
    print(f"Hook {i}: {hook}")

print("\n=== TEST STDOUT ===")
print("STDOUT_TEST_2911")

print("\n=== TEST STDERR ===")
print("STDERR_TEST_2911", file=sys.stderr)

print("\n=== TEST DISPLAY RESULT ===")
"DISPLAY_TEST_2911"

print("\n=== TEST OBJECT ===")
def diagnostic_function():
    return "FUNCTION_TEST_2911"

diagnostic_function()
```

## Output

```text
(No output captured)
```
