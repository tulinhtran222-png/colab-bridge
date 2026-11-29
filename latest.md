# Latest Colab Cell

- Updated: 2026-11-29T08:05:42.953043+00:00
- Status: OK

## Code

```python
import sys
import io
from IPython import get_ipython

ip = get_ipython()

# Dọn diagnostic hook cũ nếu chạy lại
if "_bridge_capture_hook" in globals():
    try:
        ip.events.unregister("pre_run_cell", _bridge_capture_pre)
        ip.events.unregister("post_run_cell", _bridge_capture_post)
    except Exception:
        pass

_bridge_capture = {}

class TeeStream:
    def __init__(self, original):
        self.original = original
        self.buffer = io.StringIO()

    def write(self, text):
        self.buffer.write(text)
        return self.original.write(text)

    def flush(self):
        self.original.flush()

    def __getattr__(self, name):
        return getattr(self.original, name)

def _bridge_capture_pre():
    _bridge_capture["stdout_original"] = sys.stdout
    _bridge_capture["stderr_original"] = sys.stderr

    _bridge_capture["stdout_tee"] = TeeStream(sys.stdout)
    _bridge_capture["stderr_tee"] = TeeStream(sys.stderr)

    sys.stdout = _bridge_capture["stdout_tee"]
    sys.stderr = _bridge_capture["stderr_tee"]

def _bridge_capture_post(result):
    try:
        stdout_text = _bridge_capture["stdout_tee"].buffer.getvalue()
        stderr_text = _bridge_capture["stderr_tee"].buffer.getvalue()

        sys.stdout = _bridge_capture["stdout_original"]
        sys.stderr = _bridge_capture["stderr_original"]

        report = (
            "# Stream Capture Diagnostic\n\n"
            "## STDOUT\n```\n" + stdout_text + "\n```\n\n"
            "## STDERR\n```\n" + stderr_text + "\n```\n"
        )

        _dual_upload_latest(report)

        print("Capture diagnostic uploaded.")
        print("STDOUT chars:", len(stdout_text))
        print("STDERR chars:", len(stderr_text))

    except Exception as e:
        sys.stdout = _bridge_capture.get("stdout_original", sys.stdout)
        sys.stderr = _bridge_capture.get("stderr_original", sys.stderr)
        print("Capture diagnostic failed:", repr(e))

_bridge_capture_hook = True

ip.events.register("pre_run_cell", _bridge_capture_pre)
ip.events.register("post_run_cell", _bridge_capture_post)

print("Temporary stream capture installed.")
```

## Output

```text
(No output captured)
```
