<!--
SPDX-FileCopyrightText: 2026 NeuroCore OS Contributors
SPDX-License-Identifier: CC-BY-4.0
-->

<p align="center">
  <img src="Icon.jpg" alt="NeuroCore Logo" width="190" />
</p>

<h1 align="center">NeuroCore</h1>

<p align="center">
  <strong>Hardened, Free &amp; Open-Source Polyglot AI &amp; ML Platform (Current Release: <code>v0.1.0-alpha.4</code>)</strong><br />
  Debian 13.7 "Trixie" · Custom Linux 6.18 LTS (<code>CONFIG_RUST=y</code> + <code>sched_ext</code>) · Mojo 1.2 · Rust 1.100 ML · PyTorch 2.15 + MLflow · Local <code>llama.cpp</code> · Eclipse <code>iceoryx2</code> · Autonomous <code>neuro defend</code> Shield
</p>

<p align="center">
  <a href="https://github.com/HemalTharakaeEranga/neurocore-os/actions/workflows/security-audit.yml"><img src="https://github.com/HemalTharakaeEranga/neurocore-os/actions/workflows/security-audit.yml/badge.svg" alt="Security Audit &amp; Hardening Gate" /></a>
  <a href="https://github.com/HemalTharakaeEranga/neurocore-os/actions/workflows/reuse-and-sbom.yml"><img src="https://github.com/HemalTharakaeEranga/neurocore-os/actions/workflows/reuse-and-sbom.yml/badge.svg" alt="REUSE 3.3 &amp; SBOM Policy" /></a>
  <a href="https://github.com/HemalTharakaeEranga/neurocore-os/actions/workflows/ci-build-test.yml"><img src="https://github.com/HemalTharakaeEranga/neurocore-os/actions/workflows/ci-build-test.yml/badge.svg" alt="CI Build &amp; KVM Boot Test" /></a>
  <a href="https://github.com/HemalTharakaeEranga/neurocore-os/actions/workflows/release-iso.yml"><img src="https://github.com/HemalTharakaeEranga/neurocore-os/actions/workflows/release-iso.yml/badge.svg" alt="Release ISO, VDI &amp; QCOW2" /></a>
</p>

---

**NeuroCore** pairs **Debian 13.7 "Trixie"** (`glibc 2.41`) with a custom-compiled, KSPP-hardened **Linux 6.18 LTS** kernel (`CONFIG_RUST=y`, `CONFIG_SCHED_CLASS_EXT=y`), declarative **mkosi** image generation, dual-toolchain Rust support, standalone Apache-2.0 **Mojo 1.2.0** CPU/SIMD kernels, cross-vendor open GPU compute (**Mesa Vulkan 1.4 / RADV / ANV / NVK / Rusticl**, **ROCm 10.x** open user space, **Intel NEO**), **Burn / Polars / Linfa / Candle**, **PyTorch 2.15.0 + MLflow 3.18.0**, **llama.cpp v1.0.0** over Unix domain sockets, lock-free **Eclipse iceoryx2** zero-copy tensor IPC, and the built-in **`neuro defend`** autonomous cyber-defense shield.

## Complete Runbook & Guide Navigation

| Guide / Runbook | What You Will Learn Inside |
| --- | --- |
| **[docs/AI_ML_DEVELOPER_RUNBOOK.md](docs/AI_ML_DEVELOPER_RUNBOOK.md)** | **AI & ML Developer Guide:** How to create folders/files (`mkdir`, `nano`, heredoc, `neuro new`), understand the full `/` and `~/workspace/` file tree, and build AI/ML projects in **Python**, **Mojo**, **Rust**, and **C++ / `llama.cpp`**. |
| **[docs/VIRTUALBOX_LOGIN_AND_ICON_RUNBOOK.md](docs/VIRTUALBOX_LOGIN_AND_ICON_RUNBOOK.md)** | **VirtualBox, Login & Custom Icon Guide:** How to apply your `Icon.jpg` VM icon (`--iconfile`), log in at `neurocore login:` (`neuro` / `neurocore` invisible password entry & rotation), and create your own user. |
| **[docs/RUNBOOK.md](docs/RUNBOOK.md)** | **Operator, Build & Roadmap Runbook:** Git/GitHub workflow, downloading or building `.iso`/`.vdi` images, bootable USB laptop setup, SSH loopback tunnels, `neuro defend`, and version roadmap. |
| **[docs/BUILDING_WSL2.md](docs/BUILDING_WSL2.md)** | **WSL2 Local Build Guide:** Building kernels, `mkosi` disk images, and ISOs locally on Windows + WSL2. |
| **[docs/SECURITY_ARCHITECTURE.md](docs/SECURITY_ARCHITECTURE.md)** | **Security Architecture & Audit Log:** 90-check KSPP, `nftables`, AppArmor, systemd sandboxing, and OWASP Top 10 / LLM Top 10 controls. |
| **[CHANGELOG.md](CHANGELOG.md)** | **Release Changelog:** Detailed record of every delivered revision (`v0.1.0-alpha.1` through `v0.1.0-alpha.4`). |

