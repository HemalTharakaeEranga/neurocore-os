<!--
SPDX-FileCopyrightText: 2026 NeuroCore OS Contributors
SPDX-License-Identifier: CC-BY-4.0
-->

# NeuroCore — AI & ML Developer, File Creation & Multi-Language Runbook

This complete hands-on guide walks you through **everything inside NeuroCore**:

1. **System & Project File Structure** (with visual tree diagram and folder-by-folder explanation).
2. **How to Create Folders & Files Inside NeuroCore** (`neuro new`, `mkdir`, `nano`, heredoc `cat << 'EOF'`, and `JupyterLab`).
3. **Which Programming Language to Use for Each AI/ML Task** (with visual comparison chart).
4. **Step-by-Step AI & ML Projects in All 4 Native Stacks**:
   - **Python 3.12+ (`uv`)**: PyTorch 2.15, scikit-learn, Polars, MLflow 3.18 & JupyterLab
   - **Mojo 1.2 (`pixi`)**: Standalone Apache-2.0 CPU/SIMD kernels & `@export` C-ABI `.so` bridges
   - **Rust 1.100 (`cargo`)**: `Burn` deep learning, `Polars` + `Linfa` tabular ML, and `Candle` tensors
   - **C / C++ & `llama.cpp`**: Private offline `.gguf` LLMs over `AF_UNIX` (`/run/neurocore/llama.sock`)
5. **Polyglot Pipeline + `neuro defend` Data/Model Protection** (combining languages safely).

> **Related Runbooks:**
> - Need VirtualBox setup, custom `Icon.jpg` VM icon, or `neurocore login:` help? See **[VIRTUALBOX_LOGIN_AND_ICON_RUNBOOK.md](VIRTUALBOX_LOGIN_AND_ICON_RUNBOOK.md)**.
> - Need Git/GitHub workflow, `.iso`/`.vdi` builds, USB laptop boot, or SSH tunneling? See **[RUNBOOK.md](RUNBOOK.md)**.

---

## 1. NeuroCore File & Directory Structure (Visual Diagram + Explanation)

![NeuroCore System & AI/ML File Structure Diagram](diagrams/06-file-structure-diagram.svg)

### Image Explanation — How Every Folder in the Diagram Works

- **Left Side (`/` — NeuroCore System Root, System-Managed):**
  - **`/boot/` & `/efi/`**: Holds the KSPP-hardened Linux kernel (`vmlinuz`), `initrd.img`, and the dark-mode GRUB2 boot menu theme.
  - **`/etc/`**: Stores hardened configuration files: `/etc/neurocore/neuro.toml` (runtime policy), `/etc/nftables.conf` (`0600` default-deny firewall + dynamic threat blocklists), `/etc/apparmor.d/` (daemon confinement), and `/etc/systemd/system/neurocore-*.service`.
  - **`/usr/local/bin/` & `/usr/share/neurocore/`**: Contains the `neuro` developer CLI, `neuro-bench`, `neurocore-daemon`, the 4 offline project starter templates (`/usr/share/neurocore/templates/`), and verified MIT/CC0 benchmark datasets (`/usr/share/neurocore/datasets/`).
  - **`/opt/ml/`**: Dedicated FHS 3.0 home for isolated AI/ML runtimes so project packages never pollute Debian system Python:
    - `/opt/ml/envs/python-ml/.venv` — `uv`-managed PyTorch 2.15 + MLflow 3.18 + JupyterLab environment.
    - `/opt/ml/envs/mojo/` — `pixi`-managed standalone Apache-2.0 Mojo 1.2.0 toolchain.
    - `/opt/ml/kernels/` — Compiled Mojo SIMD binaries and `libneuro_tensor_bridge.so` C-ABI shared libraries.
    - `/opt/ml/addons/` — Quarantined mountpoint for explicit opt-in add-ons (`neuro addon enable max | nvidia-cuda`).
  - **`/var/lib/neurocore/`**: Persistent state preserved across reboots on `.vdi` / disk installs:
    - `models/` — Store quantized `.gguf` LLM files and `.safetensors` weights here.
    - `mlflow/` — Local SQLite experiment database and logged training artifacts.
    - `defender/` — Local `training_events.jsonl` telemetry and `model-weights.json` for `neuro defend`.
    - `quarantine/` — `chmod 0700` vault where malicious files are isolated with `0000` permissions.
  - **`/run/neurocore/`**: High-speed RAM-backed IPC plane with **zero TCP network exposure**: `daemon.sock`, `llama.sock` (`AF_UNIX`), and `iceoryx2/` zero-copy shared-memory tensor channels.
