# Colab Latest Delta
- Changed cells: 25
- Previous notebook cells: 24
- Current notebook cells: 25
- Output characters: 966
- Capture method: Notebook snapshot diff

## Cell — Execution None (Notebook index: 0)

### Code
```python
from google.colab import _message
import json

response = _message.blocking_request(
    "get_ipynb",
    timeout_sec=20
)

nb = response["ipynb"]

print("Notebook type:", type(nb))
print("Number of cells:", len(nb["cells"]))

executed = [
    c for c in nb["cells"]
    if c.get("execution_count") is not None
]

with_output = [
    c for c in nb["cells"]
    if c.get("outputs")
]

print("Executed cells:", len(executed))
print("Cells with outputs:", len(with_output))

last = executed[-1]

print("\n=== LAST EXECUTED CELL ===")
print("Execution count:", last.get("execution_count"))
print("Code:")
print("".join(last.get("source", [])))

print("\nOutput:")
for o in last.get("outputs", []):
    if "text" in o:
        print("".join(o["text"]))
    elif "data" in o:
        for mime, data in o["data"].items():
            if mime == "text/plain":
                print(data)
```

### Output
```text
[stdout]
Notebook type: <class 'dict'>
Number of cells: 25
Executed cells: 0
Cells with outputs: 0


[ERROR: IndexError]
list index out of range

[0;31m---------------------------------------------------------------------------[0m[0;31mIndexError[0m                                Traceback (most recent call last)[0;32m/tmp/ipykernel_19013/281214750.py[0m in [0;36m<cell line: 0>[0;34m()[0m
[1;32m     25[0m [0mprint[0m[0;34m([0m[0;34m"Cells with outputs:"[0m[0;34m,[0m [0mlen[0m[0;34m([0m[0mwith_output[0m[0;34m)[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m
[1;32m     26[0m [0;34m[0m[0m
[0;32m---> 27[0;31m [0mlast[0m [0;34m=[0m [0mexecuted[0m[0;34m[[0m[0;34m-[0m[0;36m1[0m[0;34m][0m[0;34m[0m[0;34m[0m[0m
[0m[1;32m     28[0m [0;34m[0m[0m
[1;32m     29[0m [0mprint[0m[0;34m([0m[0;34m"\n=== LAST EXECUTED CELL ==="[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m
[0;31mIndexError[0m: list index out of range
```

## Cell — Execution None (Notebook index: 1)

### Code
```python
from google.colab import _message

r = _message.blocking_request("get_ipynb", timeout_sec=20)
nb = r["ipynb"]

print("Notebook keys:", nb.keys())
print("Cell count:", len(nb.get("cells", [])))

for i, cell in enumerate(nb.get("cells", [])[:5]):
    print(f"\nCell {i}")
    print("Type:", cell.get("cell_type"))
    print("Execution:", cell.get("execution_count"))
    print("Source:", "".join(cell.get("source", []))[:500])
    print("Outputs:", cell.get("outputs", []))
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 2)

### Code
```python
BRIDGE_TEST_VALUE = "snapshot_test_2026"
print(BRIDGE_TEST_VALUE)
print("2 + 3 =", 2 + 3)
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 3)

### Code
```python
from google.colab import _message

nb = _message.blocking_request("get_ipynb", timeout_sec=20)["ipynb"]

for i, c in enumerate(nb["cells"]):
    print(f"\n===== CELL {i} =====")
    print("Execution:", c.get("execution_count"))
    print("Code:", "".join(c.get("source", []))[-500:])
    for o in c.get("outputs", []):
        if o.get("output_type") == "stream":
            print("Output:", "".join(o.get("text", [])))
        elif o.get("output_type") == "execute_result":
            print("Result:", o.get("data", {}).get("text/plain"))
        elif o.get("output_type") == "display_data":
            print("Display:", o.get("data", {}).get("text/plain"))
        elif o.get("output_type") == "error":
            print("Error:", o.get("ename"), o.get("evalue"))
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 4)

### Code
```python
from google.colab import _message

