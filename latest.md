# Colab Bridge Snapshot

- Total cells: 2
- Executed cells: 1
- Cells with outputs: 2
- Updated: 2026-11-29 09:39:07

## Code Cell 1

```python

import json
import time
import base64
import hashlib
import requests
import traceback

from google.colab import _message, userdata
from IPython import get_ipython

# =========================
# CONFIG
# =========================
OWNER = "tulinhtran222-png"
REPO = "colab-bridge"
BRANCH = "main"

TOKEN = userdata.get("GITHUB_TOKEN")

API = f"https://api.github.com/repos/{OWNER}/{REPO}/contents"
HEADERS = {
    "Authorization": f"Bearer {TOKEN}",
    "Accept": "application/vnd.github+json",
    "X-GitHub-Api-Version": "2022-11-28"
}

# =========================
# SNAPSHOT
# =========================
def bridge_snapshot():
    r = _message.blocking_request(
        "get_ipynb",
        timeout_sec=30
    )
    return r["ipynb"]

# =========================
# OUTPUT EXTRACTOR
# =========================
def bridge_output(outputs):
    result = []

    for out in outputs or []:
        typ = out.get("output_type")

        if typ == "stream":
            text = out.get("text", "")
            if isinstance(text, list):
                text = "".join(text)
            result.append(text)

        elif typ == "error":
            result.append(
                "ERROR: " + "\n".join(out.get("traceback", []))
            )

        elif typ in ("execute_result", "display_data"):
            data = out.get("data", {})

            if "text/plain" in data:
                text = data["text/plain"]
                if isinstance(text, list):
                    text = "".join(text)
                result.append(text)

            elif "text/html" in data:
                result.append("[HTML OUTPUT]")

            else:
                result.append(
                    "[OUTPUT: " + ", ".join(data.keys()) + "]"
                )

    return "\n".join(result)

# =========================
# NOTEBOOK -> MARKDOWN
# =========================
def bridge_markdown(nb):
    cells = nb.get("cells", [])
    lines = [
        "# Colab Bridge Snapshot",
        "",
        f"- Total cells: {len(cells)}",
        f"- Executed cells: {sum(c.get('execution_count') is not None for c in cells)}",
        f"- Cells with outputs: {sum(bool(c.get('outputs')) for c in cells)}",
        f"- Updated: {time.strftime('%Y-%m-%d %H:%M:%S')}",
        ""
    ]

    for i, cell in enumerate(cells):
        source = cell.get("source", "")
        if isinstance(source, list):
            source = "".join(source)

        if cell.get("cell_type") == "code":
            lines.extend([
                f"## Code Cell {i+1}",
                "",
                "```python",
                source,
                "```",
                ""
            ])

            output = bridge_output(cell.get("outputs", []))
            if output.strip():
                lines.extend([
                    "### Output",
                    "```text",
                    output,
                    "```",
                    ""
                ])

        elif cell.get("cell_type") == "markdown":
            lines.extend([
                f"## Markdown Cell {i+1}",
                "",
                source,
                ""
            ])

    return "\n".join(lines)

# =========================
# GITHUB UPLOAD
# =========================
def bridge_upload(path, content):
    url = f"{API}/{path}"

    encoded = base64.b64encode(
        content.encode("utf-8")
    ).decode("utf-8")

    # Retrieve existing SHA for overwrite
    old = requests.get(
        url,
        headers=HEADERS,
        params={"ref": BRANCH},
        timeout=30
    )

    payload = {
        "message": f"Colab Bridge sync: {path}",
        "content": encoded,
        "branch": BRANCH
    }

    if old.status_code == 200:
        payload["sha"] = old.json()["sha"]
    elif old.status_code != 404:
        raise RuntimeError(
            f"GitHub GET failed: {old.status_code} {old.text[:300]}"
        )

    response = requests.put(
        url,
        headers=HEADERS,
        json=payload,
        timeout=60
    )

    if response.status_code not in (200, 201):
        raise RuntimeError(
            f"GitHub PUT failed: {response.status_code} {response.text[:500]}"
        )

    print(f"[UPLOAD OK] {path} | HTTP {response.status_code}")

    return response.json()