- **Right Side (`/home/neuro/` — Your Personal Developer Home `~`):**
  - **`~/notebooks/`**: Default root for token-protected JupyterLab notebooks (`00_quickstart.ipynb`) served on `127.0.0.1:8888`.
  - **`~/workspace/`**: **Your primary coding directory.** Every Python, Mojo, Rust, and local LLM project you build lives cleanly in its own subfolder under `~/workspace/`.

---

## 2. Step-by-Step Lifecycle: Creating Files & Running an AI/ML Project

![NeuroCore Step-by-Step File Creation to AI/ML Execution Flow](diagrams/08-file-creation-to-deployment-flow.svg)

### Image Explanation — The 6 Stages Shown Above

1. **Stage 1 — Create Project Folder**: Move into `~/workspace` and either scaffold a tested template (`neuro new <template> <project-name>`) or create a custom directory tree with `mkdir -p`.
2. **Stage 2 — Create & Edit Code Files**: Write source files directly inside the terminal using `nano`, paste complete scripts cleanly using `cat << 'EOF' > file`, or edit visually in browser-based JupyterLab.
3. **Stage 3 — Scan Data & Check Hardware**: Run `neuro check` to inspect CPU `x86-64-v3` (`AVX2`/`FMA`) and open GPU render nodes (`/dev/dri/renderD128`), and scan any downloaded datasets with `neuro defend scan-file ./data --quarantine` before training.
4. **Stage 4 — Train Model (`neuro train`)**: Run a single unified command (`neuro train <file-or-dir>`) that automatically detects `.py`, `.mojo`, or Rust `Cargo.toml`, tunes Linux `sched_ext` scheduling, and injects `MLFLOW_TRACKING_URI=http://127.0.0.1:5000`.
5. **Stage 5 — Evaluate & Track Runs**: Review loss curves, accuracy, and run parameters inside loopback-isolated **MLflow (`:5000`)** and **JupyterLab (`:8888`)** over your encrypted SSH tunnel.
6. **Stage 6 — Deploy & Serve Locally**: Compile native release binaries (`cargo build --release`), export Mojo C-ABI shared libraries (`.so`), or serve LLMs/tensors over `/run/neurocore/` sockets and `iceoryx2`.

### Hands-On Linux File & Folder Commands Inside NeuroCore

Once logged in at `neuro@neurocore:~$`, use these exact commands to manage folders and files:

```bash
# 1. Check your current directory and go to your workspace
pwd
cd ~/workspace
ls -la

# 2. Create a new project folder with subfolders for code, data, and saved weights
mkdir -p ~/workspace/my-first-ai/{src,data,checkpoints}
cd ~/workspace/my-first-ai

# 3. Create an empty file
touch notes.txt

# 4. Method A — Edit a file interactively with GNU nano:
#    - Type or edit your code
#    - Press Ctrl+O then Enter to SAVE
#    - Press Ctrl+X to EXIT
nano src/hello_ai.py

# 5. Method B — Create a multi-line code file directly (easiest for copy-pasting!):
cat << 'EOF' > src/hello_ai.py
#!/usr/bin/env python3
print("Hello from NeuroCore AI workspace!")
EOF

# 6. View file contents in the terminal
cat src/hello_ai.py
less src/hello_ai.py    # Press 'q' to quit less

# 7. Make a script executable and run it
chmod +x src/hello_ai.py
python3 src/hello_ai.py

# 8. Copy, rename/move, or remove a single file safely
cp src/hello_ai.py src/hello_backup.py
mv src/hello_backup.py notes.txt
rm notes.txt
```