MAX_CELLS = 20
MAX_OUTPUT_PER_CELL = 8000
MAX_TOTAL_OUTPUT = 40000

nb = _message.blocking_request(
    "get_ipynb", timeout_sec=20
)["ipynb"]

cells = nb.get("cells", [])

executed = [
    c for c in cells
    if c.get("cell_type") == "code"
    and c.get("execution_count") is not None
]

executed.sort(key=lambda c: c["execution_count"])
batch = executed[-MAX_CELLS:]

def to_text(value):
    if isinstance(value, str):
        return value
    if isinstance(value, list):
        return "".join(str(x) for x in value)
    return str(value)

def extract_output(o):
    kind = o.get("output_type", "")

    if kind == "stream":
        return to_text(o.get("text", ""))

    if kind == "error":
        tb = o.get("traceback", [])
        return "\n".join(tb) or (
            str(o.get("ename", "Error")) + ": " +
            str(o.get("evalue", ""))
        )

    if kind in ("display_data", "execute_result"):
        data = o.get("data", {})
        parts = []

        if "text/plain" in data:
            parts.append(to_text(data["text/plain"]))

        for mime in data:
            if mime.startswith("image/"):
                parts.append("[Image: " + mime + "]")
            elif mime in ("text/html", "application/javascript"):
                parts.append("[Rich output: " + mime + "]")

        return "\n".join(parts)

    return "[Output type: " + kind + "]"

sections = []
total_output = 0

for cell in batch:
    execution = cell.get("execution_count")
    source = to_text(cell.get("source", ""))
    outputs = []

    for o in cell.get("outputs", []):
        text = extract_output(o)
        remaining = MAX_OUTPUT_PER_CELL - sum(map(len, outputs))
        if remaining <= 0:
            break
        outputs.append(text[:remaining])

    output_text = "\n".join(outputs)

    remaining_total = MAX_TOTAL_OUTPUT - total_output
    if remaining_total <= 0:
        output_text = "[Batch output limit reached]"
    elif len(output_text) > remaining_total:
        output_text = output_text[:remaining_total] + "\n[Truncated]"

    total_output += len(output_text)

    part = []
    part.append("## Cell — Execution " + str(execution))
    part.append("")
    part.append("### Code")
    part.append("```python")
    part.append(source)
    part.append("```")
    part.append("")
    part.append("### Output")
    part.append("```text")
    part.append(output_text if output_text else "(No output)")
    part.append("```")
    part.append("")

    sections.append("\n".join(part))

latest_md = "\n".join([
    "# Colab Latest Batch",
    "",
    "- Captured cells: " + str(len(batch)),
    "- First execution: " + str(batch[0]["execution_count"] if batch else "N/A"),
    "- Last execution: " + str(batch[-1]["execution_count"] if batch else "N/A"),
    "- Output characters: " + str(total_output),
    "",
    "\n".join(sections)
])

print("Snapshot cells:", len(cells))
print("Executed cells:", len(executed))
print("Captured cells:", len(batch))
print("Output characters:", total_output)
print("latest.md size:", len(latest_md), "characters")
print("\n===== PREVIEW =====\n")
print(latest_md[-12000:])
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 5)

### Code
```python
BRIDGE_LIVE_TEST = "LIVE_TEST_20261129"

print(BRIDGE_LIVE_TEST)
print("Batch update test:", 100 + 250)
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 6)

### Code
```python
print("latest_md exists:", isinstance(latest_md, str))
print("Size:", len(latest_md))
print("Live test found:", "LIVE_TEST_20261129" in latest_md)
print("Output found:", "Batch update test: 350" in latest_md)
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 7)

