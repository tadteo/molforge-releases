# MolForge downloads

Desktop installers for [MolForge](https://molforge.xyz), the agent-first molecular graphics app.

## Download an installer

**Get the latest release from the [Releases page](../../releases).**

| Your computer | File |
|---|---|
| Mac with Apple silicon (M1 and later) | `MolForge_<version>_aarch64.dmg` |
| Mac with an Intel processor | `MolForge_<version>_x86_64.dmg` |
| Windows 10 or 11 (64-bit) | `MolForge_<version>_x64-setup.exe` |
| Linux x86_64 (Ubuntu 22.04 or newer) | `MolForge_<version>_x86_64.AppImage` |

The installers are not signed yet, so a downloaded installer shows a security warning the first time.
Install steps, known limitations and how to send feedback:
https://docs.molforge.xyz/latest/getting-started/testers/

## Or install with one command (while the installers are unsigned)

Instead of a downloaded installer, you can run one command. It needs no admin rights and shows no security warnings. Run the same command again to update.

| Your computer | Run this |
|---|---|
| macOS or Linux (Terminal) | `curl -fsSL https://molforge.xyz/install.sh \| sh` |
| Windows (PowerShell) | `irm https://molforge.xyz/install.ps1 \| iex` |

The command downloads the newest release from this repository, checks it against the release's
`SHA256SUMS`, installs it without admin rights and runs a short self-check.

## Feedback

In the app: **Help > Send Feedback**. To attach a screenshot or a file, [open an issue](../../issues/new/choose).

This repository holds release builds only.
