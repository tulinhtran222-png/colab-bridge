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