### Code
```python

import requests
import base64
import json
from google.colab import userdata, _message

# =========================
# CONFIG
# =========================
OWNER = "tulinhtran222-png"
REPO = "colab-bridge"
BRANCH = "main"

TOKEN = userdata.get("GITHUB_TOKEN")
assert TOKEN, "GITHUB_TOKEN missing from Colab Secrets"

API_BASE = f"https://api.github.com/repos/{OWNER}/{REPO}/contents"

HEADERS = {
    "Authorization": f"Bearer {TOKEN}",
    "Accept": "application/vnd.github+json",
    "X-GitHub-Api-Version": "2022-11-28"
}

# =========================
# 1. GET FULL NOTEBOOK SNAPSHOT
# =========================
nb = _message.blocking_request(
    "get_ipynb",
    timeout_sec=20
)["ipynb"]

notebook_json = json.dumps(
    nb,
    ensure_ascii=False,
    indent=2
)

# =========================
# 2. PREPARE BOTH FILES
# =========================
files_to_upload = {
    "latest.md": latest_md,
    "current_notebook.ipynb": notebook_json
}

# =========================
# 3. UPLOAD / UPDATE
# =========================
results = []

for path, content in files_to_upload.items():
    url = f"{API_BASE}/{path}"

    # Check if file already exists
    get_response = requests.get(
        url,
        headers=HEADERS,
        params={"ref": BRANCH},
        timeout=30
    )

    sha = None

    if get_response.status_code == 200:
        sha = get_response.json()["sha"]
    elif get_response.status_code == 404:
        sha = None
    else:
        get_response.raise_for_status()

    encoded = base64.b64encode(
        content.encode("utf-8")
    ).decode("utf-8")

    payload = {
        "message": f"Sync Colab: {path}",
        "content": encoded,
        "branch": BRANCH
    }

    if sha:
        payload["sha"] = sha

    put_response = requests.put(
        url,
        headers=HEADERS,
        json=payload,
        timeout=60
    )

    put_response.raise_for_status()
    data = put_response.json()

    results.append({
        "file": path,
        "status": "UPDATED" if sha else "CREATED",
        "commit": data["commit"]["sha"][:12],
        "size": len(content)
    })

# =========================
# 4. REPORT
# =========================
print("=" * 40)
print("COLAB BRIDGE SYNC")
print("=" * 40)

for item in results:
    print(f"File: {item['file']}")
    print(f"Status: {item['status']}")
    print(f"Size: {item['size']:,} characters")
    print(f"Commit: {item['commit']}")
    print("-" * 40)

print("SYNC COMPLETE:", len(results), "/", len(files_to_upload))

```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 8)

### Code
```python
ip = get_ipython()

# Gỡ hook cũ nếu có, không gây lỗi nếu chưa tồn tại
try:
    ip.events.unregister("post_run_cell", bridge_auto_sync)
except ValueError:
    pass

# Đăng ký auto-sync
ip.events.register("post_run_cell", bridge_auto_sync)

print("AUTO-SYNC ENABLED")
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 9)

### Code
```python
AUTO_SYNC_TEST = 12345
print(AUTO_SYNC_TEST)
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 10)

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
(No output)
```

## Cell — Execution None (Notebook index: 11)

### Code
```python
print("changed?")
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 12)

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
(No output)
```

## Cell — Execution None (Notebook index: 13)

### Code
```python
BRIDGE_V2_TEST = 20261129

print("V2 CAPTURE TEST")
print("Value:", BRIDGE_V2_TEST)
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 14)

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
(No output)
```

## Cell — Execution None (Notebook index: 15)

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
(No output)
```

## Cell — Execution None (Notebook index: 16)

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
(No output)
```

## Cell — Execution None (Notebook index: 17)

### Code
```python

import json
import copy
import traceback
from google.colab import _message

ip = get_ipython()

# ==================================================
# 1. GỠ CÁC HOOK BRIDGE CŨ
# ==================================================

for event in ("pre_run_cell", "post_run_cell"):
    callbacks = list(ip.events.callbacks.get(event, []))

    for callback in callbacks:
        name = getattr(callback, "__name__", "")
        if (
            name == "bridge_pre_capture"
            or name.startswith("bridge_auto_sync")
        ):
            try:
                ip.events.unregister(event, callback)
            except (ValueError, KeyError):
                pass


# ==================================================
# 2. HÀM LẤY NOTEBOOK SNAPSHOT
# ==================================================