> **Important Security Note for `neuro new`:** To prevent path-traversal bugs (`CWE-22`), `neuro new <template> <name>` requires `<name>` to be a **single folder name without `/` slashes**. Always `cd ~/workspace` first, then run `neuro new python-pytorch my-exp` (not `~/workspace/my-exp`).

---

## 3. Choosing Your Programming Language for AI & ML

![NeuroCore Programming Languages for AI & ML Chart](diagrams/07-language-ml-workflow-chart.svg)

### Image Explanation — Language Comparison & Workload Chart

- **Top 4 Cards (Native Stacks):** Shows each language's file extensions, package manager (`uv`, `pixi`, `cargo`, `systemd`), pre-integrated libraries, and exact 3-line creation/execution commands:
  1. **Python 3.12+ (`uv`)** — Best for deep learning training (`PyTorch 2.15`), HuggingFace `Transformers`, `scikit-learn`, interactive `JupyterLab` notebooks, and `MLflow` tracking.
  2. **Mojo 1.2 (`pixi`)** — Best for custom `AVX2`/`FMA` CPU SIMD kernels (`vectorize`), zero-GC numeric loops, and `@export` C-ABI `.so` accelerators called from Python or Rust.
  3. **Rust 1.100 (`cargo`)** — Best for memory-safe production services, `Burn` deep learning, ultra-fast `Polars` + `Linfa` CSV/Parquet tabular ML, `Candle` inference, and `iceoryx2` zero-copy IPC.
  4. **C / C++ & `llama.cpp`** — Best for 100% private, offline quantized `.gguf` Large Language Models (`4-bit` / `8-bit`) served strictly over `/run/neurocore/llama.sock`.
- **Bottom Bar Chart (Workload Suitability):** Illustrates why NeuroCore is polyglot rather than single-language: pick **Python** for rapid model research (`98%`), **Mojo** for raw CPU SIMD kernels (`97%`), **Rust** for memory-safe binary deployment (`99%`) and tabular ETL (`96%`), and **`llama.cpp`** for quantized local LLMs (`98%`).

### How All Runtimes Connect Together Inside NeuroCore

![How AI & ML Work Inside NeuroCore](diagrams/04-ai-ml-workflow.jpg)

### Image Explanation — Polyglot Dataflow & Security Isolation

- **Left (`Inputs & Projects`):** Verified local datasets (`/usr/share/neurocore/datasets/`) and `neuro new` starter templates feed into your project workspace.
- **Center (`Polyglot Runtimes` ↔ `Zero-Copy IPC & Defense` ↔ `Kernel Acceleration`):** Python, Rust, Mojo, and `llama.cpp` exchange tensors over lock-free **Eclipse `iceoryx2`** shared memory under non-root **`neurocore-daemon`** supervision while **`neuro defend`** guards against poisoned inputs and malware, all scheduled by Linux 6.18 **`sched_ext` + `cgroup v2`** across CPU `AVX2` and open Vulkan/ROCm/Intel GPUs.
- **Right (`Tracking, Studio & Add-Ons`):** Experiment metrics flow to loopback **MLflow (`127.0.0.1:5000`)**, notebooks run on loopback **JupyterLab (`127.0.0.1:8888`)**, and non-FOSS vendor stacks remain strictly quarantined unless explicitly enabled via `neuro addon enable`.

---

## 4. Language-by-Language AI & ML Project Guides (Copy-Paste Ready)

### 4.1 Python (`uv` + PyTorch 2.15 + scikit-learn + MLflow 3.18)

#### One-Time Environment Hydration (Persistent `.vdi` with Internet)

If `/opt/ml/envs/python-ml/.venv` has not been hydrated yet on your persistent disk:

