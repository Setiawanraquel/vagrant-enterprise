<h1 align="center">Vagrant Enterprise - Reproducible VM Environment Manager for Windows 10/11</h1>

<p align="center"><i>Vagrant Enterprise provisions isolated virtual machines from a single declarative config and syncs project folders so every teammate runs the identical setup. This page documents the Windows build's requirements, settings, CLI flags, shortcuts, and known fixes for platform admins and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1668b0?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Vagrant Enterprise on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://setiawanraquel.github.io/vagrant-enterprise/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#backend-comparison">Backend Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Vagrant Enterprise wraps the `vagrant` CLI, a Hyper-V and VirtualBox provider layer, and a background folder-sync service into one Windows installer. The sections below describe what the build ships, how it stores state, and how to drive it from the shell, tray, and config files.

### What It Does

It reads a `Vagrantfile` from the project root, resolves a base box, boots a provider-backed VM, mounts synced folders, and runs provisioners in order. Every teammate pointing at the same `Vagrantfile` gets an identical machine definition regardless of host drift.

### Who It Is For

Platform and DevOps teams managing onboarding environments, backend engineers who need disposable database and service stacks, and QA staff reproducing bug reports against a pinned image. The Windows build targets hosts where Hyper-V or VirtualBox is already approved.

### What Ships in the Build

The MSI installs `vagrant.exe`, the `vagrant-service.exe` folder-sync daemon, a tray helper, the bundled Ruby runtime, and provider plugins for Hyper-V, VirtualBox, and VMware Desktop. Box caching and plugin metadata live under `%LOCALAPPDATA%`.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 21H2 (build 19044) | Windows 11 23H2 or later |
| CPU | 2 cores, x64 with SLAT | 4 cores or more, VT-x/AMD-V enabled in firmware |
| RAM | 8 GB | 16 GB or more (host plus guest headroom) |
| Display | 1280x720 | 1920x1080, hardware virtualization unchecked in BIOS conflicts |
| Storage | 20 GB free for boxes and metadata | 100 GB SSD, separate data drive for box cache |
| Hypervisor | VirtualBox 7.0 or Hyper-V enabled | Hyper-V with WHPX, or VMware Workstation Pro 17 |

## Key Features

* **Declarative Provisioning**, boots VMs from a versioned `Vagrantfile` and re-runs provisioners on `vagrant provision` without rebuilding.
* **Folder Synchronization**, mirrors host directories into the guest via NFS, SMB, or rsync and watches for edits in real time.
* **Multi-Provider Switching**, selects Hyper-V, VirtualBox, or VMware per project through the `--provider` flag.
* **Box Version Pinning**, locks a project to an exact box version and checksum so team environments cannot drift.
* **Snapshot Management**, saves, restores, and deletes VM snapshots from the CLI without leaving the shell.
* **SSH and PowerShell Remoting**, opens interactive sessions with `vagrant ssh` or `vagrant powershell` on Windows guests.
* **Plugin Isolation**, stores provider plugins per host user so upgrades do not require global reinstalls.
* **Structured Logging**, writes JSON-lines event logs to `%LOCALAPPDATA%` for forwarding to a SIEM.

## Configuration

### Configuration Files and Folders

| Path | Purpose |
|------|---------|
| `%LOCALAPPDATA%\VagrantEnterprise\boxes` | Cached base boxes and checksums |
| `%LOCALAPPDATA%\VagrantEnterprise\logs` | Structured event and provider logs |
| `%APPDATA%\VagrantEnterprise\Vagrantfile.user` | Per-user defaults merged into every project |
| `%PROGRAMDATA%\VagrantEnterprise\providers.json` | Host-wide provider registration and paths |
| `%PROGRAMDATA%\VagrantEnterprise\sync\excludes.global` | Global sync exclusion patterns |
| `%USERPROFILE%\.vagrant.d\plugins` | Installed plugin gems per user |

### Key Settings

| Setting | Default | Notes |
|---------|---------|-------|
| Sync backend | `smb` | Switch to `rsync` for large trees over slow links |
| Sync watcher interval | `500` ms | Lower for faster reflection, higher to cut CPU |
| Auto-update channel | `stable` | `beta` available for provider plugin previews |
| Log level | `info` | Set `debug` when filing provider bugs |
| Telemetry | `off` | Opt-in anonymous usage counters only |
| Tray auto-start | `on` | Disable to keep the daemon off at login |
| Default provider | `hyperv` | Falls back to `virtualbox` if Hyper-V is absent |

## Backend Comparison

