# Colab Latest Batch
- Captured cells: 5
- First execution: 18
- Last execution: 22
- Output characters: 423

## Cell — Execution 18

### Code
```python

import sys
import io
import json
import traceback
from google.colab import _message

# =========================================
# 1. TEE: vừa hiển thị output, vừa lưu lại
# =========================================
class BridgeTee:
    def __init__(self, original, buffer):
        self.original = original
        self.buffer = buffer

    def write(self, data):
        self.buffer.write(data)
        return self.original.write(data)

    def flush(self):
        self.buffer.flush()
        return self.original.flush()

    def __getattr__(self, name):
        return getattr(self.original, name)


_bridge_capture = None

def bridge_pre_capture(info):
    global _bridge_capture

    stdout_buffer = io.StringIO()
    stderr_buffer = io.StringIO()

    original_stdout = sys.stdout
    original_stderr = sys.stderr

    _bridge_capture = {
        "raw_cell": info.raw_cell,
        "stdout": stdout_buffer,
        "stderr": stderr_buffer,
        "original_stdout": original_stdout,
        "original_stderr": original_stderr,
    }

    sys.stdout = BridgeTee(original_stdout, stdout_buffer)
    sys.stderr = BridgeTee(original_stderr, stderr_buffer)


# =========================================
# 2. POST: lấy đúng cell vừa thực thi
# =========================================
def bridge_auto_sync_v2(result):
    global _bridge_capture

    capture = _bridge_capture
    _bridge_capture = None

    if capture is None:
        print("[BRIDGE] Missing capture.")
        return

    # Khôi phục stream trước khi upload
    sys.stdout = capture["original_stdout"]
    sys.stderr = capture["original_stderr"]

    try:
        raw_cell = capture["raw_cell"]

        stdout_text = capture["stdout"].getvalue()
        stderr_text = capture["stderr"].getvalue()

        outputs = []

        if stdout_text:
            outputs.append({
                "output_type": "stream",
                "name": "stdout",
                "text": stdout_text.splitlines(keepends=True)
            })

        if stderr_text:
            outputs.append({
                "output_type": "stream",
                "name": "stderr",
                "text": stderr_text.splitlines(keepends=True)
            })

        error = result.error_before_exec or result.error_in_exec

        if error is not None:
            outputs.append({
                "output_type": "error",
                "ename": type(error).__name__,
                "evalue": str(error),
                "traceback": traceback.format_exception(
                    type(error), error, error.__traceback__
                )
            })

        # Lấy notebook snapshot
        nb = _message.blocking_request(
            "get_ipynb", timeout_sec=20
        )["ipynb"]

        # Xác định execution count bằng history
        history = get_ipython().history_manager.input_hist_raw
        execution = next(
            (i for i in range(len(history) - 1, 0, -1)
             if history[i] == raw_cell),
            get_ipython().execution_count - 1
        )

        # Tìm cell tương ứng trong snapshot
        target = None
        for cell in nb.get("cells", []):
            source = cell.get("source", "")
            if isinstance(source, list):
                source = "".join(source)

            if source == raw_cell:
                target = cell
                break

        # Nếu snapshot chưa có cell, tự bổ sung
        if target is None:
            target = {
                "cell_type": "code",
                "metadata": {},
                "source": raw_cell.splitlines(keepends=True),
                "execution_count": execution,
                "outputs": []
            }
            nb.setdefault("cells", []).append(target)

        target["execution_count"] = execution
        target["outputs"] = outputs

        # Tạo latest.md từ snapshot đã được vá
        latest = bridge_build_latest(nb)

        notebook_json = json.dumps(
            nb, ensure_ascii=False, indent=2
        )

        # Upload cả hai file
        bridge_upload("latest.md", latest)
        bridge_upload("current_notebook.ipynb", notebook_json)

        print(
            f"[BRIDGE V2] OK | Execution: {execution} "
            f"| Captured output: {len(stdout_text) + len(stderr_text)} chars"
        )

    except Exception:
        print("[BRIDGE V2 ERROR]")
        traceback.print_exc()


# =========================================
# 3. Gỡ hook cũ và đăng ký hook mới
# =========================================
ip = get_ipython()

try:
    ip.events.unregister("post_run_cell", bridge_auto_sync)
except (ValueError, NameError):
    pass

try:
    ip.events.unregister("post_run_cell", bridge_auto_sync_v2)
except ValueError:
    pass

try:
    ip.events.unregister("pre_run_cell", bridge_pre_capture)
except ValueError:
    pass

ip.events.register("pre_run_cell", bridge_pre_capture)
ip.events.register("post_run_cell", bridge_auto_sync_v2)

print("BRIDGE V2 ENABLED")

```

