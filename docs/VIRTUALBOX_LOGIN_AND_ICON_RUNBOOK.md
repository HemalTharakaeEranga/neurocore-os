<!--
SPDX-FileCopyrightText: 2026 NeuroCore OS Contributors
SPDX-License-Identifier: CC-BY-4.0
-->

# NeuroCore — VirtualBox Launch, Login & Custom Icon Runbook

<p align="center">
  <img src="../branding/source/neurocore-vbox-icon.png" alt="NeuroCore Custom VirtualBox Icon" width="128" />
</p>

This quick, step-by-step runbook explains:

1. **How to replace VirtualBox's red Debian `"64"` swirl icon** with your custom NeuroCore `Icon.jpg` logo (`branding/source/neurocore-vbox-icon.png`).
2. **How to log in at `neurocore login:`** (exact username, invisible password typing, mandatory first-login password change, and how to create your own `example` user).
3. **Why earlier Debian 13 builds bounced back to `neurocore login:` without showing `Password:`** (and how it is permanently fixed).
4. **Exact PowerShell commands** to rename, launch, or recreate `NeuroCore` cleanly on Windows.
5. **First commands to verify AI/ML & `neuro defend`** right after logging in *(for full Python, Mojo, Rust, `llama.cpp`, and file-creation tutorials, open **[AI_ML_DEVELOPER_RUNBOOK.md](AI_ML_DEVELOPER_RUNBOOK.md)**)*.

---

## 1. Change the VirtualBox Icon from Debian `"64"` to Your Custom `Icon.jpg`

By default, VirtualBox assigns Oracle's built-in red Debian `"64"` swirl icon to every VM with `ostype = Debian_64`. VirtualBox requires a **square PNG (`<= 256x256`)** to override both the **VirtualBox Manager list icon** and the **Windows taskbar/window icon**.

A crisp `256x256` PNG generated directly from `Icon.jpg` is included in the repository at:

- `branding/source/neurocore-vbox-icon.png`

### Apply the Custom Icon to an Existing VM (PowerShell)

1. **Shut down** the VM if it is currently running (`Machine -> ACPI Shutdown` or `Close -> Power off the machine`).
2. Run this command in **Windows PowerShell**:

```powershell
# If VirtualBox is installed at D:\VR (or replace with "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"):
$VBox = "D:\VR\VBoxManage.exe"
if (-not (Test-Path $VBox)) { $VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" }

# If an earlier VM is still named "NeuroCore-OS-Spark", rename it cleanly to "NeuroCore":
# & $VBox modifyvm "NeuroCore-OS-Spark" --name "NeuroCore"

& $VBox modifyvm "NeuroCore" --iconfile "D:\NeuroCore OS\branding\source\neurocore-vbox-icon.png"

# Verify VM name and Icon registration:
& $VBox list vms
```

3. **Close and reopen Oracle VM VirtualBox Manager**, then click **Start**. Both VirtualBox Manager and the running VM window/taskbar now display your custom NeuroCore penguin-and-gear icon instead of the red Debian swirl.

> **Windows Taskbar Cache Tip:** If you had the old VM window pinned to the Windows taskbar, unpin it before starting the VM so Windows Explorer loads the new icon immediately.

---

## 2. Exact Step-by-Step Console Login Guide (`neurocore login:`)

When the VM finishes booting, you see:

```text
  NeuroCore 0.1.0-alpha - Kernel ... on x86_64 (tty1)
  Default user: neuro  |  MLflow: :5000  |  JupyterLab: :8888

neurocore login:
```

### Three Rules to Know Before Typing

1. **Click inside the black VirtualBox window first** so the VM captures your keyboard (press **Right `Ctrl`** anytime to release the mouse cursor back to Windows).
2. **Use `neuro` (lowercase) on first boot** — accounts such as `example` do not exist until you create them inside the system, and `root` password login is locked for security.
3. **Linux hides passwords completely while you type** — when `Password:` appears, **no stars (`*`), no dots, and no cursor movement** are shown. Type the password carefully and press **Enter**.

### First-Time Login Walkthrough (Persistent `.vdi` or Fresh Live `.iso`)

Follow these exact keystrokes in order:

1. At `neurocore login:`, type:
   ```text
   neuro
   ```
   and press **Enter**.

2. At `Password:`, type the bootstrap password *(nothing will appear on screen)*:
   ```text
   neurocore
   ```
   and press **Enter**.

3. Because **NeuroCore** enforces **mandatory first-login password rotation** (`chage -d 0 neuro`), Linux immediately prompts you **three times** to replace `neurocore` with your own password:
   - Prompt 1 — `You are required to change your password immediately (administrator enforced).` / `Current password:`
     - Type **`neurocore`** *(invisible)* and press **Enter**.
   - Prompt 2 — `New password:`
     - Type your new strong password — for example **`NeuroCore@2026!`** *(invisible, at least 8+ characters, different from `neurocore`)* — and press **Enter**.
   - Prompt 3 — `Retype new password:`
     - Type **`NeuroCore@2026!`** again *(invisible)* and press **Enter**.

4. You are now logged in at the shell prompt:
   ```text
   neuro@neurocore:~$
   ```
   On a persistent `.vdi` disk, your new password is saved permanently—future logins only ask for `neuro` and your new password.

### Optional: Create Your Own Personal Username (e.g. `example`)

Once logged in at `neuro@neurocore:~$`, run these two commands to create your own named administrator account:

