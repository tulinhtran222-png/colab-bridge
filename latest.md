# Latest Colab Cell

- Updated UTC: 2026-11-29T08:20:28.368733+00:00
- Execution count: 33
- Status: SUCCESS
- Snapshot cells: 1

## Code

```python

# ============================================================
# COLAB CAPTURE + UNIFIED SYNC V2
# Capture stdout/stderr directly, then sync both files
# ============================================================

import sys
import json
import base64
import requests
import traceback
from datetime import datetime, timezone
from IPython import get_ipython
from google.colab import _message, userdata

ip = get_ipython()

OWNER = "tulinhtran222-png"
REPO = "colab-bridge"
BRANCH = "main"

NOTEBOOK_PATH = "current_notebook.ipynb"
LATEST_PATH = "latest.md"

API_BASE = f"https://api.github.com/repos/{OWNER}/{REPO}/contents"
TOKEN = userdata.get("GITHUB_TOKEN")

HEADERS = {
    "Authorization": f"Bearer {TOKEN}",
    "Accept": "application/vnd.github+json",
    "X-GitHub-Api-Version": "2022-11-28"
}

# ------------------------------------------------------------
# REMOVE OLD HOOKS
# ------------------------------------------------------------

for name, event in [
    ("_colab_github_event", "post_run_cell"),
    ("_dual_sync_latest_cell_v4", "post_run_cell"),
    ("_dual_sync_latest_cell_v3", "post_run_cell"),
    ("_dual_sync_latest_cell_v2", "post_run_cell"),
    ("_unified_post_run", "post_run_cell"),
    ("_bridge_capture_pre", "pre_run_cell"),
    ("_bridge_capture_post", "post_run_cell"),
]:

    fn = globals().get(name)

    if fn:
        try:
            ip.events.unregister(event, fn)
        except Exception:
            pass

# ------------------------------------------------------------
# STREAM CAPTURE
# ------------------------------------------------------------

class _CaptureTee:

    def __init__(self, original):
        self.original = original
        self.buffer = []

    def write(self, text):
        if text:
            self.buffer.append(str(text))
        try:
            return self.original.write(text)
        except Exception:
            return len(text)

    def flush(self):
        try:
            self.original.flush()
        except Exception:
            pass

    def isatty(self):
        try:
            return self.original.isatty()
        except Exception:
            return False

    def __getattr__(self, name):
        return getattr(self.original, name)

_capture_state = {
    "active": False,
    "stdout_original": None,
    "stderr_original": None,
    "stdout_tee": None,
    "stderr_tee": None,
    "source": "",
    "execution_count": None,
    "last_stdout": "",
    "last_stderr": "",
}

def _capture_pre(info):

    # Always initialize state; never assume an earlier hook succeeded
    _capture_state["active"] = False
    _capture_state["stdout_original"] = sys.stdout
    _capture_state["stderr_original"] = sys.stderr
    _capture_state["stdout_tee"] = _CaptureTee(sys.stdout)
    _capture_state["stderr_tee"] = _CaptureTee(sys.stderr)

    _capture_state["source"] = getattr(info, "raw_cell", "") or ""
    _capture_state["execution_count"] = None

    try:
        sys.stdout = _capture_state["stdout_tee"]
        sys.stderr = _capture_state["stderr_tee"]
        _capture_state["active"] = True
    except Exception:
        sys.stdout = _capture_state["stdout_original"]
        sys.stderr = _capture_state["stderr_original"


def _capture_post(result):

    try:
        out = _capture_state.get("stdout_tee")
        err = _capture_state.get("stderr_tee")

        _capture_state["last_stdout"] = (
            "".join(out.buffer) if out else ""
        )
        _capture_state["last_stderr"] = (
            "".join(err.buffer) if err else ""
        )

        _capture_state["execution_count"] = getattr(
            result, "execution_count", None
        )

        info = getattr(result, "info", None)
        if info is not None:
            _capture_state["source"] = (
                getattr(info, "raw_cell", "")
                or _capture_state["source"]
            )

    finally:
        # Restore streams regardless of capture success
        try:
            sys.stdout = _capture_state["stdout_original"]
        except Exception:
            pass

        try:
            sys.stderr = _capture_state["stderr_original"]
        except Exception:
            pass

        _capture_state["active"] = False


# ------------------------------------------------------------
# GITHUB
# ------------------------------------------------------------

def _capture_github_get(path):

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

    return (
        base64.b64decode(data["content"]),
        data["sha"]
    )


def _capture_github_put(path, content, old_sha):

    payload = {
        "message": f"Colab Capture Sync: {path}",
        "content": base64.b64encode(content).decode(),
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


def _capture_upload(path, content):

    old_content, old_sha = _capture_github_get(path)

    if old_content == content:
        return "UNCHANGED"

    return _capture_github_put(
        path,
        content,
        old_sha
    )


# ------------------------------------------------------------
# OUTPUT FORMAT
# ------------------------------------------------------------

def _capture_make_latest(source, count, stdout, stderr, result):

    error = getattr(result, "error_in_exec", None)

    result_text = ""

    if error is not None:
        result_text = repr(error)
    else:
        value = getattr(result, "result", None)
        if value is not None:
            result_text = repr(value)

    timestamp = datetime.now(timezone.utc).isoformat()

    status = "ERROR" if error is not None else "SUCCESS"

    output = stdout or "(No stdout captured)"

    if stderr:
        output += "\n\n[STDERR]\n" + stderr

    if result_text:
        output += "\n\n[RESULT]\n" + result_text

    return f"""# Latest Colab Cell

- Updated UTC: {timestamp}
- Execution: {count}
- Status: {status}

## Code

```python
{source}
```

## Captured Output

```text
{output}
```
""".encode("utf-8")


# ------------------------------------------------------------
# NOTEBOOK PATCH
# ------------------------------------------------------------

def _capture_patch_notebook(nb, source, count, stdout, stderr, result):

    cells = nb.get("cells", [])

    target = None

    # Match execution count first
    if count is not None:
        for c in cells:
            if (
                c.get("cell_type") == "code"
                and c.get("execution_count") == count
            ):
                target = c
                break

    # Fallback: match source
    if target is None and source:
        for c in reversed(cells):
            if (
                c.get("cell_type") == "code"
                and "".join(c.get("source", [])) == source
            ):
                target = c
                break

    # Fallback: create a cell if snapshot missed the latest one
    if target is None and source:
        target = {
            "cell_type": "code",
            "execution_count": count,
            "metadata": {},
            "outputs": [],
            "source": source.splitlines(True)
        }
        cells.append(target)

    if target is None:
        return

    target["execution_count"] = count
    target["source"] = source.splitlines(True)

    outputs = []

    if stdout:
        outputs.append({
            "output_type": "stream",
            "name": "stdout",
            "text": stdout.splitlines(True)
        })

    if stderr:
        outputs.append({
            "output_type": "stream",
            "name": "stderr",
            "text": stderr.splitlines(True)
        })

    error = getattr(result, "error_in_exec", None)

    if error is not None:
        outputs.append({
            "output_type": "error",
            "ename": type(error).__name__,
            "evalue": str(error),
            "traceback": traceback.format_exception(
                type(error), error, error.__traceback__
            )
        })

    # Replace latest cell outputs with directly captured outputs
    target["outputs"] = outputs


# ------------------------------------------------------------
# SYNC
# ------------------------------------------------------------

def capture_sync(result=None, verbose=True):

    try:

        # Capture notebook once
        response = _message.blocking_request(
            "get_ipynb",
            timeout_sec=15
        )

        nb = response["ipynb"]

        source = _capture_state.get("source", "")
        count = _capture_state.get("execution_count")

        stdout = _capture_state.get("last_stdout", "")
        stderr = _capture_state.get("last_stderr", "")

        # Build latest.md from direct capture
        latest = _capture_make_latest(
            source,
            count,
            stdout,
            stderr,
            result
        )

        # Patch snapshot with direct output capture
        _capture_patch_notebook(
            nb,
            source,
            count,
            stdout,
            stderr,
            result
        )

        notebook_bytes = json.dumps(
            nb,
            ensure_ascii=False,
            indent=2
        ).encode("utf-8")

        notebook_commit = _capture_upload(
            NOTEBOOK_PATH,
            notebook_bytes
        )

        latest_commit = _capture_upload(
            LATEST_PATH,
            latest
        )

        if verbose:
            print("CAPTURE SYNC OK")
            print("Execution:", count)
            print("Captured stdout chars:", len(stdout))
            print("Captured stderr chars:", len(stderr))
            print("Notebook:", notebook_commit)
            print("Latest:", latest_commit)

        return {
            "status": "ok",
            "execution": count,
            "stdout_chars": len(stdout),
            "stderr_chars": len(stderr)
        }

    except Exception as e:

        if verbose:
            print("CAPTURE SYNC ERROR:", repr(e))

        return {
            "status": "error",
            "error": repr(e)
        }


# ------------------------------------------------------------
# POST RUN
# ------------------------------------------------------------

def _capture_post_run(result):

    # Capture has already restored stdout/stderr here
    capture_sync(result, verbose=True)


# ------------------------------------------------------------
# INSTALL
# ------------------------------------------------------------

ip.events.register("pre_run_cell", _capture_pre)
ip.events.register("post_run_cell", _capture_post)
ip.events.register("post_run_cell", _capture_post_run)

print("CAPTURE SYNC V2 INSTALLED")
print("Pre-run stream capture enabled")
print("Post-run GitHub sync enabled")

```

## Output

```text
(No output captured)
```
