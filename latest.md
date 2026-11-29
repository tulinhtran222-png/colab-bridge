# Colab Latest Batch
- Captured cells: 9
- First execution: 2
- Last execution: 14
- Output characters: 16497

## Cell — Execution 2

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
Notebook type: <class 'dict'>
Number of cells: 1
Executed cells: 0
Cells with outputs: 0

[0;31m---------------------------------------------------------------------------[0m
[0;31mIndexError[0m                                Traceback (most recent call last)
[0;32m/tmp/ipykernel_19013/281214750.py[0m in [0;36m<cell line: 0>[0;34m()[0m
[1;32m     25[0m [0mprint[0m[0;34m([0m[0;34m"Cells with outputs:"[0m[0;34m,[0m [0mlen[0m[0;34m([0m[0mwith_output[0m[0;34m)[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m
[1;32m     26[0m [0;34m[0m[0m
[0;32m---> 27[0;31m [0mlast[0m [0;34m=[0m [0mexecuted[0m[0;34m[[0m[0;34m-[0m[0;36m1[0m[0;34m][0m[0;34m[0m[0;34m[0m[0m
[0m[1;32m     28[0m [0;34m[0m[0m
[1;32m     29[0m [0mprint[0m[0;34m([0m[0;34m"\n=== LAST EXECUTED CELL ==="[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m

[0;31mIndexError[0m: list index out of range
```

## Cell — Execution 3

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
Notebook keys: dict_keys(['nbformat', 'nbformat_minor', 'metadata', 'cells'])
Cell count: 2

Cell 0
Type: code
Execution: 2
Source: from google.colab import _message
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

print("
Outputs: [{'output_type': 'stream', 'name': 'stdout', 'text': ["Notebook type: <class 'dict'>\n", 'Number of cells: 1\n', 'Executed cells: 0\n', 'Cells with outputs: 0\n']}, {'output_type': 'error', 'ename': 'IndexError', 'evalue': 'list index out of range', 'traceback': ['\x1b[0;31m---------------------------------------------------------------------------\x1b[0m', '\x1b[0;31mIndexError\x1b[0m                                Traceback (most recent call last)', '\x1b[0;32m/tmp/ipykernel_19013/281214750.py\x1b[0m in \x1b[0;36m<cell line: 0>\x1b[0;34m()\x1b[0m\n\x1b[1;32m     25\x1b[0m \x1b[0mprint\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0;34m"Cells with outputs:"\x1b[0m\x1b[0;34m,\x1b[0m \x1b[0mlen\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0mwith_output\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n\x1b[1;32m     26\x1b[0m \x1b[0;34m\x1b[0m\x1b[0m\n\x1b[0;32m---> 27\x1b[0;31m \x1b[0mlast\x1b[0m \x1b[0;34m=\x1b[0m \x1b[0mexecuted\x1b[0m\x1b[0;34m[\x1b[0m\x1b[0;34m-\x1b[0m\x1b[0;36m1\x1b[0m\x1b[0;34m]\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n\x1b[0m\x1b[1;32m     28\x1b[0m \x1b[0;34m\x1b[0m\x1b[0m\n\x1b[1;32m     29\x1b[0m \x1b[0mprint\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0;34m"\\n=== LAST EXECUTED CELL ==="\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n', '\x1b[0;31mIndexError\x1b[0m: list index out of range']}]

Cell 1
Type: code
Execution: None
Source: from google.colab import _message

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
Outputs: []

```

## Cell — Execution 4

### Code
```python
BRIDGE_TEST_VALUE = "snapshot_test_2026"
print(BRIDGE_TEST_VALUE)
print("2 + 3 =", 2 + 3)
```

### Output
```text
snapshot_test_2026
2 + 3 = 5

```

## Cell — Execution 5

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

===== CELL 0 =====
Execution: 2
Code: )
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
Output: Notebook type: <class 'dict'>
Number of cells: 1
Executed cells: 0
Cells with outputs: 0

Error: IndexError list index out of range

===== CELL 1 =====
Execution: 3
Code: from google.colab import _message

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
Output: Notebook keys: dict_keys(['nbformat', 'nbformat_minor', 'metadata', 'cells'])
Cell count: 2

Cell 0
Type: code
Execution: 2
Source: from google.colab import _message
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

print("
Outputs: [{'output_type': 'stream', 'name': 'stdout', 'text': ["Notebook type: <class 'dict'>\n", 'Number of cells: 1\n', 'Executed cells: 0\n', 'Cells with outputs: 0\n']}, {'output_type': 'error', 'ename': 'IndexError', 'evalue': 'list index out of range', 'traceback': ['\x1b[0;31m---------------------------------------------------------------------------\x1b[0m', '\x1b[0;31mIndexError\x1b[0m                                Traceback (most recent call last)', '\x1b[0;32m/tmp/ipykernel_19013/281214750.py\x1b[0m in \x1b[0;36m<cell line: 0>\x1b[0;34m()\x1b[0m\n\x1b[1;32m     25\x1b[0m \x1b[0mprint\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0;34m"Cells with outputs:"\x1b[0m\x1b[0;34m,\x1b[0m \x1b[0mlen\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0mwith_output\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n\x1b[1;32m     26\x1b[0m \x1b[0;34m\x1b[0m\x1b[0m\n\x1b[0;32m---> 27\x1b[0;31m \x1b[0mlast\x1b[0m \x1b[0;34m=\x1b[0m \x1b[0mexecuted\x1b[0m\x1b[0;34m[\x1b[0m\x1b[0;34m-\x1b[0m\x1b[0;36m1\x1b[0m\x1b[0;34m]\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n\x1b[0m\x1b[1;32m     28\x1b[0m \x1b[0;34m\x1b[0m\x1b[0m\n\x1b[1;32m     29\x1b[0m \x1b[0mprint\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0;34m"\\n=== LAST EXECUTED CELL ==="\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n', '\x1b[0;31mIndexError\x1b[0m: list index out of range']}]

Cell 1
Type: code
Execution: None
Source: from google.colab import _message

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
Outputs: []


===== CELL 2 =====
Execution: 4
Code: BRIDGE_TEST_VALUE = "snapshot_test_2026"
print(BRIDGE_TEST_VALUE)
print("2 + 3 =", 2 + 3)
Output: snapshot_test_2026
2 + 3 = 5


===== CELL 3 =====
Execution: None
Code: ", []))[-500:])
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

## Cell — Execution 8

### Code
```python
BRIDGE_LIVE_TEST = "LIVE_TEST_20261129"

print(BRIDGE_LIVE_TEST)
print("Batch update test:", 100 + 250)
```

### Output
```text
LIVE_TEST_20261129
Batch update test: 350

```

## Cell — Execution 9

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
Snapshot cells: 6
Executed cells: 5
Captured cells: 5
Output characters: 7948
latest.md size: 10732 characters

===== PREVIEW =====

# Colab Latest Batch

- Captured cells: 5
- First execution: 2
- Last execution: 8
- Output characters: 7948

## Cell — Execution 2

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
Notebook type: <class 'dict'>
Number of cells: 1
Executed cells: 0
Cells with outputs: 0

[0;31m---------------------------------------------------------------------------[0m
[0;31mIndexError[0m                                Traceback (most recent call last)
[0;32m/tmp/ipykernel_19013/281214750.py[0m in [0;36m<cell line: 0>[0;34m()[0m
[1;32m     25[0m [0mprint[0m[0;34m([0m[0;34m"Cells with outputs:"[0m[0;34m,[0m [0mlen[0m[0;34m([0m[0mwith_output[0m[0;34m)[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m
[1;32m     26[0m [0;34m[0m[0m
[0;32m---> 27[0;31m [0mlast[0m [0;34m=[0m [0mexecuted[0m[0;34m[[0m[0;34m-[0m[0;36m1[0m[0;34m][0m[0;34m[0m[0;34m[0m[0m
[0m[1;32m     28[0m [0;34m[0m[0m
[1;32m     29[0m [0mprint[0m[0;34m([0m[0;34m"\n=== LAST EXECUTED CELL ==="[0m[0;34m)[0m[0;34m[0m[0;34m[0m[0m

[0;31mIndexError[0m: list index out of range
```

## Cell — Execution 3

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
Notebook keys: dict_keys(['nbformat', 'nbformat_minor', 'metadata', 'cells'])
Cell count: 2

Cell 0
Type: code
Execution: 2
Source: from google.colab import _message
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

print("
Outputs: [{'output_type': 'stream', 'name': 'stdout', 'text': ["Notebook type: <class 'dict'>\n", 'Number of cells: 1\n', 'Executed cells: 0\n', 'Cells with outputs: 0\n']}, {'output_type': 'error', 'ename': 'IndexError', 'evalue': 'list index out of range', 'traceback': ['\x1b[0;31m---------------------------------------------------------------------------\x1b[0m', '\x1b[0;31mIndexError\x1b[0m                                Traceback (most recent call last)', '\x1b[0;32m/tmp/ipykernel_19013/281214750.py\x1b[0m in \x1b[0;36m<cell line: 0>\x1b[0;34m()\x1b[0m\n\x1b[1;32m     25\x1b[0m \x1b[0mprint\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0;34m"Cells with outputs:"\x1b[0m\x1b[0;34m,\x1b[0m \x1b[0mlen\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0mwith_output\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n\x1b[1;32m     26\x1b[0m \x1b[0;34m\x1b[0m\x1b[0m\n\x1b[0;32m---> 27\x1b[0;31m \x1b[0mlast\x1b[0m \x1b[0;34m=\x1b[0m \x1b[0mexecuted\x1b[0m\x1b[0;34m[\x1b[0m\x1b[0;34m-\x1b[0m\x1b[0;36m1\x1b[0m\x1b[0;34m]\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n\x1b[0m\x1b[1;32m     28\x1b[0m \x1b[0;34m\x1b[0m\x1b[0m\n\x1b[1;32m     29\x1b[0m \x1b[0mprint\x1b[0m\x1b[0;34m(\x1b[0m\x1b[0;34m"\\n=== LAST EXECUTED CELL ==="\x1b[0m\x1b[0;34m)\x1b[0m\x1b[0;34m\x1b[0m\x1b[0;34m\x1b[0m\x1b[0m\n', '\x1b[0;31mIndexError\x1b[0m: list index out of range']}]

Cell 1
Type: code
Execution: None
Source: from google.colab import _message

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
Outputs: []

```

## Cell — Execution 4

### Code
```python
BRIDGE_TEST_VALUE = "snapshot_test_2026"
print(BRIDGE_TEST_VALUE)
print("2 + 3 =", 2 + 3)
```

### Output
```text
snapshot_test_2026
2 + 3 = 5

```

## Cell — Execution 5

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

===== CELL 0 =====
Execution: 2
Code: )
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
Output: Notebook type: <class 'dict'>
Number of cells: 1
Executed cells: 0
Cells with outputs: 0

Error: IndexError list index out of range

===== CELL 1 =====
Execution: 3
Code: from google.colab import _message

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
Output: Notebook keys: dict_keys(['nbformat', 'nbformat_minor', 'metadata', 'cells'])
Cell count: 2

Cell 0
Type: code
Execution: 2
Source: from google.colab import _message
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
print("Cells with outputs:", len(with_ou
```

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