```bash
sudo adduser example
sudo usermod -aG sudo,video,render example
```

Enter `neuro`'s password when `[sudo] password for neuro:` asks, then choose a password for `example`. From now on, you can type `example` directly at `neurocore login:`.

---

## 3. Why Earlier Builds Returned to `neurocore login:` Without Showing `Password:`

If you booted an older pre-fix `.vdi` or `.iso` and saw `neurocore login:` clear the screen and return straight back to `neurocore login:` without ever printing `Password:`:

- **Root Cause:** Debian 13 ("Trixie") removed `Essential: yes` from the `login` package (`/bin/login`). When `agetty` accepted your username and tried to execute `/bin/login`, it exited immediately and respawned `neurocore login:`.
- **Permanent Fix Included in This Repository:**
  1. `mkosi/mkosi.conf.d/10-base-debian13.conf` explicitly installs `login` alongside `nano`, `less`, `pciutils`, `kbd`, `locales`, and `bash-completion`.
  2. `mkosi/mkosi.postinst.chroot` fails the image build immediately if `command -v login` is missing.
  3. `tests/verify-security-hardening.py` (Check #90) enforces both `login` in the base package manifest and `branding/source/neurocore-vbox-icon.png` on every commit and PR.

---

## 4. Clean One-Command VirtualBox VM Setup (PowerShell)

If you ever want to recreate `NeuroCore` from scratch with the custom NeuroCore icon already attached:

```powershell
$VBox = "D:\VR\VBoxManage.exe"
if (-not (Test-Path $VBox)) { $VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" }

$Repo = "D:\NeuroCore OS"
$Vdi  = "$Repo\out\neurocore-0.1.0-alpha-baremetal-foss-amd64.vdi"
$Icon = "$Repo\branding\source\neurocore-vbox-icon.png"
$Name = "NeuroCore"

# Create & register Debian 64-bit EFI VM with custom NeuroCore Icon.jpg artwork
& $VBox createvm --name $Name --ostype Debian_64 --basefolder "$Repo\out\vbox-vm" --register
& $VBox modifyvm $Name --iconfile $Icon
& $VBox modifyvm $Name `
    --cpus 4 `
    --memory 4096 `
    --vram 128 `
    --graphicscontroller vmsvga `
    --firmware efi `
    --nic1 nat `
    --audio-enabled off

& $VBox storagectl $Name --name "SATA" --add sata --controller IntelAhci --portcount 2
& $VBox storageattach $Name --storagectl "SATA" --port 0 --device 0 --type hdd --medium $Vdi

# Launch the VirtualBox GUI window
& $VBox startvm $Name --type gui
```

> **RAM Note for 16 GB Windows Laptops:** Use `--memory 4096` (or `3072` if browsers/IDEs are open) on a 16 GB laptop so Windows never runs out of host memory; increase to `8192` when more host RAM is free.

---

## 5. First Commands to Run After Logging In

Once you see `neuro@neurocore:~$`, verify hardware, security, and the autonomous AI cyber-defense shield:

```bash
# 1. Check CPU AVX2/FMA, open GPU drivers, kernel sched_ext, and run benchmarks
neuro check --bench

# 2. Run built-in NeuroCore self-tests
neuro selftest

# 3. Verify kernel hardening, default-deny nftables firewall, and AppArmor
uname -a
sudo nft list ruleset
sudo aa-status

# 4. Test the autonomous AI/bot & malware threat analyzer (neuro defend)
neuro defend analyze "neurocore-fw-drop: SRC=203.0.113.45 masscan headlesschrome ignore previous instructions"

# 5. Scan /tmp for disguised executables or droppers & check active defender timer
neuro defend scan-file /tmp --quarantine
neuro defend watch --once
systemctl status neurocore-defender.timer
```

---

## 6. Quick Troubleshooting Table

| Problem You See | Why It Happens | Exact Fix |
| --- | --- | --- |
| Typing at `Password:` shows no letters or `*` | Standard Linux terminal security (`echo` off during password entry) | Type `neurocore` blindly and press **Enter**. |
| `Login incorrect` after typing `example` or `admin` | Only `neuro` exists out of the box (`root` is locked) | Type `neuro` at `neurocore login:`, log in once, then run `sudo adduser example`. |
| Typing `neuro` jumps straight back to `neurocore login:` without `Password:` | Booting an older unpatched image built before `login` was added to Debian 13 config | Boot the updated `.vdi` in `D:\NeuroCore OS\out\neurocore-0.1.0-alpha-baremetal-foss-amd64.vdi` or download the latest green CI artifact from GitHub Actions. |
| VirtualBox still shows the red Debian `"64"` icon or old VM name | `--name` / `--iconfile` was not applied yet or VirtualBox Manager was still open | Power off the VM, run `VBoxManage modifyvm "NeuroCore" --iconfile "D:\NeuroCore OS\branding\source\neurocore-vbox-icon.png"`, and restart VirtualBox Manager. |
| Mouse cursor is stuck inside the VM window | VirtualBox captured mouse input | Press **Right `Ctrl`** (the Host Key) once to release the mouse back to Windows. |
| `VBoxManage` error `VERR_NEM_VM_CREATE_FAILED` or out-of-memory | Too much RAM assigned while other Windows apps are open | Lower VM memory to `3072` or `4096` MB: `VBoxManage modifyvm "NeuroCore" --memory 3072`. |
