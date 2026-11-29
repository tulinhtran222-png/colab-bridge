# Latest Colab Cell

- Updated UTC: 2026-11-29T08:15:22.735582+00:00
- Execution count: 31
- Status: SUCCESS
- Snapshot cells: 28

## Code

```python

# ============================================================
# COLAB UNIFIED SYNC V1
# One notebook snapshot -> current_notebook.ipynb + latest.md
# ============================================================

import json
import base64
import hashlib
import requests
from datetime import datetime, timezone
from IPython import get_ipython
from google.colab import _message, userdata

# ---------------- CONFIG ----------------

OWNER = "tulinhtran222-png"
REPO = "colab-bridge"
BRANCH = "main"

API_BASE = f"https://api.github.com/repos/{OWNER}/{REPO}/contents"

NOTEBOOK_PATH = "current_notebook.ipynb"
LATEST_PATH = "latest.md"

TOKEN = userdata.get("GITHUB_TOKEN")

HEADERS = {
    "Authorization": f"Bearer {TOKEN}",
    "Accept": "application/vnd.github+json",
    "X-GitHub-Api-Version": "2022-11-28"
}

_ip = get_ipython()

# ---------------- CLEAN OLD HOOKS ----------------

_old_hooks = [
    "_colab_github_event",
    "_dual_sync_latest_cell_v4",
    "_dual_sync_latest_cell_v3",
    "_dual_sync_latest_cell_v2",
]

for _hook_name in _old_hooks:
    _hook = globals().get(_hook_name)

    if _hook is not None:
        try:
            _ip.events.unregister("post_run_cell", _hook)
        except Exception:
            pass

# Stop old V4 worker from being used again
globals()["_sync_enabled"] = False

# ---------------- HELPERS ----------------

def _unified_source(cell):
    source = cell.get("source", "")

    if isinstance(source, list):
        return "".join(source)

    return str(source)


def _unified_extract_output(output):
    typ = output.get("output_type", "")

    if typ == "stream":
        value = output.get("text", "")
        return "".join(value) if isinstance(value, list) else str(value)

    if typ == "error":
        return "\n".join(output.get("traceback", []))

    data = output.get("data", {})

    for mime in ("text/plain", "text/markdown"):
        if mime in data:
            value = data[mime]
            return "".join(value) if isinstance(value, list) else str(value)

    return ""


def _unified_github_get(path):

    r = requests.get(
        f"{API_BASE}/{path}",
        headers=HEADERS,
        params={"ref": BRANCH},
        timeout=30
    )

    if r.status_code == 404:
        return None, None

    r.raise_for_status()

    data = r.json()

    content = base64.b64decode(data["content"])

    return content, data["sha"]


def _unified_github_put(path, content, old_sha=None):

    encoded = base64.b64encode(
        content
    ).decode("utf-8")

    payload = {
        "message": f"Unified Colab sync: {path}",
        "content": encoded,
        "branch": BRANCH
    }

    if old_sha:
        payload["sha"] = old_sha

    r = requests.put(
        f"{API_BASE}/{path}",
        headers=HEADERS,
        json=payload,
        timeout=60
    )

    r.raise_for_status()

    return r.json()["commit"]["sha"]


def _unified_upload(path, content):

    old_content, old_sha = _unified_github_get(path)

    if old_content == content:
        return "UNCHANGED"

    return _unified_github_put(
        path,
        content,
        old_sha
    )


# ---------------- LATEST CELL REPORT ----------------

def _unified_make_latest(nb, result):

    execution_count = getattr(
        result,
        "execution_count",
        None
    )

    info = getattr(result, "info", None)

    current_source = getattr(
        info,
        "raw_cell",
        ""
    ) or ""

    # Find the current cell inside the captured snapshot
    cell = None

    if execution_count is not None:

        for c in nb.get("cells", []):

            if (
                c.get("cell_type") == "code"
                and c.get("execution_count") == execution_count
            ):
                cell = c
                break

    # Prefer snapshot cell if found
    if cell is not None:

        source = _unified_source(cell)

        outputs = cell.get("outputs", [])

    else:

        # Fallback: current execution event
        source = current_source
        outputs = []

    output_parts = [
        _unified_extract_output(o)
        for o in outputs
    ]

    output_text = "\n\n".join(
        x for x in output_parts if x
    )

    # Fallback for expression result if snapshot has no output
    if not output_text:

        result_value = getattr(result, "result", None)

        if result_value is not None:
            output_text = repr(result_value)

    error = getattr(result, "error_in_exec", None)

    if error is not None:
        output_text += "\n\n" + repr(error)

    status = "ERROR" if error is not None else "SUCCESS"

    timestamp = datetime.now(
        timezone.utc
    ).isoformat()

    report = f"""# Latest Colab Cell

- Updated UTC: {timestamp}
- Execution count: {execution_count}
- Status: {status}
- Snapshot cells: {len(nb.get("cells", []))}

## Code

```python
{source}
```

## Output

```text
{output_text if output_text else "(No output captured)"}
```
"""

    return report.encode("utf-8")


# ---------------- UNIFIED SYNC ----------------

def unified_sync(result=None, verbose=True):

    try:

        # 1. Capture notebook ONCE
        response = _message.blocking_request(
            "get_ipynb",
            timeout_sec=15
        )

        nb = response["ipynb"]

        # 2. Build full notebook file
        notebook_bytes = json.dumps(
            nb,
            ensure_ascii=False,
            indent=2
        ).encode("utf-8")

        # 3. Build latest cell from SAME snapshot
        if result is None:
            result = type("SyncResult", (), {
                "execution_count": None,
                "info": type("Info", (), {"raw_cell": ""})(),
                "result": None,
                "error_in_exec": None
            })()

        latest_bytes = _unified_make_latest(
            nb,
            result
        )

        # 4. Upload notebook
        notebook_commit = _unified_upload(
            NOTEBOOK_PATH,
            notebook_bytes
        )

        # 5. Upload extracted latest cell
        latest_commit = _unified_upload(
            LATEST_PATH,
            latest_bytes
        )

        if verbose:

            print("Unified Sync Complete")
            print("Notebook:", notebook_commit)
            print("Latest:", latest_commit)
            print("Cells:", len(nb.get("cells", [])))

        return {
            "status": "success",
            "cells": len(nb.get("cells", [])),
            "notebook": notebook_commit,
            "latest": latest_commit
        }

    except Exception as e:

        if verbose:
            print("Unified Sync Error:", repr(e))

        return {
            "status": "error",
            "error": repr(e)
        }


# ---------------- EVENT HOOK ----------------

def _unified_post_run(result):

    unified_sync(
        result=result,
        verbose=True
    )


_ip.events.register(
    "post_run_cell",
    _unified_post_run
)


# ---------------- CONTROL ----------------

def stop_unified_sync():

    try:
        _ip.events.unregister(
            "post_run_cell",
            _unified_post_run
        )
    except Exception:
        pass

    print("Unified sync disabled")


def start_unified_sync():

    try:
        _ip.events.unregister(
            "post_run_cell",
            _unified_post_run
        )
    except Exception:
        pass

    _ip.events.register(
        "post_run_cell",
        _unified_post_run
    )

    print("Unified sync enabled")


def unified_sync_status():

    return {
        "enabled": _unified_post_run in _ip.events.callbacks.get("post_run_cell", []),
        "hook": "post_run_cell",
        "architecture": "single snapshot / dual output"
    }


print("UNIFIED SYNC V1 INSTALLED")
print("Old hooks removed")
print("One snapshot -> Notebook + latest.md")

```

## Output

```text
(No output captured)
```