def bridge_get_snapshot():
    response = _message.blocking_request(
        "get_ipynb",
        timeout_sec=30
    )
    return response["ipynb"]


def bridge_source(cell):
    source = cell.get("source", "")
    if isinstance(source, list):
        return "".join(source)
    return str(source)


def bridge_cell_key(index, cell):
    # Ưu tiên ID ổn định của cell nếu có
    cell_id = cell.get("id")
    if cell_id:
        return ("id", cell_id)

    # Nếu không có ID, dùng vị trí trong notebook
    return ("index", index)


def bridge_cell_signature(cell):
    # Chỉ so sánh những dữ liệu thực sự quan trọng
    payload = {
        "cell_type": cell.get("cell_type"),
        "source": bridge_source(cell),
        "execution_count": cell.get("execution_count"),
        "outputs": cell.get("outputs", [])
    }

    return json.dumps(
        payload,
        ensure_ascii=False,
        sort_keys=True,
        default=str
    )


# ==================================================
# 3. CHUYỂN OUTPUT NGUYÊN BẢN SANG MARKDOWN
# ==================================================

def bridge_output_to_text(output):
    kind = output.get("output_type", "")

    def text_value(value):
        if isinstance(value, list):
            return "".join(str(x) for x in value)
        if value is None:
            return ""
        return str(value)

    if kind == "stream":
        name = output.get("name", "stdout")
        content = text_value(output.get("text", ""))
        return f"[{name}]\n{content}"

    if kind == "error":
        ename = output.get("ename", "Error")
        evalue = output.get("evalue", "")
        tb = text_value(output.get("traceback", []))

        return (
            f"[ERROR: {ename}]\n"
            f"{evalue}\n\n"
            f"{tb}"
        )

    if kind in ("display_data", "execute_result"):
        data = output.get("data", {})
        parts = []

        if "text/plain" in data:
            parts.append(
                text_value(data["text/plain"])
            )

        for mime, value in data.items():
            if mime == "text/html":
                parts.append(
                    "[HTML OUTPUT]\n" + text_value(value)
                )
            elif mime.startswith("image/"):
                parts.append(f"[IMAGE OUTPUT: {mime}]")
            elif mime not in (
                "text/plain",
                "text/html"
            ):
                parts.append(f"[MIME OUTPUT: {mime}]")

        return "\n".join(parts) or "[Rich output]"

    return f"[OUTPUT TYPE: {kind}]"


# ==================================================
# 4. TẠO LATEST.MD TỪ CÁC CELL THAY ĐỔI
# ==================================================

def bridge_build_diff_markdown(changed_cells, old_count, new_count):
    sections = []
    total_chars = 0

    for item in changed_cells:
        index = item["index"]
        cell = item["cell"]

        execution = cell.get("execution_count")
        source = bridge_source(cell)

        output_parts = [
            bridge_output_to_text(output)
            for output in cell.get("outputs", [])
        ]

        output_text = "\n\n".join(output_parts)
        total_chars += len(output_text)

        sections.append(
            f"## Cell — Execution {execution} "
            f"(Notebook index: {index})\n\n"
            f"### Code\n"
            f"```python\n{source}\n```\n\n"
            f"### Output\n"
            f"```text\n{output_text or '(No output)'}\n```\n"
        )

    header = [
        "# Colab Latest Delta",
        f"- Changed cells: {len(changed_cells)}",
        f"- Previous notebook cells: {old_count}",
        f"- Current notebook cells: {new_count}",
        f"- Output characters: {total_chars}",
        "- Capture method: Notebook snapshot diff",
        "",
    ]

    return "\n".join(header + sections)


# ==================================================
# 5. KHỞI TẠO BASELINE
# ==================================================

_bridge_baseline = copy.deepcopy(
    bridge_get_snapshot()
)

_bridge_sync_busy = False


# ==================================================
# 6. POST-RUN: SO SÁNH NOTEBOOK MỚI VỚI BASELINE
# ==================================================

