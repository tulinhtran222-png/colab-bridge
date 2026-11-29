# Colab Latest Batch
- Captured cells: 5
- First execution: 16
- Last execution: 20
- Output characters: 387

## Cell — Execution 16

### Code
```python

def bridge_build_latest(nb):
    MAX_CELLS = 5
    MAX_OUTPUT_PER_CELL = 3000
    MAX_TOTAL_OUTPUT = 10000

    cells = nb.get("cells", [])

    executed = [
        c for c in cells
        if c.get("cell_type") == "code"
        and c.get("execution_count") is not None
    ]

    executed.sort(key=lambda c: c["execution_count"])
    batch = executed[-MAX_CELLS:]

    def to_text(v):
        if isinstance(v, str):
            return v
        if isinstance(v, list):
            return "".join(str(x) for x in v)
        return str(v)

    def extract_output(o):
        kind = o.get("output_type", "")

        if kind == "stream":
            return to_text(o.get("text", ""))

        if kind == "error":
            return "\n".join(o.get("traceback", [])) or (
                f"{o.get('ename', 'Error')}: {o.get('evalue', '')}"
            )

        if kind in ("display_data", "execute_result"):
            data = o.get("data", {})
            parts = []

            if "text/plain" in data:
                parts.append(to_text(data["text/plain"]))

            for mime in data:
                if mime.startswith("image/"):
                    parts.append(f"[Image: {mime}]")
                elif mime in ("text/html", "application/javascript"):
                    parts.append(f"[Rich output: {mime}]")

            return "\n".join(parts)

        return f"[Output type: {kind}]"

    sections = []
    total_output = 0

    for cell in batch:
        execution = cell.get("execution_count")
        source = to_text(cell.get("source", ""))

        outputs = [
            extract_output(o)
            for o in cell.get("outputs", [])
        ]

        output_text = "\n".join(outputs)
        output_text = output_text[:MAX_OUTPUT_PER_CELL]

        remaining = MAX_TOTAL_OUTPUT - total_output

        if remaining <= 0:
            output_text = "[Total output limit reached]"
        elif len(output_text) > remaining:
            output_text = output_text[:remaining] + "\n[Truncated]"

        total_output += len(output_text)

        sections.append(
            f"## Cell — Execution {execution}\n\n"
            f"### Code\n```python\n{source}\n```\n\n"
            f"### Output\n```text\n{output_text or '(No output)'}\n```\n"
        )

    return "\n".join([
        "# Colab Latest Batch",
        f"- Captured cells: {len(batch)}",
        f"- First execution: {batch[0]['execution_count'] if batch else 'N/A'}",
        f"- Last execution: {batch[-1]['execution_count'] if batch else 'N/A'}",
        f"- Output characters: {total_output}",
        "",
        "\n".join(sections)
    ])

print("Extractor updated: last 5 cells only.")

```

### Output
```text
Extractor updated: last 5 cells only.

[COLAB BRIDGE AUTO-SYNC] OK | Cells: 11 | GitHub commits: 6710b368080d, 47a552aee7ec

```

## Cell — Execution 17

### Code
```python
print("changed?")
```

### Output
```text
changed?

[COLAB BRIDGE AUTO-SYNC] OK | Cells: 12 | GitHub commits: 4206aad66853, d7a21f871231

```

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

```