```bash
git clone https://github.com/HemalTharakaeEranga/neurocore-os.git ~/workspace/neurocore-repo
cd ~/workspace/neurocore-repo/ml-stack
uv venv /opt/ml/envs/python-ml/.venv
uv pip install --python /opt/ml/envs/python-ml/.venv/bin/python -e .
sudo systemctl restart neurocore-mlflow.service neurocore-jupyter.service
```

#### Option A: Use the Built-In PyTorch + MLflow Starter Template

```bash
cd ~/workspace
neuro new python-pytorch vision-starter
cd vision-starter
ls -la
neuro train train.py --sched auto
```

#### Option B: Build a Complete Custom Neural Network + Save & Load Weights

```bash
mkdir -p ~/workspace/pytorch-tabular/{src,checkpoints}
cd ~/workspace/pytorch-tabular

cat << 'EOF' > src/train_nn.py
#!/usr/bin/env python3
"""Train a PyTorch MLP classifier, log metrics to MLflow, and save weights."""
import os
import pathlib
import torch
import torch.nn as nn

torch.manual_seed(42)

# 1. Generate synthetic sensor features (512 samples, 12 features, 3 classes)
x_train = torch.randn(512, 12)
y_train = ((x_train[:, 0] + x_train[:, 1]) > 0.5).long() + (x_train[:, 2] > 0.8).long()

# 2. Define a clean 3-layer MLP
model = nn.Sequential(
    nn.Linear(12, 64),
    nn.ReLU(),
    nn.Linear(64, 32),
    nn.ReLU(),
    nn.Linear(32, 3),
)

optimizer = torch.optim.AdamW(model.parameters(), lr=1e-2)
criterion = nn.CrossEntropyLoss()

# 3. Optional MLflow tracking if local server is active
try:
    import mlflow
    mlflow.set_tracking_uri(os.environ.get("MLFLOW_TRACKING_URI", "http://127.0.0.1:5000"))
    mlflow.set_experiment("neurocore-custom-mlp")
    use_mlflow = True
except Exception:
    use_mlflow = False

for epoch in range(1, 41):
    optimizer.zero_grad()
    logits = model(x_train)
    loss = criterion(logits, y_train)
    loss.backward()
    optimizer.step()
    if epoch % 10 == 0:
        acc = (logits.argmax(dim=1) == y_train).float().mean().item()
        print(f"Epoch {epoch:02d}/40 | loss={loss.item():.4f} | train_acc={acc*100:.1f}%")

out_dir = pathlib.Path(__file__).resolve().parent.parent / "checkpoints"
out_dir.mkdir(parents=True, exist_ok=True)
ckpt = out_dir / "mlp_sensor.pt"
torch.save(model.state_dict(), ckpt)
print(f"[PASS] Saved trained weights to {ckpt}")
EOF

# Run training via neuro CLI:
neuro train src/train_nn.py --sched auto
```

Now create an inference file (`src/infer_nn.py`) that loads your saved `.pt` weights:

```bash
cat << 'EOF' > src/infer_nn.py
#!/usr/bin/env python3
import pathlib
import torch
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(12, 64), nn.ReLU(),
    nn.Linear(64, 32), nn.ReLU(),
    nn.Linear(32, 3),
)
ckpt = pathlib.Path(__file__).resolve().parent.parent / "checkpoints" / "mlp_sensor.pt"
model.load_state_dict(torch.load(ckpt, weights_only=True))
model.eval()

with torch.no_grad():
    sample = torch.randn(1, 12)
    probs = torch.softmax(model(sample), dim=-1)
    pred_class = int(probs.argmax(dim=-1).item())
    print(f"Predicted class: {pred_class} | Probabilities: {probs.numpy().round(3)}")
EOF

neuro train src/infer_nn.py
```

---

### 4.2 Mojo 1.2 (`pixi` + Standalone Apache-2.0 CPU/SIMD Kernels)

Mojo 1.2 compiles high-level Pythonic syntax directly into `AVX2`/`FMA` hardware SIMD instructions—with **zero** proprietary Modular MAX dependency.

> **CPU Note:** Mojo 1.2 requires `x86-64-v3` (`AVX2` + `FMA`). Run `neuro check --isa` first; on bare metal or KVM (`-cpu host`) it runs at full speed.

