# Prerequisites

Please make sure the applicable prerequisites are in place before running a
container recipe.

- On Windows, complete every section to run Linux containers through Ubuntu
  WSL2.
- On native Linux with a supported NVIDIA driver already installed, start with
  [Install Docker Engine](#4-install-docker-engine).

## Contents

1. [Install the NVIDIA driver](#1-install-the-nvidia-driver)
2. [Install WSL2 and Ubuntu](#2-install-wsl2-and-ubuntu)
3. [Configure WSL2 resources](#3-configure-wsl2-resources)
4. [Install Docker Engine](#4-install-docker-engine)
5. [Install the NVIDIA Container Toolkit](#5-install-the-nvidia-container-toolkit)
6. [Verify GPU access from a container](#6-verify-gpu-access-from-a-container)
7. [Before running a recipe](#7-before-running-a-recipe)
8. [Troubleshooting](#8-troubleshooting)

## 1. Install the NVIDIA driver

Install a supported NVIDIA driver on the host and confirm that
`nvidia-smi` detects the GPU.

On Windows, WSL2 uses the NVIDIA driver installed on Windows. Do not install a
Linux NVIDIA driver inside Ubuntu WSL2 because it can overwrite the driver
interface provided by Windows. See the
[NVIDIA CUDA on WSL User Guide](https://docs.nvidia.com/cuda/wsl-user-guide/)
for driver and platform requirements.

## 2. Install WSL2 and Ubuntu

Open PowerShell as Administrator:

```powershell
wsl --install -d Ubuntu-24.04
wsl --update
wsl --list --verbose
```

Restart Windows if requested, then launch Ubuntu and complete its first-login
setup. Confirm that the distribution uses WSL version 2 and that the GPU is
visible:

```powershell
wsl -d Ubuntu-24.04 -- nvidia-smi
```

For additional installation options, see
[Install WSL](https://learn.microsoft.com/windows/wsl/install) and the
[NVIDIA CUDA on WSL User Guide](https://docs.nvidia.com/cuda/wsl-user-guide/).

## 3. Configure WSL2 resources

Large checkpoints and CPU-offload configurations can require more host memory
than WSL2 allocates by default. When necessary, create or update
`%UserProfile%\.wslconfig` from PowerShell. If the file already exists, back
it up and merge the settings below into its existing `[wsl2]` section. Do not
remove unrelated networking, swap, kernel, or other WSL settings.

The following example assigns 80% of Windows-visible RAM to WSL2 and prevents
the VM from stopping while a server is idle. It creates a new file only when
one does not already exist:

```powershell
$TotalGiB = (Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB
$WslGiB = [math]::Floor($TotalGiB * 0.80)
$WslConfig = "$env:USERPROFILE\.wslconfig"

$WslSettings = @"
[wsl2]
memory=${WslGiB}GB
vmIdleTimeout=-1
"@

if (Test-Path $WslConfig) {
    $Backup = "$WslConfig.backup-$(Get-Date -Format yyyyMMdd-HHmmss)"
    Copy-Item $WslConfig $Backup
    Write-Host "Existing configuration backed up to $Backup"
    Write-Host "Merge these values into the existing [wsl2] section:"
    Write-Host $WslSettings
}
else {
    $WslSettings | Set-Content -Encoding ASCII $WslConfig
}
```

When a configuration already exists, edit it and add or update `memory` and
`vmIdleTimeout` without removing its other values. Apply the saved
configuration from PowerShell:

```powershell
wsl --shutdown
```

For example, a DGX Station with approximately 495 GiB of host RAM allocates
about 396 GB with this calculation. Use a smaller value when other Windows
applications need more memory.

Some recipes recommend a specific WSL host backing-page size for better
performance and to reproduce their published measurements. This setting is a
performance recommendation rather than a requirement for the recipe to run.
Update WSL first:

```powershell
wsl --update
wsl --version
```

When the selected recipe recommends medium pages and the installed WSL build
supports `memoryPageSize`, back up `.wslconfig` and merge this section without
removing its other settings:

```ini
[experimental]
memoryPageSize=medium
```

`medium` requests 2 MiB host backing pages and can increase host memory usage.
`small` preserves the default 4 KiB behavior. Apply the change with
`wsl --shutdown`, restart Ubuntu, and verify the active page-reporting order:

```powershell
wsl -d Ubuntu-24.04 -- cat /sys/module/page_reporting/parameters/page_reporting_order
```

The expected value is `9` for `medium` and `5` for `small` or the default. If
WSL reports an unknown configuration key or the verification value does not
match, remove the setting and use `small` or the default. The recipe can still
run, but its measured performance may differ from the published result.

### 3.1 Verify EGM and Windows performance settings

These settings are normally already configured on a DGX Station, but verify
them before a performance run. EGM and the Windows power settings are important
for reproducing published WSL2 performance even when the recipe can run without
the same performance configuration. EGM availability depends on the target GPU
and firmware, and it is highly preferred on DGX Station. Open PowerShell as
Administrator.

Identify the target NVIDIA GPU and verify EGM where supported:

```powershell
nvidia-smi --query-gpu=index,name,uuid,memory.total --format=csv
nvidia-smi -q -i <GPU_INDEX> |
  Select-String -Pattern 'EGM|BAR1 Memory Usage' -Context 1,4
```

When supported, the target GPU should report `EGM : enabled`. If EGM is
available but disabled, contact the system owner for help enabling it.

Verify the active Windows power plan and its AC settings:

```powershell
powercfg /GETACTIVESCHEME
powercfg /QUERY SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMIN
powercfg /QUERY SCHEME_CURRENT SUB_PROCESSOR PROCTHROTTLEMAX
powercfg /QUERY SCHEME_CURRENT SUB_PCIEXPRESS ASPM
```

The active plan should be **Ultimate Performance**. The AC minimum and maximum
processor states should both be `0x00000064` (100%), and PCIe Link State Power
Management should be `0x00000000` (off).

If Ultimate Performance is unavailable, create it and use the GUID printed by
the first command below:

```powershell
powercfg /DUPLICATESCHEME e9a42b02-d5df-448d-aa00-03f14749eb61
$Ultimate = '<ultimate-performance-guid>'
powercfg /SETACTIVE $Ultimate
powercfg /SETACVALUEINDEX $Ultimate SUB_PROCESSOR PROCTHROTTLEMIN 100
powercfg /SETACVALUEINDEX $Ultimate SUB_PROCESSOR PROCTHROTTLEMAX 100
powercfg /SETACVALUEINDEX $Ultimate SUB_PCIEXPRESS ASPM 0
powercfg /SETACTIVE $Ultimate
```

Run the verification commands again after making a change.

## 4. Install Docker Engine

Container recipes use Docker Engine to run the packaged inference runtime.
Install Docker Engine inside Ubuntu WSL2 or on the native Linux host. Ubuntu
WSL2 normally stores its home directories on an ext4 virtual disk. Keep Docker
data and model caches on that Linux filesystem rather than under `/mnt/c` or
another Windows-mounted path.

Follow the
[Docker Engine installation guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/),
or run:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" |
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y \
  docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Open a new shell after adding your user to the `docker` group, then verify the
installation:

```bash
docker run --rm hello-world
```

Membership in the `docker` group grants root-equivalent access to the Docker
daemon. Use `sudo docker` instead when that access is not appropriate.

## 5. Install the NVIDIA Container Toolkit

The NVIDIA Container Toolkit makes the host GPU and driver libraries available
inside containers. Follow the
[NVIDIA Container Toolkit Installation Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html),
or run:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey |
  sudo gpg --dearmor --yes \
    -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -sL https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list |
  sed 's|^deb |deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] |' |
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

## 6. Verify GPU access from a container

Run a GPU check before downloading a large checkpoint:

```bash
docker run --rm --gpus all ubuntu:24.04 nvidia-smi
```

The output should list the expected NVIDIA GPU. If the system has more than
one GPU, follow the recipe's device-selection instructions rather than assuming
that GPU index 0 is the intended device.

## 7. Before running a recipe

1. Set a scoped, read-only Hugging Face token when the checkpoint requires
   authentication:

   ```bash
   export HF_TOKEN="<token>"
   ```

2. Keep the Hugging Face cache on the Linux filesystem, typically
   `~/.cache/huggingface`. On Ubuntu WSL2, this path is normally stored on
   ext4.
3. Review the recipe's GPU, memory, storage, and networking requirements.
4. Copy the recipe's container and launch commands without changing their
   image, flags, or model revisions.
5. Restrict access to the inference endpoint with a firewall or reverse proxy
   when it must be reachable beyond the local machine.

## 8. Troubleshooting

- **`nvidia-smi` fails inside WSL2:** update WSL and the Windows NVIDIA driver,
  then restart Windows. Do not install a Linux NVIDIA driver inside WSL2.
- **Docker requires `sudo`:** open a new shell after adding the user to the
  `docker` group, or continue using `sudo docker`.
- **Docker reports no NVIDIA runtime:** rerun
  `sudo nvidia-ctk runtime configure --runtime=docker` and restart Docker.
- **Model loading is unusually slow:** move the checkpoint cache from `/mnt/c`
  or `/mnt/d` to the Ubuntu WSL2 ext4 filesystem.
- **WSL2 runs out of host memory:** increase `memory` in `.wslconfig`, run
  `wsl --shutdown`, and retry with no competing workloads.