---

## 1. NeuroCore System Architecture

![NeuroCore System Architecture](docs/diagrams/01-system-architecture.jpg)

### Image Explanation — 5-Tier Architecture (`01-system-architecture.jpg`)

1. **Tier 1 — AI & ML Compute & Studio Layer:** Runs your workloads across four first-class open-source stacks: standalone **Mojo 1.2** (`AVX2`/`FMA` SIMD), **Rust ML** (`Burn`, `Polars`, `Linfa`, `Candle`), **Python ML Studio** (`PyTorch 2.15`, `MLflow`, `JupyterLab`), and **Local LLM** (`llama.cpp` over `AF_UNIX`).
2. **Tier 2 — Supervisor & Zero-Copy IPC:** The `neuro` CLI orchestrates scaffolding, training, benchmarks, and threat scans, while unprivileged `neurocore-daemon` coordinates lock-free **Eclipse `iceoryx2`** shared-memory tensor channels without TCP serialization overhead.
3. **Tier 3 — Autonomous Defense & Security Layer:** `neuro defend` classifies human vs. automated AI/bot attacks, quarantines disguised malware (`chmod 0000`), and updates dynamic `nftables` blocklists alongside default-deny firewalling, AppArmor `enforce` profiles, `seccomp`, locked `root`, and disabled SSH.
4. **Tier 4 — Custom Linux 6.18 LTS Kernel + Debian 13 "Trixie":** Provides `CONFIG_RUST=y` (`neurocore_telemetry.ko`), `sched_ext` AI-aware scheduling, KSPP memory/LSM hardening (`Landlock`, `Lockdown`, `Yama`), and `cgroup v2` (`neurocore.slice`) isolation.
5. **Tier 5 — Hardware & Virtualization Targets:** Boots identically on **VirtualBox & QEMU/KVM** (`.vdi` / `.qcow2`), **USB & Bare-Metal Laptops** (hybrid BIOS/UEFI `.iso`), and open **Vulkan / ROCm / Intel NEO / AVX2** compute backends.

---

## 2. Version Updates & Multi-Release Roadmap (`v0.1.0` → `v1.0.0 LTS`)

![NeuroCore Version Updates & Multi-Release Roadmap Chart](docs/diagrams/05-version-roadmap-chart.svg)

### Image Explanation — Version Updates & Roadmap Chart (`05-version-roadmap-chart.svg`)

- **Top Panel (4 Completed `v0.1.0-alpha` Milestone Updates):** Shows the four incremental releases already delivered and verified on `main`:
  - **`v0.1.0-alpha.1` (Core Platform & ML Stack):** Debian 13.7 + Linux 6.18 LTS (`CONFIG_RUST=y`, `sched_ext`), Mojo 1.2, Rust 1.100, PyTorch 2.15 + MLflow 3.18, `llama.cpp`, and `iceoryx2`.
  - **`v0.1.0-alpha.2` (UEFI/BIOS Boot & Packaging):** Deterministic GPT ESP `.vdi` boot, matched `vmlinuz`/`initrd` Live `.iso`, 5-surface dark branding, and dual-firmware KVM boot CI gates.
  - **`v0.1.0-alpha.3` (Autonomous AI Cyber Shield):** `neuro defend` log/email/malware analyzer, `chmod 0000` quarantine vault, anti-poisoning local ML trainer, dynamic `nftables` blocklists, and OWASP Top 10 + LLM Top 10 verification.
  - **`v0.1.0-alpha.4` (NeuroCore UX & Dev Studio — Current):** Debian 13 interactive `login` + `apt` + `nano`/`less`, custom VirtualBox `Icon.jpg` VM icon, unified **NeuroCore** naming, and complete multi-language AI/ML & file-creation runbooks (`90/90` hardening checks passing).