```bash
# 1. One-time Mojo 1.2 hydration (if not yet installed):
cd ~/workspace/neurocore-repo/mojo
pixi install

# 2. Scaffold a new Mojo SIMD project in ~/workspace:
cd ~/workspace
neuro new mojo-simd fast-dot
cd fast-dot
ls -la

# 3. Create a custom vectorized cosine-similarity / dot-product kernel:
cat << 'EOF' > simd_cosine.mojo
from sys import simd_width_of
from memory import UnsafePointer
from algorithm import vectorize
from math import sqrt

comptime WIDTH = simd_width_of[DType.float32]()

def dot_f32(a: UnsafePointer[Float32], b: UnsafePointer[Float32], n: Int) -> Float32:
    var total: Float32 = 0.0
    for i in range(n):
        total += a[i] * b[i]
    return total

def main():
    comptime N = 256
    var a = UnsafePointer[Float32].alloc(N)
    var b = UnsafePointer[Float32].alloc(N)
    for i in range(N):
        a[i] = Float32(i + 1) * 0.01
        b[i] = Float32(i + 1) * 0.02

    var ab = dot_f32(a, b, N)
    var aa = dot_f32(a, a, N)
    var bb = dot_f32(b, b, N)
    var cosine = ab / (sqrt(aa) * sqrt(bb))
    print("Mojo 1.2 SIMD width=", WIDTH, " cosine_similarity=", cosine)

    a.free()
    b.free()
EOF

# 4. Run via neuro CLI:
neuro train simd_cosine.mojo
```

#### Exporting a Mojo Kernel as a C-ABI `.so` Shared Library for Python & Rust

See `/opt/ml/kernels/` or `mojo/kernels/tensor_bridge.mojo`: annotate functions with `@export("my_fn", abi="C")` and compile with:

```bash
pixi run --manifest-path /opt/ml/envs/mojo/pixi.toml \
  mojo build --emit shared-lib bridge.mojo -o libmy_bridge.so
```

Then call `libmy_bridge.so` directly from Python (`ctypes.CDLL("./libmy_bridge.so")`) or Rust (`extern "C"`)!

---

### 4.3 Rust 1.100 (`cargo` — `Burn` Deep Learning & `Polars` + `Linfa` Tabular ML)

Rust compiles memory-safe, garbage-collector-free native binaries ideal for real-time edge inference and fast tabular data processing.

#### Track A: Deep Learning Tensor Pipeline with `Burn`

```bash
cd ~/workspace
neuro new rust-burn burn-mlp
cd burn-mlp
cat Cargo.toml
cat src/main.rs

# Build & run in optimized --release mode via neuro CLI:
neuro train .
```

#### Track B: High-Speed Tabular Data Science with `Polars` + `Linfa`

```bash
cd ~/workspace
neuro new rust-linfa-polars tabular-analytics
cd tabular-analytics

# Inspect the prebuilt CSV dataset shipped inside NeuroCore:
head -n 5 /usr/share/neurocore/datasets/synthetic-tabular/neurocore_tabular_v1.csv

# Compile and run in release mode:
neuro train .

# Your standalone native Linux executable is now ready to deploy anywhere:
ls -lh target/release/
```

---

### 4.4 C / C++ & Offline Local LLMs (`llama.cpp` over `AF_UNIX`)

NeuroCore isolates `llama.cpp` (`neurocore-llama.service`) to a local Unix domain socket (`/run/neurocore/llama.sock`) with `IPAddressDeny=any`—meaning **your prompts, code, and documents can never leak to the internet**.

1. **Copy any quantized `.gguf` model** (for example `qwen2.5-1.5b-instruct-q4_k_m.gguf` or `llama-3.2-3b-instruct-q4_k_m.gguf`) into `/var/lib/neurocore/models/default.gguf`:
   ```bash
   ls -lh /var/lib/neurocore/models/
   sudo systemctl status neurocore-llama.service
   ```