# =========================
# SYNC
# =========================
def bridge_sync(force=False):
    print("[BRIDGE] Taking snapshot...")

    nb = bridge_snapshot()

    cells = nb.get("cells", [])
    code_cells = [
        c for c in cells
        if c.get("cell_type") == "code"
    ]

    executed = [
        c for c in code_cells
        if c.get("execution_count") is not None
    ]

    output_cells = [
        c for c in code_cells
        if c.get("outputs")
    ]

    print("Total cells:", len(cells))
    print("Code cells:", len(code_cells))
    print("Executed cells:", len(executed))
    print("Output cells:", len(output_cells))

    # Fingerprint: detect snapshot changes
    fingerprint = hashlib.sha256(
        json.dumps(
            nb,
            sort_keys=True,
            ensure_ascii=False
        ).encode("utf-8")
    ).hexdigest()

    if not force and fingerprint == globals().get("_bridge_last_fingerprint"):
        print("[BRIDGE] No changes detected.")
        return nb

    # Never overwrite a useful remote snapshot with an obviously empty one.
    # If all code is empty and there are no outputs, stop.
    has_code = any(
        (c.get("source", "") if isinstance(c.get("source", ""), str)
         else "".join(c.get("source", []))).strip()
        for c in code_cells
    )

    has_outputs = bool(output_cells)

    if not has_code and not has_outputs:
        print("[BRIDGE] Snapshot is empty/unusable. Upload skipped.")
        return nb

    # Upload full notebook
    notebook_content = json.dumps(
        nb,
        ensure_ascii=False,
        indent=2
    )

    bridge_upload(
        "current_notebook.ipynb",
        notebook_content
    )

    # Upload readable snapshot
    bridge_upload(
        "latest.md",
        bridge_markdown(nb)
    )

    globals()["_bridge_last_fingerprint"] = fingerprint

    print("[BRIDGE] Sync complete.")

    return nb

# =========================
# INITIAL INSTALL
# =========================
try:
    _bridge_initial_snapshot = bridge_snapshot()

    _bridge_last_fingerprint = hashlib.sha256(
        json.dumps(
            _bridge_initial_snapshot,
            sort_keys=True,
            ensure_ascii=False
        ).encode("utf-8")
    ).hexdigest()

except Exception:
    _bridge_initial_snapshot = None
    _bridge_last_fingerprint = None

# =========================
# POST CELL HOOK
# =========================
def bridge_post_run(result):
    try:
        print("\n[BRIDGE] Post-cell sync triggered")

        # Snapshot retries to allow Colab to update notebook state
        for delay in (1, 2, 3):
            time.sleep(delay)

            try:
                nb = bridge_sync()
                break

            except Exception as e:
                print("[BRIDGE] Retry:", repr(e))

        else:
            print("[BRIDGE] All sync attempts failed.")

    except Exception:
        traceback.print_exc()

ip = get_ipython()

# Remove old hook if V3 is already installed
try:
    ip.events.unregister("post_run_cell", bridge_post_run)
except Exception:
    pass

ip.events.register("post_run_cell", bridge_post_run)

print("=" * 40)
print("COLAB BRIDGE V3 INSTALLED")
print("=" * 40)
print("Snapshot-first mode")
print("execution_count is NOT required")
print("Hook installed: post_run_cell")

```

### Output
```text
========================================
COLAB BRIDGE V3 INSTALLED
========================================
Snapshot-first mode
execution_count is NOT required
Hook installed: post_run_cell

[BRIDGE] Post-cell sync triggered
[BRIDGE] Taking snapshot...
Total cells: 1
Code cells: 1
Executed cells: 0
Output cells: 1
[UPLOAD OK] current_notebook.ipynb | HTTP 200
[UPLOAD OK] latest.md | HTTP 200
[BRIDGE] Sync complete.

```

## Code Cell 2

```python
print("BRIDGE TEST V3")
x = 12345
x
```

### Output
```text
BRIDGE TEST V3

12345

[BRIDGE] Post-cell sync triggered

```