- **Bottom Panel (6-Stage Release Plan & Readiness Bars):** Tracks engineering readiness across upcoming milestones from **`v0.1.0-alpha` (100% Released)** through **`v1.0.0 LTS`**:

| Release Version | Status | Readiness | Planned Features & Engineering Milestones |
| --- | --- | --- | --- |
| **`v0.1.0-alpha`** (`alpha.1`–`alpha.4`) | **Released** | **100%** | Hardened Debian 13.7 + Linux 6.18 LTS, Python/Mojo/Rust/`llama.cpp` core, `iceoryx2`, `neuro defend` v1, hybrid `.iso` + persistent `.vdi`/`.qcow2`, 90-check OWASP/KSPP audit. |
| **`v0.2.0-beta`** | **Next Milestone** | **60%** | Interactive bare-metal disk installer (TUI + Calamares GUI), optional pre-hydrated offline `uv` + `pixi` runtime bundle, verified dataset checksum registry. |
| **`v0.3.0-beta`** | Planned | **40%** | Full `ARM64` (`aarch64` Neoverse/SBC) image parity, automated Vulkan/ROCm WGPU backend tuning for `Burn` & `llama.cpp`, integrated ONNX Runtime. |
| **`v0.4.0-rc1`** | Planned | **25%** | UEFI Secure Boot signed Shim + Unified Kernel Images (UKI), LUKS2 TPM2-bound encrypted model/dataset partitions, signed `neuro defend` rule sync. |
| **`v0.5.0-rc2`** | Planned | **15%** | Zero-trust WireGuard multi-node training mesh, distributed PyTorch DDP & Rust tensor ring orchestration, OpenTelemetry GPU/scheduler observability. |
| **`v1.0.0 LTS`** | Production Target | **10%** | 3-Year Long-Term Support, Linux 7.x Rust `NOVA` GPU driver parity, air-gapped enterprise AI studio ISO, CIS & SLSA Level 3 attestation. |

---

## 3. How AI & ML Work Inside NeuroCore

![How AI & ML Work Inside NeuroCore](docs/diagrams/04-ai-ml-workflow.jpg)

### Image Explanation — Polyglot Runtime & Zero-Copy Dataflow (`04-ai-ml-workflow.jpg`)

- **Inputs & Projects (Left):** Built-in MIT Fashion-MNIST and CC0 tabular datasets (`/usr/share/neurocore/datasets/`) combine with `neuro new` project templates (`mojo-simd`, `rust-burn`, `rust-linfa-polars`, `python-pytorch`).
- **Polyglot Runtimes & Zero-Copy IPC (Center):** Python (`uv`), Rust (`1.100`), Mojo (`1.2`), and `llama.cpp` (`v1.0`) share tensors across lock-free **Eclipse `iceoryx2`** shared memory supervised by `neurocore-daemon` and protected by `neuro defend`, scheduled over CPU `AVX2` and open Vulkan/ROCm/Intel GPUs via Linux 6.18 `sched_ext` + `cgroup v2`.
- **Loopback Studio & Quarantined Add-Ons (Right):** **MLflow (`127.0.0.1:5000`)** and **JupyterLab (`127.0.0.1:8888`)** remain locked strictly to loopback (`IPAddressAllow=localhost`), while non-FOSS add-ons (`max`, `nvidia-cuda`) stay isolated until explicitly enabled by the user.

---

## 4. Programming Languages for AI & ML in NeuroCore

![NeuroCore Programming Languages for AI & ML Chart](docs/diagrams/07-language-ml-workflow-chart.svg)

### Image Explanation — Multi-Language Stack & Suitability Chart (`07-language-ml-workflow-chart.svg`)

- **4 Native Language Cards (Top):** Compares file types, package managers, libraries, and exact CLI commands for **Python 3.12+ (`uv`)**, **Mojo 1.2 (`pixi`)**, **Rust 1.100 (`cargo`)**, and **C++ / `llama.cpp` (`AF_UNIX`)**.
- **Quantitative Suitability Bars (Bottom):** Shows at a glance when to choose each language inside NeuroCore:
  - **Python (`98%` Rapid Research):** Deep learning training (`PyTorch 2.15`), `Transformers`, `scikit-learn`, `JupyterLab`, and `MLflow`.
  - **Mojo (`97%` Raw CPU SIMD):** Custom vectorized `AVX2`/`FMA` tensor math and `@export` C-ABI `.so` bridges.
  - **Rust (`99%` Memory-Safe Deploy / `96%` Tabular ETL):** Standalone zero-GC inference binaries (`Burn`, `Candle`) and fast `Polars` + `Linfa` CSV/Parquet pipelines.
  - **`llama.cpp` (`98%` Private Local LLM):** Offline 4-bit/8-bit `.gguf` chat, code assistance, and embeddings over `/run/neurocore/llama.sock`.