### Output
```text
BRIDGE V2 ENABLED
[BRIDGE] Missing capture.

```

## Cell — Execution 19

### Code
```python
BRIDGE_V2_TEST = 20261129

print("V2 CAPTURE TEST")
print("Value:", BRIDGE_V2_TEST)
```

### Output
```text
V2 CAPTURE TEST
Value: 20261129
[BRIDGE V2] OK | Execution: 19 | Captured output: 32 chars

```

## Cell — Execution 20

### Code
```python
import sys
from IPython.display import display, HTML

print("STDOUT_TEST_123")
sys.stderr.write("STDERR_TEST_456\n")

display(HTML(
    "<div style='padding:12px;background:#dff5e1;color:#14532d'>"
    "<b>RICH_DISPLAY_TEST_789</b>"
    "</div>"
))

42 * 2
```

### Output
```text
STDOUT_TEST_123

STDERR_TEST_456

<IPython.core.display.HTML object>
[Rich output: text/html]
84
[BRIDGE V2] OK | Execution: 20 | Captured output: 32 chars

```

## Cell — Execution 21

### Code
```python

import sys
import io
import json
import copy
import traceback
from google.colab import _message

# =========================================
# 1. CAPTURE STREAM + DISPLAY EVENTS
# =========================================

_bridge_capture = None


class BridgeTee:
    def __init__(self, original, capture, name):
        self.original = original
        self.capture = capture
        self.name = name

    def write(self, data):
        if data:
            self.capture["events"].append({
                "kind": "stream",
                "name": self.name,
                "text": str(data)
            })
        return self.original.write(data)

    def flush(self):
        return self.original.flush()

    def __getattr__(self, name):
        return getattr(self.original, name)


def bridge_pre_capture(info):
    global _bridge_capture

    ip = get_ipython()

    capture = {
        "raw_cell": info.raw_cell,
        "events": [],
        "original_stdout": sys.stdout,
        "original_stderr": sys.stderr,
        "original_publish": ip.display_pub.publish,
    }

    # Intercept display_data
    original_publish = capture["original_publish"]

    def captured_publish(data, metadata=None, *args, **kwargs):
        capture["events"].append({
            "kind": "display_data",
            "data": copy.deepcopy(data),
            "metadata": copy.deepcopy(metadata or {}),
            "transient": copy.deepcopy(kwargs.get("transient", {}))
        })

        return original_publish(
            data, metadata, *args, **kwargs
        )

    ip.display_pub.publish = captured_publish

    _bridge_capture = capture

    sys.stdout = BridgeTee(
        capture["original_stdout"], capture, "stdout"
    )
    sys.stderr = BridgeTee(
        capture["original_stderr"], capture, "stderr"
    )


# =========================================
# 2. BUILD NOTEBOOK OUTPUTS
# =========================================

def bridge_auto_sync_v21(result):
    global _bridge_capture

    capture = _bridge_capture
    _bridge_capture = None

    if capture is None:
        print("[BRIDGE] Missing capture.")
        return

    ip = get_ipython()

    # Restore original streams and publisher
    sys.stdout = capture["original_stdout"]
    sys.stderr = capture["original_stderr"]
    ip.display_pub.publish = capture["original_publish"]

    try:
        raw_cell = capture["raw_cell"]
        outputs = []

        # Preserve event order and merge adjacent streams
        for event in capture["events"]:
            if event["kind"] == "stream":
                name = event["name"]

                if (
                    outputs
                    and outputs[-1].get("output_type") == "stream"
                    and outputs[-1].get("name") == name
                ):
                    outputs[-1]["text"].append(event["text"])
                else:
                    outputs.append({
                        "output_type": "stream",
                        "name": name,
                        "text": [event["text"]]
                    })

            elif event["kind"] == "display_data":
                item = {
                    "output_type": "display_data",
                    "data": event["data"],
                    "metadata": event["metadata"]
                }

                if event["transient"]:
                    item["transient"] = event["transient"]

                outputs.append(item)

        # Capture final expression result
        error = result.error_before_exec or result.error_in_exec

        if error is None and result.result is not None:
            data, metadata = ip.display_formatter.format(
                result.result
            )

            if data:
                outputs.append({
                    "output_type": "execute_result",
                    "execution_count": result.execution_count,
                    "data": data,
                    "metadata": metadata or {}
                })

        # Capture execution errors
        if error is not None:
            outputs.append({
                "output_type": "error",
                "ename": type(error).__name__,
                "evalue": str(error),
                "traceback": traceback.format_exception(
                    type(error), error, error.__traceback__
                )
            })

        # Get notebook snapshot
        nb = _message.blocking_request(
            "get_ipynb", timeout_sec=20
        )["ipynb"]

        # Use IPython execution count
        execution = result.execution_count

        if execution is None:
            execution = ip.execution_count - 1

        # Find matching cell
        target = None

        for cell in nb.get("cells", []):
            source = cell.get("source", "")

            if isinstance(source, list):
                source = "".join(source)

            if source == raw_cell:
                if cell.get("execution_count") == execution:
                    target = cell
                    break

        # Add cell if snapshot has not caught up
        if target is None:
            target = {
                "cell_type": "code",
                "metadata": {},
                "source": raw_cell.splitlines(keepends=True),
                "execution_count": execution,
                "outputs": []
            }
            nb.setdefault("cells", []).append(target)

        target["execution_count"] = execution
        target["outputs"] = outputs

        # Build and upload
        latest = bridge_build_latest(nb)

        notebook_json = json.dumps(
            nb, ensure_ascii=False, indent=2
        )

        bridge_upload("latest.md", latest)
        bridge_upload("current_notebook.ipynb", notebook_json)

        print(
            f"[BRIDGE V2.1] OK | Execution: {execution} "
            f"| Outputs: {len(outputs)} "
            f"| Display events: "
            f"{sum(1 for x in outputs if x['output_type'] == 'display_data')} "
            f"| Execute result: "
            f"{sum(1 for x in outputs if x['output_type'] == 'execute_result')}"
        )

    except Exception:
        print("[BRIDGE V2.1 ERROR]")
        traceback.print_exc()

    finally:
        # Ensure hooks do not leave streams redirected
        sys.stdout = capture["original_stdout"]
        sys.stderr = capture["original_stderr"]
        ip.display_pub.publish = capture["original_publish"]


# =========================================
# 3. REPLACE OLD HOOKS
# =========================================

ip = get_ipython()

for event, callback in [
    ("pre_run_cell", bridge_pre_capture),
    ("post_run_cell", bridge_auto_sync_v2),
    ("post_run_cell", bridge_auto_sync_v21),
]:
    try:
        ip.events.unregister(event, callback)
    except (ValueError, NameError):
        pass

# Remove old V2 pre-hook before installing new one
try:
    ip.events.unregister("pre_run_cell", bridge_pre_capture)
except ValueError:
    pass

ip.events.register("pre_run_cell", bridge_pre_capture)
ip.events.register("post_run_cell", bridge_auto_sync_v21)

print("BRIDGE V2.1 ENABLED")

```

### Output
```text
BRIDGE V2.1 ENABLED
[BRIDGE] Missing capture.

```

## Cell — Execution 22

### Code
```python
import sys
from IPython.display import display, HTML

print("STDOUT_V21")
sys.stderr.write("STDERR_V21\n")

display(HTML(
    "<h2>RICH_DISPLAY_V21</h2>"
))

42 * 2
```

### Output
```text
STDOUT_V21

STDERR_V21

<IPython.core.display.HTML object>
[Rich output: text/html]
84
```