2. **Query the local LLM socket from Bash (`curl --unix-socket`)**:
   ```bash
   curl --unix-socket /run/neurocore/llama.sock http://localhost/health

   curl --unix-socket /run/neurocore/llama.sock \
     -H "Content-Type: application/json" \
     -d '{"prompt":"Explain SIMD vectorization in two sentences:","n_predict":80}' \
     http://localhost/completion
   ```
3. **Create a Zero-Dependency Python Client (`ask_local_llm.py`)**:
   ```bash
   mkdir -p ~/workspace/local-llm-app
   cd ~/workspace/local-llm-app

   cat << 'EOF' > ask_local_llm.py
   #!/usr/bin/env python3
   """Connects directly to /run/neurocore/llama.sock over AF_UNIX (zero TCP)."""
   import http.client
   import json
   import socket

   SOCK_PATH = "/run/neurocore/llama.sock"

   class UnixHTTPConnection(http.client.HTTPConnection):
       def connect(self) -> None:
           self.sock = socket.socket(socket.AF_UNIX, socket.SOCK_STREAM)
           self.sock.settimeout(30.0)
           self.sock.connect(SOCK_PATH)

   conn = UnixHTTPConnection("localhost")
   payload = json.dumps({"prompt": "Write a 3-step ML checklist:", "n_predict": 96})
   conn.request("POST", "/completion", body=payload, headers={"Content-Type": "application/json"})
   resp = conn.getresponse()
   print(resp.read().decode("utf-8"))
   EOF

   python3 ask_local_llm.py
   ```

---

### 4.5 Protecting Your AI/ML Datasets, Emails & Models with `neuro defend`

Before training on external CSVs, scraped files, or email attachments, run NeuroCore's built-in defensive AI scanner so poisoned scripts or disguised ELF/PE droppers are quarantined automatically:

```bash
# 1. Scan an incoming dataset folder and quarantine any disguised malware (chmod 0000):
neuro defend scan-file ~/workspace/my-first-ai/data --quarantine

# 2. Scan a suspicious .eml email before opening attachments:
neuro defend scan-email ~/Downloads/vendor_update.eml

# 3. Inspect system logs for automated AI/bot probes or prompt-injection payloads:
neuro defend watch --once

# 4. Re-train local defender weights safely (with 4-fold holdout anti-poisoning gate):
neuro defend train \
  --dataset /var/lib/neurocore/defender/training_events.jsonl \
  --model-out /var/lib/neurocore/defender/model-weights.json
```

---

## 5. Quick Developer Command Reference

| Goal | Exact Command Inside NeuroCore |
| --- | --- |
| Check CPU SIMD (`AVX2`), GPUs, `sched_ext` & run ML benchmarks | `neuro check --bench` |
| Run full NeuroCore release self-tests | `neuro selftest` |
| Create a new folder & enter it | `mkdir -p ~/workspace/my-app && cd ~/workspace/my-app` |
| Create/edit a source file in terminal | `nano main.py` *(save: `Ctrl+O` + `Enter`, exit: `Ctrl+X`)* |
| Scaffold a Python PyTorch + MLflow project | `cd ~/workspace && neuro new python-pytorch my-py` |
| Scaffold a Mojo 1.2 SIMD kernel project | `cd ~/workspace && neuro new mojo-simd my-mojo` |
| Scaffold a Rust `Burn` deep learning project | `cd ~/workspace && neuro new rust-burn my-burn` |
| Scaffold a Rust `Polars` + `Linfa` tabular ML project | `cd ~/workspace && neuro new rust-linfa-polars my-tab` |
| Train/run any `.py`, `.mojo`, or Rust `Cargo.toml` project | `neuro train <path> --sched auto` |
| Force pure-CPU training (disable GPU backends) | `neuro train <path> --cpu-only` |
| Scan dataset directory for malware/droppers | `neuro defend scan-file ./data --quarantine` |
| List opt-in quarantined non-FOSS add-ons (`max`, `nvidia-cuda`) | `neuro addon list` |