- Full copy-pasteable code tutorials for all 4 languages are in **[docs/AI_ML_DEVELOPER_RUNBOOK.md](docs/AI_ML_DEVELOPER_RUNBOOK.md)**.

---

## 5. System & AI/ML Project File Structure

![NeuroCore System & AI/ML File Structure Diagram](docs/diagrams/06-file-structure-diagram.svg)

### Image Explanation — Directory Tree Layout (`06-file-structure-diagram.svg`)

- **Left Tree (`/` System Root):** Separates read-only/system-managed boot files (`/boot`, `/efi`), security rules (`/etc/neurocore`, `/etc/nftables.conf`, `/etc/apparmor.d`), core binaries & templates (`/usr/local/bin/neuro`, `/usr/share/neurocore/{templates,datasets}`), isolated ML toolchains (`/opt/ml/envs/{python-ml,mojo}`), persistent weights/databases (`/var/lib/neurocore/{models,mlflow,defender,quarantine}`), and RAM-backed sockets (`/run/neurocore/{daemon.sock,llama.sock,iceoryx2}`).
- **Right Tree (`/home/neuro/` User Home):** Shows `~/notebooks/` for JupyterLab and `~/workspace/` containing clean per-language project layouts (`train.py` + `checkpoints/`, `pixi.toml` + `main.mojo`, `Cargo.toml` + `src/main.rs`, and `AF_UNIX` local LLM clients).

---

## 6. How to Create Files & Run an AI/ML Project Step-by-Step

![NeuroCore Step-by-Step File Creation to AI/ML Execution Flow](docs/diagrams/08-file-creation-to-deployment-flow.svg)

### Image Explanation — 6-Step Developer Workflow (`08-file-creation-to-deployment-flow.svg`)

1. **Create Folder:** `cd ~/workspace && neuro new python-pytorch iris-ai` (or `mkdir -p ~/workspace/custom-ai/src`).
2. **Create & Edit Files:** Edit interactively with `nano train.py` (`Ctrl+O` save, `Ctrl+X` exit) or write files directly via `cat << 'EOF' > model.py`.
3. **Scan Data & Check Hardware:** Verify SIMD/GPUs with `neuro check` and scan external datasets with `neuro defend scan-file ./data --quarantine`.
4. **Train Model:** Launch `neuro train train.py --sched auto` (works seamlessly on `.py`, `.mojo`, or Rust `Cargo.toml` directories).
5. **Evaluate & Track:** Inspect metrics in **MLflow (`127.0.0.1:5000`)** and **JupyterLab (`127.0.0.1:8888`)** over an encrypted SSH tunnel.
6. **Deploy Locally:** Ship a native Rust `--release` binary, Mojo `.so` C-ABI library, or local `AF_UNIX` / `iceoryx2` service.

---

## 7. Deterministic Build & 90-Check Security Pipeline

![NeuroCore Deterministic Build & Security Pipeline](docs/diagrams/02-build-pipeline.jpg)

### Image Explanation — 5-Stage Build & Verification Pipeline (`02-build-pipeline.jpg`)

1. **Stage 1 (`Source Repo`):** DCO-signed commits on `main`, FSFE REUSE 3.3 licensing, and 40-char SHA-pinned GitHub Actions.
2. **Stage 2 (`Core Build`):** `make branding` (5 dark visual surfaces from `Icon.jpg`/`Icon.gif`), `make rust-tools` (Rust `1.100`), GPG-verified `make kernel` (Linux `6.18 LTS` + Rust `.ko`), and `make ml-stack`.
3. **Stage 3 (`Declarative Image`):** `mkosi` builds clean Debian 13.7 root filesystems (`baremetal-foss` or `core-libre`) with `nftables`, `sysctl`, and `AppArmor` hardening overlays.
4. **Stage 4 (`Artifacts & Images`):** Outputs reproducible tri-mode BIOS/UEFI `.iso`, VirtualBox `.vdi`, QEMU `.qcow2`, and GPLv2 source archives.
5. **Stage 5 (`Security & CI Gates`):** Enforces the 90-check OS & OWASP hardening gate, Syft SPDX/CycloneDX SBOM license gate, Grype/Trivy/CodeQL scans, dual BIOS+UEFI KVM boot tests, and keyless Sigstore provenance.

