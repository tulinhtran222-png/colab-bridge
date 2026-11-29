# Colab Latest Delta
- Changed cells: 2
- Previous notebook cells: 18
- Current notebook cells: 19
- Output characters: 1740
- Capture method: Notebook snapshot diff

## Cell — Execution 23 (Notebook index: 17)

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
[stdout]
Error in callback <function bridge_pre_capture at 0x7d09c5ae45e0> (for pre_run_cell):


[ERROR: TypeError]
BridgeTee.__init__() missing 1 required positional argument: 'name'

[0;31m---------------------------------------------------------------------------[0m[0;31mTypeError[0m                                 Traceback (most recent call last)[0;32m/tmp/ipykernel_19013/651385580.py[0m in [0;36mbridge_pre_capture[0;34m(info)[0m
[1;32m     44[0m     }
[1;32m     45[0m [0;34m[0m[0m
[0;32m---> 46[0;31m     [0msys[0m[0;34m.[0m[0mstdout[0m [0;34m=[0m [0mBridgeTee[0m[0;34m([0m[0moriginal_stdout[0m[0;34m,[0m [0mstdout_buffer[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m
[0m[1;32m     47[0m     [0msys[0m[0;34m.[0m[0mstderr[0m [0;34m=[0m [0mBridgeTee[0m[0;34m([0m[0moriginal_stderr[0m[0;34m,[0m [0mstderr_buffer[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m
[1;32m     48[0m [0;34m[0m[0m
[0;31mTypeError[0m: BridgeTee.__init__() missing 1 required positional argument: 'name'

[stdout]
BRIDGE NOTEBOOK DIFF ENABLED
Old hooks removed.
Baseline initialized.

```

## Cell — Execution None (Notebook index: 18)

### Code
```python
print("DIFF_TEST_STDOUT")
raise ValueError("DIFF_TEST_ERROR_123")
```

### Output
```text
[stdout]
DIFF_TEST_STDOUT


[ERROR: ValueError]
DIFF_TEST_ERROR_123

[0;31m---------------------------------------------------------------------------[0m[0;31mValueError[0m                                Traceback (most recent call last)[0;32m/tmp/ipykernel_19013/324549321.py[0m in [0;36m<cell line: 0>[0;34m()[0m
[1;32m      1[0m [0mprint[0m[0;34m([0m[0;34m"DIFF_TEST_STDOUT"[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m
[0;32m----> 2[0;31m [0;32mraise[0m [0mValueError[0m[0;34m([0m[0;34m"DIFF_TEST_ERROR_123"[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m
[0m[0;31mValueError[0m: DIFF_TEST_ERROR_123
```
