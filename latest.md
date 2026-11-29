# Colab Bridge Snapshot

- Total cells: 6
- Executed cells: 2
- Cells with outputs: 3
- Updated: 2026-11-29 10:19:02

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
print("hi")
```

### Output
```text
hi

[BRIDGE] Post-cell sync triggered
[BRIDGE] Taking snapshot...
Total cells: 2
Code cells: 2
Executed cells: 1
Output cells: 2
[UPLOAD OK] current_notebook.ipynb | HTTP 200
[UPLOAD OK] latest.md | HTTP 200
[BRIDGE] Sync complete.

```

## Markdown Cell 3

```markdown
# Huấn luyện Mô hình Computer Vision (CV) Siêu Nhẹ

Dưới đây là mã nguồn sử dụng **PyTorch** để tải tập dữ liệu **CIFAR-10** và huấn luyện một mô hình phân loại ảnh rất nhẹ (MobileNetV3_Small hoặc một Custom CNN nhỏ).
```

## Code Cell 4

```python
import torch
import torch.nn as nn
import torch.optim as optim
import torchvision
import torchvision.transforms as transforms
from torchvision.models import mobilenet_v3_small, MobileNet_V3_Small_Weights

# Thiết lập thiết bị chạy (GPU nếu có, không thì CPU)
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
print(f"Đang sử dụng thiết bị: {device}")

# 1. Chuẩn bị dữ liệu (CIFAR-10)
transform_train = transforms.Compose([
    transforms.RandomCrop(32, padding=4),
    transforms.RandomHorizontalFlip(),
    transforms.ToTensor(),
    transforms.Normalize((0.4914, 0.4822, 0.4465), (0.2023, 0.1994, 0.2010)),
])

transform_test = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.4914, 0.4822, 0.4465), (0.2023, 0.1994, 0.2010)),
])

trainset = torchvision.datasets.CIFAR10(root='./data', train=True, download=True, transform=transform_train)
trainloader = torch.utils.data.DataLoader(trainset, batch_size=128, shuffle=True, num_workers=2)

testset = torchvision.datasets.CIFAR10(root='./data', train=False, download=True, transform=transform_test)
testloader = torch.utils.data.DataLoader(testset, batch_size=100, shuffle=False, num_workers=2)

classes = ('plane', 'car', 'bird', 'cat', 'deer', 'dog', 'frog', 'horse', 'ship', 'truck')
```

### Output
```text
Đang sử dụng thiết bị: cpu

100%|██████████| 170M/170M [24:04<00:00, 118kB/s]


[BRIDGE] Post-cell sync triggered

```

## Markdown Cell 5

```markdown
### Định nghĩa mô hình nhẹ và thiết lập vòng lặp huấn luyện
```

## Code Cell 6

```python
# 2. Khởi tạo mô hình nhẹ (MobileNetV3-Small tinh chỉnh cho CIFAR-10)
# Vì ảnh CIFAR-10 chỉ có kích thước 32x32, chúng ta sẽ điều chỉnh lớp đầu tiên hoặc sử dụng trực tiếp bản pre-trained để học nhanh hơn.
model = mobilenet_v3_small(weights=MobileNet_V3_Small_Weights.DEFAULT)
# Thay đổi số lượng class đầu ra phù hợp với CIFAR-10 (10 classes)
model.classifier[3] = nn.Linear(model.classifier[3].in_features, 10)
model = model.to(device)

criterion = nn.CrossEntropyLoss()
optimizer = optim.AdamW(model.parameters(), lr=0.001, weight_decay=1e-4)
scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=10)

# 3. Hàm Huấn luyện
def train(epoch):
    model.train()
    running_loss = 0.0
    correct = 0
    total = 0
    for batch_idx, (inputs, targets) in enumerate(trainloader):
        inputs, targets = inputs.to(device), targets.to(device)
        optimizer.zero_grad()
        outputs = model(inputs)
        loss = criterion(outputs, targets)
        loss.backward()
        optimizer.step()

        running_loss += loss.item()
        _, predicted = outputs.max(1)
        total += targets.size(0)
        correct += predicted.eq(targets).sum().item()

    acc = 100. * correct / total
    print(f"Epoch {epoch+1} | Loss: {running_loss/(batch_idx+1):.4f} | Train Acc: {acc:.2f}%")

# 4. Hàm Đánh giá
def test():
    model.eval()
    correct = 0
    total = 0
    with torch.no_grad():
        for inputs, targets in testloader:
            inputs, targets = inputs.to(device), targets.to(device)
            outputs = model(inputs)
            _, predicted = outputs.max(1)
            total += targets.size(0)
            correct += predicted.eq(targets).sum().item()

    acc = 100. * correct / total
    print(f"Test Accuracy: {acc:.2f}%")
    return acc

# Chạy thử nghiệm trong 5 epochs ngắn gọn
for epoch in range(5):
    train(epoch)
    test()
    scheduler.step()
```
