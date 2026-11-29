# Latest Colab Cell

- Updated: 2026-11-29T08:01:38.573507+00:00
- Status: OK

## Code

```python
import torch

print("CUDA available:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
    print("VRAM allocated:", torch.cuda.memory_allocated() / 1024**3, "GB")
    print("VRAM reserved:", torch.cuda.memory_reserved() / 1024**3, "GB")
    print("VRAM total:", torch.cuda.get_device_properties(0).total_memory / 1024**3, "GB")

print("RAM:")
!free -h
```

## Output

```text
(No output captured)
```
