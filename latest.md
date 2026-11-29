# Latest Colab Cell

- Updated: 2026-11-29T07:58:29.475405+00:00
- Status: OK

## Code

```python
import datetime
import traceback

def _dual_sync_latest_cell_v2(result):
    try:
        raw_cell = getattr(
            getattr(result, "info", None),
            "raw_cell",
            ""
        )

        if not raw_cell:
            print("[Dual Sync V2] Empty cell")
            return

        notebook = _message.blocking_request(
            "get_ipynb",
            timeout_sec=20
        )

        if isinstance(notebook, str):
            notebook = json.loads(notebook)

        cells = notebook.get("cells", [])

        matches = [
            c for c in cells
            if c.get("cell_type") == "code"
            and "".join(c.get("source", [])) == raw_cell
        ]

        cell = matches[-1] if matches else None

        output_text = ""

        if cell:
            outputs = cell.get("outputs", [])
            parts = []

            for o in outputs:
                t = _dual_output_to_text(o)
                if t:
                    parts.append(t)

            output_text = "\n\n".join(parts)

        error = getattr(result, "error_in_exec", None)

        status = "ERROR" if error else "OK"

        if error and not output_text:
            output_text = "".join(
                traceback.format_exception(
                    type(error), error, error.__traceback__
                )
            )

        timestamp = datetime.datetime.now().astimezone().isoformat()

        # Không dùng nested f-string hay triple-quoted string
        content = "\n".join([
            "# Latest Colab Cell",
            "",
            "- Updated: " + timestamp,
            "- Status: " + status,
            "",
            "## Code",
            "",
            "```python",
            raw_cell,
            "```",
            "",
            "## Output",
            "",
            "```text",
            output_text if output_text else "(No output captured)",
            "```",
            ""
        ])

        _dual_upload_latest(content)

        print("[Dual Sync V2] Upload attempted.")
        print("Cell chars:", len(raw_cell))
        print("Output chars:", len(output_text))

    except Exception as e:
        print("[Dual Sync V2] Exception:", repr(e))


# Gỡ các phiên bản delta cũ
for hook in [
    _dual_sync_latest_cell,
    _dual_sync_latest_cell_v2
]:
    try:
        _ipython.events.unregister("post_run_cell", hook)
    except Exception:
        pass

# Cài hook mới
_ipython.events.register(
    "post_run_cell",
    _dual_sync_latest_cell_v2
)

print("Delta Sync V2 installed successfully.")
```

## Output

```text
(No output captured)
```
