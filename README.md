<!--
 Copyright (c) 2025 innodisk Corp.
 
 This software is released under the MIT License.
 https://opensource.org/licenses/MIT
-->

# iQ-Meta

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="doc/images/iq-meta-badge-white.svg">
    <img src="doc/images/iq-meta-badge.svg" alt="iQ META" width="180">
  </picture>
</p>

<h2 align="center"><em>Configure, Build, Flash, Boot.</em></h2>

<h3 align="center">It helps developers bring up Innodisk Qualcomm Dragonwing platforms faster, with a ready-to-build Yocto BSP layer, kas build configurations and flashing guides for QCS9075 and QCS8275 modules and EVKs.</h3>

- [iQ-Meta](#iq-meta)
- [Overview](#overview)
- [Quick start](#quick-start)
- [Latest release](#latest-release)
- [Requirements](#requirements)
- [Build Image](#build-image)
- [Flash Image](#flash-image)
  - [CDT file for exmp-q801 / exmp-q802](#cdt-file-for-exmp-q801--exmp-q802)
- [Development](#development)
- [FAQ](#faq)
- [Reference](#reference)

# Overview
This repository provides the BSP for the following platforms, which are based on [Qualcomm yocto](https://github.com/quic-yocto/qcom-manifest) :

| Machine | Platform Description | Current Position |
|---------|----------------------|------------------|
| `exmp-q911` | QCS9075 COM-HPC Mini module | Main DVT platform baseline |
| `iq-9075-evk` | RB8 / QCS9075 EVK | Reference evaluation baseline |
| `exmp-q801` | QCS8275 COM-HPC Mini module, 4 PMICs | Main EVT platform baseline |
| `exmp-q802` | QCS8275 COM-HPC Mini module, 2 PMICs (lite SKU of `exmp-q801`) | EVT platform variant |
| `iq-8275-evk` | RB4 / QCS8275 EVK | Reference evaluation baseline |

# Quick start
```bash
# 1. Put this layer next to your workspace (see Build Image for other ways to obtain it)
git clone <this-repository> meta-innodisk-iq
# 2. Build the image for a machine (here: exmp-q911)
kas-container build meta-innodisk-iq/kas/exmp-q911.yml:meta-innodisk-iq/kas/distro-sota.yml
# 3. Flash the result, see "Flash Image"
```

# Latest release
| [Version](doc/VERSION.md) | Date | Status | Description |
|---------|------|:------:|-------------|
| [v2.6.2](../../releases/tag/2.6.2) | 2026-12-30 | ✅ | First-boot password for `innodisk` (root locked), UFS/eMMC partition folders in qcomflash, intel ice LAN card, CVE fixes. |
| [v2.6.0](../../releases/tag/2.6.0) | 2026-12-04 | ✅ | Upgrade to QLI2.1. |
| [v2.5.1](../../releases/tag/2.5.1) | 2026-10-29 | ✅ | Fix inno-daemon ethernet up missing issue, ubuntu image build refinement. |

✅ Released · 🚧 Developing

> Test reports of each release and machine are listed in [Test Reports](doc/VERSION.md#test-reports).

<details>
<summary>Earlier releases</summary>

| [Version](doc/VERSION.md) | Date | Status | Description |
|---------|------|:------:|-------------|
| [v2.5.0](../../releases/tag/2.5.0) | 2026-09-23 | ✅ | Upgrade to QLI2.0, new exmp-q801 (QCS8275) EVT platform baseline. |
| [v2.3.5](../../releases/tag/2.3.5) | 2026-08-21 | ✅ | Qcom fw for IQ9 with PMIC PWR hard-reset, capsule OTA flow, exmp eth0/eth1 naming fix. |
| [v2.3.4](../../releases/tag/2.3.4) | 2026-07-31 | ✅ | Feat kas, refine meta-layer, fix I/O issues, support sbom. |
| [v2.3.3](../../releases/tag/2.3.3) | 2026-06-04 | ✅ | Fix audio and rs232/422/485 function, support language zh. |
| [v2.3.2](../../releases/tag/2.3.2) | 2026-05-18 | ✅ | Fix wayland issue with multiple screen. |
| [v2.3.1](../../releases/tag/2.3.1) | 2026-04-23 | ✅ | Github action to InnoIPA. |
| [v2.3.0](../../releases/tag/2.3.0) | 2026-04-08 | ✅ | Upgrade to QLI1.8-1.1. |
| [v2.1.0](../../releases/tag/2.1.0) | 2026-03-12 | ✅ | exmp-q911 DVT & some issue fixed. |
| [v1.1.0](../../releases/tag/1.1.0) | 2026-01-13 | ✅ | New machine exma-q911 EVT & enable excc-q911 audio function. |
| [v0.1.0](../../releases/tag/0.1.0) | 2025-11-14 | ✅ | Upgrade to QLI1.6-1.2.1. |
| [v0.0.3](../../releases/tag/0.0.3) | 2025-11-13 | ✅ | Enable mipi, pmic thermal, lan phy led, ina260 hwmon, ethernet1. Add tpm utility, libraries for i-cap. |
| [v0.0.2](../../releases/tag/0.0.2) | 2025-09-08 | ✅ | Enable ethernet0. |
| [v0.0.1](../../releases/tag/0.0.1) | 2025-09-03 | ✅ | Initial release based on exec-q911 EVT. |
</details>

# Requirements
- Build machine:
  - CPU: Intel 10th gen or newer
  - RAM: 32GB or more
  - Disk: 300GB or more free space
  - OS: Ubuntu 24.04 or newer
- Required utilities:
  - kas 5.1
  - Docker or Podman (used by `kas-container`)

# Build Image
1. Extract or download repository into directory which named `meta-innodisk-iq`.
    > [!NOTE]
    > This step expects the customer contact innodisk to obtain a snapshot of the meta layer. [meta-iQ__manifest](https://github.com/InnoIPA/meta-iQ__manifest.git) is for viewing only.
    - If you received a zip file, unzip and renaming it to `meta-innodisk-iq`.
        ```bash
        unzip meta-innodisk-iq.zip
        ```
    - Or, if you have repository access, clone it and optionally check out a specific tag.
        ```bash
        git clone <this-repository> meta-innodisk-iq
        git -C meta-innodisk-iq checkout <tag>   # optional
        ```
2. Build image by using kas, for example target machine is `exmp-q911`.
    > [!NOTE]
    > [kas](https://github.com/siemens/kas) encapsulates the BitBake build process within a container, minimizing host environment differences and simplifying Yocto project management.

    kas configuration files are combined with `:`, in the order `<machine>:<distro>[:<option>...]`. Swap `kas/exmp-q911.yml` to target another machine from the table above.

    | Layer | File | Purpose |
    |-------|------|---------|
    | Machine | `kas/exmp-q911.yml`, `kas/exmp-q801.yml`, `kas/exmp-q802.yml` | Target machine |
    | Distro | `kas/distro-sota.yml` | Default image (Qualcomm multimedia, SOTA) |
    | Distro | `kas/distro-sota-ros.yml` | Image with Qualcomm robotics SDK (ROS) |
    | Option | `kas/sbom.yml` | Generate SBOM (SPDX + CycloneDX) |

    ```bash
    # Container build image
    kas-container build meta-innodisk-iq/kas/exmp-q911.yml:meta-innodisk-iq/kas/distro-sota.yml
    ```
    ```bash
    # Container build ros image
    kas-container build meta-innodisk-iq/kas/exmp-q911.yml:meta-innodisk-iq/kas/distro-sota-ros.yml
    ```
    ```bash
    # Container build image and generate SBOM (SPDX + CycloneDX)
    kas-container build meta-innodisk-iq/kas/exmp-q911.yml:meta-innodisk-iq/kas/distro-sota.yml:meta-innodisk-iq/kas/sbom.yml
    ```
    ```bash
    # Container build sdk
    kas-container build meta-innodisk-iq/kas/exmp-q911.yml:meta-innodisk-iq/kas/distro-sota.yml \
        -c populate_sdk
    ```
    ```bash
    # Open container with console
    kas-container shell meta-innodisk-iq/kas/exmp-q911.yml:meta-innodisk-iq/kas/distro-sota.yml
    ```
    ```bash
    # optional : for shared download & sstate-cache folder
    # the hash equivalence database (hashserv.db) is kept in SSTATE_DIR too
    export DL_DIR="../downloads"
    export SSTATE_DIR="../sstate-cache"
    ```
    ```bash
    # optional : build with less ram preventing system crash/hang
    kas-container --runtime-args "--memory=28g" build
    ```

- Results under `build/tmp/deploy/`:
    | Results | Path |
    |--------|------|
    | Image | `deploy/images/<MACHINE>/<IMAGE>` |
    | SDK | `deploy/sdk` |
    | SBOM (SPDX 2.2) | `deploy/spdx/2.2/` |
    | SBOM (CycloneDX) | `deploy/cyclonedx-export/<image-recipe>/` |

# Flash Image
- Follow [this page](https://github.com/InnoIPA/iQ-Studio/blob/main/tutorials/starting-guides/flash-image/README.md).
- Workflow is based on [tutorial](https://docs.qualcomm.com/bundle/publicresource/topics/80-70020-254/flash_images.html) from Qualcomm.

## Storage: UFS / eMMC
The `qcomflash` folder ships the partition tables of the machine's SKU for both storage types, so the same package can be flashed without a rebuild:
- Root of the folder: UFS files (as before).
- `partition_ufs/` and `partition_emmc/`: rawprogram/patch/gpt files of each storage. To flash eMMC, copy `partition_emmc/*` over the root files and run `qdl --storage emmc`, see [eMMC boot issue](doc/DEVELOPMENT.md#knowing-issue).

## First boot: set password
Images ship with `root` locked and no password for `innodisk`. At first boot the board asks for the `innodisk` password on the display (`tty1`) and on the serial console; the first one answered wins. Use `innodisk` with `sudo` afterwards, details in [DEVELOPMENT.md](doc/DEVELOPMENT.md#cra).

## CDT file for exmp-q801 / exmp-q802
The two machines differ only in the CDT (PMIC SKU). Every build deploys **both** CDTs, one folder per machine, next to the `qcomflash` folder:
```
<deploy image dir>/<qcomflash folder>/cdt/exmp-q801/cdt.bin   # 4-PMIC SKU (cdt_qcs8275_iq_8275_evk_pro_sku)
<deploy image dir>/<qcomflash folder>/cdt/exmp-q802/cdt.bin   # 2-PMIC SKU (MONACOAU_IOT_0.1.0)
```
- The `cdt.bin` in the root of the `qcomflash` folder is the one of the machine that was built.
- To flash a board of the other SKU, copy that machine's `cdt/<machine>/cdt.bin` over `cdt.bin` in the `qcomflash` folder (no rename needed), then flash as usual.

# Development
- For more information about development, please refer to [DEVELOPMENT.md](doc/DEVELOPMENT.md).
- For a design-change review (what this layer adds on top of the Qualcomm baseline, and why), refer to [DESIGN_CHANGES.md](doc/DESIGN_CHANGES.md).

# FAQ
<details>
<summary><b>Fetch failed during bitbake building</b></summary>
<br>

**Issue：**
Download failed because about internet issue or poor connection with download server.

**Solution：**
Copy the fetch cmd & manually fetch or apply following cmd preventing git timeout. :
```bash
git config --global http.lowSpeedLimit 0
git config --global http.lowSpeedTime 999999
```
</details>

<details>
<summary><b>do_fetch fails with "Unable to find revision ... even from upstream"</b></summary>
<br>

**Issue：**
`do_fetch` fails for a recipe (e.g. `asciidoc-native`, `tensorflow-lite`/XNNPACK, `librdkafka`) even though the pinned `SRCREV` is a valid, reachable commit upstream:
```
ERROR: asciidoc-native-10.2.1-r0 do_fetch: Fetcher failure: Unable to find revision 21e33efe96ba9a51d99d1150691dae750afd6ed1 in branch main even from upstream
ERROR: asciidoc-native-10.2.1-r0 do_fetch: Bitbake Fetcher Error: FetchError('Unable to fetch URL from any source.', 'git://github.com/asciidoc/asciidoc-py;protocol=https;branch=main')
```

**Cause：**
When bitbake creates a brand-new bare git mirror under `build/downloads/git2/`, the mirror's `HEAD` can end up pointing at the syntactically-invalid ref `refs/heads/.invalid` instead of a real branch. Bitbake verifies a pinned `SRCREV` with `git branch --contains <rev> --list <branch>`, which requires resolving `HEAD` — with `HEAD` broken this fails with `fatal: failed to resolve HEAD as a valid ref`, and bitbake misreports the (already fetched) revision as missing.

**Solution：**
Point the affected mirror's `HEAD` at its real default branch (`main`/`master`), then retry the build:
```bash
cd build/downloads/git2
cat github.com.<org>.<repo>/HEAD          # confirm it shows "ref: refs/heads/.invalid"
git --git-dir=github.com.<org>.<repo> symbolic-ref HEAD refs/heads/<main-or-master>
```
This only needs to be done once per affected mirror — once `HEAD` is fixed it is not reset by subsequent fetches.
</details>

<details> <summary><b>Ubuntu 24.04 namespaces not usable issue</b></summary> <br>


**Issue：**
Error log after bitbake/kas-container cmd.
```
ERROR: User namespaces are not usable by BitBake, possibly due to AppArmor.
See https://discourse.ubuntu.com/t/ubuntu-24-04-lts-noble-numbat-release-notes/39890#unprivileged-user-namespace-restrictions
```

**Solution：**
```bash
# Fix temporarily
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
# Fix permanently
echo "kernel.apparmor_restrict_unprivileged_userns = 0" | sudo tee /etc/sysctl.d/60-apparmor-userns.conf
sudo sysctl --system
```
</details>

<details> <summary><b>Ubuntu 26.04 USB udev rules for image flashing</b></summary> <br>

**Issue：**
Naming of daemon changed in Ubuntu 26.04 OS.

**Solution：**
Create `/etc/udev/rules.d/51-qcom-usb.rules` (if it does not already exist) with the following content:
```
SUBSYSTEMS=="usb", ATTRS{idVendor}=="05c6", ATTRS{idProduct}=="9008", MODE="0666", GROUP="plugdev"
```
On Ubuntu 26.04 the udev daemon's unit is `systemd-udevd`, not `udev`. Reload the rules instead of restarting the daemon:
```bash
sudo systemctl restart systemd-udevd

sudo udevadm control --reload-rules && sudo udevadm trigger
```
</details>

<details> <summary><b>kas-container failed that yml file not found.</b></summary> <br>


**Issue：**
All meta-layers need git management for kas-container, this issue of snapshot.zip will be fixed since 2.3.4.

**Solution：**
- Make sure this meta-layer have git management if not exist use following command.
  ```bash
  cd meta-innodisk-iq
  git init
  ```
- Clean all exist meta-layers then run the kas-container again.
</details>

# Reference
- https://dragonwingdocs.qualcomm.com/qualcomm-linux-qli
- https://github.com/qualcomm-linux/meta-qcom.git
- https://github.com/qualcomm-linux/meta-qcom-robotics-sdk