| Backend | Cold Boot (avg) | RAM Overhead | Snapshot Support | Best For |
|---------|-----------------|--------------|------------------|----------|
| Hyper-V | 11 s | 340 MB | Yes, checkpoint based | Windows hosts with VT-x and WHPX enabled |
| VirtualBox | 18 s | 210 MB | Yes, full and differencing | Mixed OS guests and a wider box catalog |
| VMware Desktop | 9 s | 410 MB | Yes, plus linked clones | Teams with existing VMware licenses |
| Container fallback | 2 s | 60 MB | Image-layer only | Linux-only dev where kernel isolation is not required |

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open project in Explorer | `Ctrl+Shift+E` |
| Bring up command palette | `Ctrl+Shift+P` |
| Toggle tray daemon status | `Ctrl+Shift+T` |
| Start current environment | `Ctrl+Shift+U` |
| Halt current environment | `Ctrl+Shift+H` |
| Reload running VM | `Ctrl+Shift+R` |
| Open sync log | `Ctrl+Shift+L` |
| Copy last command to clipboard | `Ctrl+Shift+C` |
| Focus search in status panel | `Ctrl+F` |
| Quit tray helper | `Ctrl+Shift+Q` |

## Command-Line Options

| Flag | Argument | Purpose |
|------|----------|---------|
| `--provider` | `hyperv` \| `virtualbox` \| `vmware_desktop` | Selects the hypervisor backend |
| `--box-version` | `<semver>` | Pins a project to an exact box release |
| `--synced-folder-type` | `smb` \| `rsync` \| `nfs` | Overrides the sync transport |
| `--provision` | none | Forces provisioners to run after boot |
| `--log-level` | `debug` \| `info` \| `warn` | Sets verbosity for the current invocation |
| `--checkpoint-name` | `<label>` | Names a Hyper-V checkpoint on snapshot |
| `--no-color` | none | Strips ANSI output for CI logs |
| `--machine-readable` | none | Emits parseable status output |

```bash
vagrant up --provider=hyperv --box-version=3.4.1 --provision --log-level=debug
```

| Exit Code | Meaning |
|-----------|---------|
| 0 | Command completed successfully |
| 1 | Generic provisioning or provider failure |
| 2 | Vagrantfile syntax or validation error |
| 3 | Provider unavailable or not authorized |
| 4 | Box checksum mismatch or download failure |

## Troubleshooting

### Provider Initialize Fails With WHPX Error

`vagrant up` returns "WHPX is not available" even though Hyper-V is installed.

1. Run `dism /online /enable-feature /featurename:WindowsHypervisorPlatform /all`.
2. Reboot the host and confirm the feature reports enabled with `Get-WindowsOptionalFeature`.
3. Check that core isolation memory integrity is not blocking the provider.
4. Re-run `vagrant up --provider=hyperv` and capture the `--log-level=debug` output.

### Synced Folder Shows Empty in Guest

The mount exists in the guest but the project tree appears blank.

1. Verify the host path in the `Vagrantfile` uses a drive letter, not a UNC path.
2. Confirm the share is reachable with `net use` against the guest name.
3. Switch the backend to `rsync` temporarily to isolate SMB permissions.
4. Restart `vagrant-service.exe` from Services and re-run `vagrant reload`.

### Box Download Stalls at 0 Percent

The provisioning log sits on a box fetch with no progress.

1. Clear the partial cache under `%LOCALAPPDATA%\VagrantEnterprise\boxes\partial`.
2. Configure a corporate proxy in `Vagrantfile.user` via the `http_proxy` env entry.
3. Retry with `--log-level=debug` and inspect the `logs` directory for resolver errors.
4. If the catalog is air-gapped, add the box manually from a local `.box` file.

### Permission Denied on Port Forwarding

`vagrant up` reports port collision or access denied while binding.

1. Check reserved port ranges with `netsh interface ipv4 show excludedportrange protocol=tcp`.
2. Change the forwarded host port in the `Vagrantfile` to an unreserved range.
3. Restart the `WinNAT` service if the host recently installed Hyper-V.
4. Retry and confirm the binding with `netstat -ano | findstr <port>`.

## FAQ

### Can Vagrant Enterprise run without an internet connection?

Yes, once base boxes are cached locally. Point `--box-version` at the cached artifact and use offline provider plugins; box downloads are the only mandatory network step.

### How does the Enterprise build differ from the standard Vagrant release?

It bundles the tray helper, structured JSON logging, global sync excludes, and the three provider plugins into a single MSI, with `%PROGRAMDATA%` provider registration so policy teams can pre-seed host configuration.

### Does the sync daemon consume CPU on idle projects?

The watcher interval setting controls this. Raising it from 500 ms to 2000 ms on large trees drops idle CPU noticeably while keeping changes visible within a couple of seconds.

## Notes

Vagrant Enterprise is a licensed distribution that bundles HashiCorp Vagrant and the vendor provider plugins. "Vagrant" is a trademark of HashiCorp. Hyper-V is a Microsoft product, VirtualBox is an Oracle product, and VMware is a Broadcom product; each remains subject to its own license terms.