---

## 8. How to Install & Use NeuroCore (5-Step User Journey)

![How to Install & Use NeuroCore — User Journey](docs/diagrams/03-user-onboarding-journey.svg)

### Image Explanation — 5-Step Onboarding Flow (`03-user-onboarding-journey.svg`)

1. **Get Image:** Download the prebuilt release artifact from GitHub Actions (`.vdi`, `.iso`, `.qcow2`) or build locally in WSL2/Linux, and verify `SHA256SUMS`.
2. **Choose Target:** Attach the persistent `.vdi` in **VirtualBox** (with `--iconfile branding/source/neurocore-vbox-icon.png`) or flash the hybrid `.iso` to an 8 GB+ USB stick with Rufus (`DD` mode).
3. **Hardened Boot:** Boot through GRUB2 -> Plymouth into `neurocore login:`, enter `neuro` / `neurocore` *(password typing is invisible)*, and complete mandatory first-login password rotation.
4. **Verify & Build:** Run `neuro check --bench`, `neuro selftest`, `cd ~/workspace && neuro new mojo-simd demo`, and `neuro train`.
5. **Secure Studio:** Open **MLflow (`:5000`)** and **JupyterLab (`:8888`)** from your host browser through an Ed25519 SSH loopback tunnel (`docs/RUNBOOK.md § 3.7`).

---

## Two-Tier FOSS Build Profiles

| Profile | Debian Repos | Included Stack | Quarantined Add-Ons |
| --- | --- | --- | --- |
| `core-libre` | `main` only (zero `non-free-firmware`) | Standalone Apache-2.0 Mojo 1.2 CPU/SIMD, Burn, Polars, Linfa, Candle, PyTorch CPU, `llama.cpp` CPU/Vulkan (Lavapipe), MLflow, JupyterLab, `neuro defend` | Modular MAX, NVIDIA CUDA, vendor firmware blobs |
| `baremetal-foss` (default) | `main`, `non-free-firmware` | Everything in `core-libre` + redistributable GPU microcode blobs, Mesa RADV/ANV/NVK/Rusticl, open ROCm 10.x (excluding AMD `proprietary/`), MIT Intel Compute Runtime | Modular MAX (`neuro addon enable max`), NVIDIA CUDA (`neuro addon enable nvidia-cuda`) |

### Local Build Targets (WSL2 / Debian / Ubuntu)

```bash
make doctor          # Verify host tools (Debian/Ubuntu or WSL2)
make security-audit  # Run 90-check OS + OWASP audit, SBOM & AI defender self-tests
make branding        # Generate dark-adapted CLUT224, GRUB2, Plymouth, and hicolor icons
make rust-tools      # Compile neuro, neurocore-daemon, and neuro-bench (Rust 1.100)
make kernel          # Fetch, verify, patch, and build Linux 6.18 LTS + Rust .ko
make ml-stack        # Fetch MIT Fashion-MNIST and generate CC0 synthetic tabular data
make image           # Build declarative mkosi disk image (PROFILE=baremetal-foss or core-libre)
make iso vdi qcow2   # Package reproducible tri-mode BIOS/UEFI ISO, VirtualBox .vdi, QEMU .qcow2
make sbom            # Validate Syft SPDX/CycloneDX SBOM against profile license policy
make gpl-sources     # Collect GPLv2 Section 3 Complete Corresponding Source archive
make verify          # Run headless QEMU/KVM BIOS + UEFI smoke tests
```

## Licensing & Governance

NeuroCore adheres to **FSFE REUSE 3.3** (`reuse lint`). See [LICENSE](LICENSE), [LICENSING.md](LICENSING.md), [REUSE.toml](REUSE.toml), [TRADEMARKS.md](TRADEMARKS.md), [CONTRIBUTING.md](CONTRIBUTING.md), [GOVERNANCE.md](GOVERNANCE.md), [SECURITY.md](SECURITY.md), and [CHANGELOG.md](CHANGELOG.md).
