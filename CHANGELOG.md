<!--
SPDX-FileCopyrightText: 2026 NeuroCore OS Contributors
SPDX-License-Identifier: CC-BY-4.0
-->

# NeuroCore Changelog

All notable changes and version updates to **NeuroCore** are documented in this file.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0-alpha.4] - 2026-12-05

### Added
- **Polyglot AI/ML & File-Creation Developer Runbook (`docs/AI_ML_DEVELOPER_RUNBOOK.md`)**:
  step-by-step instructions for creating files/folders inside NeuroCore and building,
  training, evaluating, and deploying AI/ML projects in **Python (`uv` + PyTorch)**,
  **Mojo 1.2 (`pixi` + SIMD)**, **Rust 1.100 (`Burn`, `Polars`, `Linfa`, `Candle`)**,
  and **C++ / `llama.cpp` (`AF_UNIX` GGUF)**.
- **4 new visual architecture charts & diagrams (`docs/diagrams/`)**:
  `05-version-roadmap-chart.svg`, `06-file-structure-diagram.svg`,
  `07-language-ml-workflow-chart.svg`, and `08-file-creation-to-deployment-flow.svg`,
  plus detailed image-by-image explanations across `README.md` and runbooks.
- **Custom VirtualBox VM icon (`branding/source/neurocore-vbox-icon.png`)** and
  dedicated VirtualBox & console login guide (`docs/VIRTUALBOX_LOGIN_AND_ICON_RUNBOOK.md`).

### Changed
- **Unified display branding to `NeuroCore`**: simplified user-visible titles,
  `/usr/lib/os-release`, `/etc/issue`, GRUB2 theme/entries, Plymouth boot splash,
  MOTD, CLI headers, and diagrams to display **NeuroCore** cleanly (removing
  redundant `"OS"` and `"Spark"` display suffixes while preserving all internal
  filesystem paths, package IDs, and license headers).

### Fixed
- **Debian 13 interactive console login**: explicitly included `login`, `apt`,
  `debian-archive-keyring`, `nano`, `less`, `pciutils`, `kbd`, `locales`, and
  `bash-completion` in `mkosi/mkosi.conf.d/10-base-debian13.conf` with a fail-fast
  `/bin/login` verification gate in `mkosi.postinst.chroot` and Check #90 in
  `tests/verify-security-hardening.py`.

## [0.1.0-alpha.3] - 2026-12-03

### Added
- **Autonomous AI Cyber-Defense Shield (`neuro defend`)**: built-in threat log
  classifier (`automated_ai_bot_probe`, `brute_force_auth`, `command_injection_exploit`,
  `privilege_escalation`, `malware_dropper_virus`, `phishing_malware_email`),
  `.eml` email phishing scanner, file/directory malware quarantine (`chmod 0000`
  under `/var/lib/neurocore/quarantine`), anti-poisoning local ML self-trainer
  (`ml-stack/neuro_defender/self_train_defender.py`), and `neurocore-defender.timer`
  dynamic `nftables` IP blocklists (`threat_blocklist_v4` / `threat_blocklist_v6`).
- **OWASP Top 10 (A01–A10) & OWASP LLM Top 10 automated compliance gate** in
  `tests/verify-security-hardening.py`.

## [0.1.0-alpha.2] - 2026-11-28

### Fixed
- **Deterministic UEFI/BIOS `.vdi` & Live `.iso` boot**: fixed `mkosi.repart/00-esp.conf`
  (`CopyFiles=/boot:/`), matched `vmlinuz-<KVER>` with `initrd.img-<KVER>` in
  `packaging/wrap-iso.sh`, added GPT disk UEFI KVM smoke testing in `tests/qemu-smoke.sh`,
  and grouped CodeQL action updates in `.github/dependabot.yml`.

## [0.1.0-alpha.1] - 2026-11-21

### Added
- **Declarative Debian 13.7 "Trixie" image builder (`mkosi/`)** with explicit
  `core-libre` (strictly Debian `main`, zero `non-free-firmware`) and
  `baremetal-foss` (`main` + `non-free-firmware` + Mesa/Intel OpenCL) profiles.
- **Custom Linux 6.18 LTS kernel pipeline (`kernel/`)** with `CONFIG_RUST=y`,
  `CONFIG_SCHED_CLASS_EXT=y`, cross-vendor DRM/KFD drivers, Zstd SquashFS,
  CLUT224 boot logo injection, `neurocore_telemetry.ko` out-of-tree Rust kernel
  module, and `neurocore-next` Linux 7.3+ tracking fragment (`CONFIG_NOVA_CORE`).
- **Dual-Rust toolchain layout**: system Debian `rustc 1.85` reserved for
  reproducible kernel builds; pinned `Rust 1.100.0` workspace (`rust/`) for
  `neuro` CLI, `neurocore-daemon` (Unix sockets + `iceoryx2` tensor IPC), and
  `neuro-bench` (Burn, Polars, Linfa, Candle).
- **Standalone Mojo 1.2.0 CPU/SIMD kernels (`mojo/`)** using Mojo 1.2 syntax
  (`def`, `comptime`, `@export` C-ABI bridge) isolated from Modular MAX.
- **Integrated `pixi` + `uv` ML stack (`ml-stack/`)** covering PyTorch 2.15.0,
  Transformers, scikit-learn, MLflow 3.18.0, JupyterLab, `llama.cpp v1.0.0`
  dynamic backends over `/run/neurocore/llama.sock`, MIT-licensed Fashion-MNIST,
  and CC0-1.0 synthetic tabular benchmark data.
- **Dark-adapted 5-surface branding pipeline (`branding/`)** compiling the
  penguin-and-gear emblem and 30-frame animated GIF into `logo_linux_clut224.ppm`,
  GRUB2 theme (`#0b0f14` / `#22c55e`), Plymouth animated splash, FreeDesktop
  `hicolor` icons, and true-color TTY/MOTD banners.
- **Reproducible packaging & supply-chain assurance (`packaging/`, `tests/`,
  `.github/workflows/`)**: tri-mode hybrid BIOS/UEFI ISO, VirtualBox `.vdi`,
  QEMU `.qcow2`, GPLv2 Section 3 CCS archive, REUSE 3.3 lint, Syft SPDX/CycloneDX
  SBOMs with license policy gate, Grype CVE scan, and keyless Sigstore signing.
