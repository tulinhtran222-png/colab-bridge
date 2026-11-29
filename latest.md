# Colab Latest Batch
- Captured cells: 5
- First execution: 10
- Last execution: 16
- Output characters: 765

## Cell — Execution 10

### Code
```python
print("latest_md exists:", isinstance(latest_md, str))
print("Size:", len(latest_md))
print("Live test found:", "LIVE_TEST_20261129" in latest_md)
print("Output found:", "Batch update test: 350" in latest_md)
```

### Output
```text
latest_md exists: True
Size: 10732
Live test found: True
Output found: True

```

## Cell — Execution 11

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
========================================
COLAB BRIDGE SYNC
========================================
File: latest.md
Status: UPDATED
Size: 10,732 characters
Commit: d1b696481615
----------------------------------------
File: current_notebook.ipynb
Status: UPDATED
Size: 48,232 characters
Commit: a4d2d117bfd3
----------------------------------------
SYNC COMPLETE: 2 / 2

```

## Cell — Execution 14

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
AUTO-SYNC ENABLED

[COLAB BRIDGE AUTO-SYNC] OK | Cells: 9 | GitHub commits: 74adaa2307b6, 7a1890a833b9

```

## Cell — Execution 15

### Code
```python
AUTO_SYNC_TEST = 12345
print(AUTO_SYNC_TEST)
```

### Output
```text
12345

[COLAB BRIDGE AUTO-SYNC] OK | Cells: 10 | GitHub commits: 754fbea56e53, 57ee2598eb9b

```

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