def bridge_auto_sync_diff(result):
    global _bridge_baseline
    global _bridge_sync_busy

    if _bridge_sync_busy:
        return

    _bridge_sync_busy = True

    try:
        # Lấy snapshot mới sau khi cell chạy
        current_nb = bridge_get_snapshot()

        old_cells = _bridge_baseline.get("cells", [])
        new_cells = current_nb.get("cells", [])

        old_map = {}

        for i, cell in enumerate(old_cells):
            key = bridge_cell_key(i, cell)
            old_map[key] = bridge_cell_signature(cell)

        changed = []

        for i, cell in enumerate(new_cells):
            key = bridge_cell_key(i, cell)
            signature = bridge_cell_signature(cell)

            old_signature = old_map.get(key)

            if old_signature != signature:
                changed.append({
                    "index": i,
                    "cell": copy.deepcopy(cell)
                })

        # Nếu không có thay đổi thì không upload
        if not changed:
            return

        latest = bridge_build_diff_markdown(
            changed,
            len(old_cells),
            len(new_cells)
        )

        notebook_json = json.dumps(
            current_nb,
            ensure_ascii=False,
            indent=2
        )

        # Upload delta trước, notebook sau
        bridge_upload("latest.md", latest)

        bridge_upload(
            "current_notebook.ipynb",
            notebook_json
        )

        # Chỉ cập nhật baseline sau khi upload thành công
        _bridge_baseline = copy.deepcopy(current_nb)

    except Exception:
        print("[BRIDGE DIFF ERROR]")
        traceback.print_exc()

    finally:
        _bridge_sync_busy = False


# ==================================================
# 7. ĐĂNG KÝ POST-RUN HOOK DUY NHẤT
# ==================================================

ip.events.register(
    "post_run_cell",
    bridge_auto_sync_diff
)

print("BRIDGE NOTEBOOK DIFF ENABLED")
print("Old hooks removed.")
print("Baseline initialized.")

```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 18)

### Code
```python
print("DIFF_TEST_STDOUT")
raise ValueError("DIFF_TEST_ERROR_123")
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 19)

### Code
```python
import pandas as pd
from IPython.display import display, HTML

print("STDOUT_TEST")

import sys
print("STDERR_TEST", file=sys.stderr)

df = pd.DataFrame({
    "model": ["Bonsai", "Gemma", "Nemotron"],
    "score": [92, 85, 89]
})

display(df)
display(HTML("<h3>HTML_OUTPUT_TEST</h3>"))

result = 42 * 2
result
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 20)

### Code
```python
import pandas as pd
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import classification_report, accuracy_score

# 1. Tải bộ dữ liệu Iris (bộ dữ liệu hoa)
iris = load_iris()
X = pd.DataFrame(iris.data, columns=iris.feature_names)
y = iris.target

print("Ví dụ dữ liệu đầu vào:")
display(X.head())

# 2. Chia tập dữ liệu thành Train (Huấn luyện) và Test (Kiểm tra)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 3. Khởi tạo và huấn luyện mô hình Decision Tree
model = DecisionTreeClassifier(random_state=42)
model.fit(X_train, y_train)

# 4. Dự đoán trên tập kiểm tra
y_pred = model.predict(X_test)

# 5. Đánh giá hiệu suất mô hình
accuracy = accuracy_score(y_test, y_pred)
print(f"Độ chính xác (Accuracy): {accuracy * 100:.2f}%")
print("\nBáo cáo chi tiết hiệu suất mô hình:")
print(classification_report(y_test, y_pred, target_names=iris.target_names))
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 21)

### Code
```python
print("BRIDGE_SYNC_TEST_2026")
print("Accuracy:", accuracy)
print(classification_report(
    y_test, y_pred,
    target_names=iris.target_names
))
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 22)

### Code
```python
print("BRIDGE_SYNC_TEST_2027")
print("Accuracy:", accuracy)
print(classification_report(
    y_test, y_pred,
    target_names=iris.target_names
))
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 23)

### Code
```python
h
```

### Output
```text
(No output)
```

## Cell — Execution None (Notebook index: 24)

### Code
```python

```

### Output
```text
(No output)
```
