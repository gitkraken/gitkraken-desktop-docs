---
title: Install GitKraken Desktop on Windows, macOS & Linux
description: "Install GitKraken Desktop on Windows 10+, macOS 13+, or Linux from a .deb, .rpm, .tar.gz, or Snap package, and find where the app stores its data."
post_date: "2022-05-05 22:11:43"
post_excerpt: "Install GitKraken Desktop on Windows 10+, macOS 13+, or Linux from a .deb, .rpm, .tar.gz, or Snap package, and find where the app stores its data."
product: GitKraken Desktop
feature: Installation
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux, WSL]
git_hosts: [n/a]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [install, setup, windows, macos, linux, wsl]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "how-to-install"
    nav_label: "How to Install GitKraken Desktop"
    nav_order: 20
    nav_parent: ""
    page_type: "content"
    rank_math_description: "Install GitKraken Desktop on Windows 10+, macOS 13+, or Linux from a .deb, .rpm, .tar.gz, or Snap package, and find where the app stores its data."
---
<kbd>Last updated: December 2026</kbd>

Download GitKraken Desktop for Windows 10+, macOS 13+ on Intel or Apple Silicon, or Linux, then run the installer for your platform and launch the app. Git command-line tools are optional for basic use and recommended for the terminal, Git LFS, and experimental tools.

## Requirements and platform support

- Windows: Windows 10+
- macOS: macOS 13+ on Intel and Apple Silicon
- Linux `.deb`:
  - x64: Ubuntu 20.04+ LTS or Debian 12+
  - Arm64: Ubuntu 22.04+ LTS or Debian 12+
- Linux `.rpm`:
  - x64: RHEL 8+ or Fedora 39+
  - Arm64: RHEL 10+ or Fedora 39+
- Linux support note: Other distributions may work but are not officially supported
- Advanced features note: Git command-line tools are optional for basic use, but recommended for features such as the terminal, experimental tools, or Git LFS
- Coding agent note: Coding agent CLIs such as Claude Code, Codex CLI, Copilot CLI, Gemini CLI, and OpenCode are installed separately from GitKraken Desktop. In on-premises environments, availability depends on what your organization allows and can reach

***

## Quick Start


1. [Download GitKraken Desktop](https://gitkraken.com/download?product=gitkraken&source=help_center) for your platform.
2. Run the installer:
   - **Windows**: Double-click the `.exe` file. GitKraken Desktop installs and launches automatically.
   - **macOS**: Open the `.dmg` file and drag the GitKraken icon into your Applications folder.
   - **Linux (.deb)**: Run `wget https://release.gitkraken.com/linux/gitkraken-amd64.deb && sudo apt install ./gitkraken-amd64.deb`.
   - **Linux (.rpm)**: Run `wget https://release.gitkraken.com/linux/gitkraken-amd64.rpm && sudo dnf install ./gitkraken-amd64.rpm`.
3. Launch GitKraken Desktop:
   - **Windows/macOS**: Use the shortcut or Applications folder.
   - **Linux**: Run `gitkraken` in a terminal.

No Git command-line tools are required for basic use. For advanced features like the terminal, Git LFS, or experimental tools, [install Git from git-scm.com](https://git-scm.com/). If you want to use coding agents in GitKraken Desktop, install the coding agent CLI separately. For more information, see [Coding Agents in GitKraken Desktop](/gitkraken-desktop/agents/).

***

## How to install GitKraken Desktop on each platform

Installing GitKraken Desktop takes 3 steps:

1. [Download GitKraken Desktop](https://gitkraken.com/download?product=gitkraken&source=help_center)
2. Install GitKraken Desktop
3. Launch and start using GitKraken Desktop

No Git command-line tools are required for basic use. After you run the installer, you can open the app and start working with your repositories.

If you want to use advanced features such as the terminal, experimental tools, or Git LFS, we recommend you [download Git from git-scm.com](https://git-scm.com/). If you want to use coding agents, install the coding agent CLI separately from GitKraken Desktop.

> **Note:** Looking for <em>GitKraken On-Premise Self-Hosted</em> installation instructions? Please begin with our <a href="/gitkraken-desktop/system-requirements/">On-Premise System Requirements</a> page.

---

## How to install GitKraken Desktop on Windows

**System requirements:** Windows 10+

- [Download GitKraken Desktop for Windows (64-bit)](https://gitkraken.com/download/windows64)

<div class='embed-container embed-container--16-9'>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/obIK_732_9M?ecver=1" frameborder="0" allowfullscreen></iframe>
</div>

### How to run the Windows installer

Double-click the downloaded executable file. A splash screen appears while GitKraken Desktop installs. The app starts automatically when installation completes.

### Where GitKraken Desktop stores data on Windows

GitKraken Desktop data is stored in your user profile directory at:

```
C:\\Users\\{user}\\AppData\\Roaming\\.gitkraken
```

---

## How to install GitKraken Desktop on macOS

**System requirements:**
- Intel: macOS 13+
- Apple Silicon: macOS 13+

- [Download GitKraken Desktop for macOS](https://gitkraken.com/download/mac?product=gitkraken&source=help_center)

<div class='embed-container embed-container--16-9'>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/22HD1ZnNytk?ecver=1" frameborder="0" allowfullscreen></iframe>
</div>

### How to run the macOS installer

Double-click the downloaded DMG file. When prompted, drag and drop the GitKraken icon into your Applications folder.

<figure class='figure center'>
    <img src="/wp-content/uploads/mac-install.png" class="help-center-img img-bordered" alt="Mac installation dialog prompting user to drag the GitKraken icon into the Applications folder.">
    <figcaption style="text-align: center; color: #888;">Drag and drop the GitKraken icon to the Applications folder.</figcaption>
</figure>

### Where GitKraken Desktop stores data on macOS

GitKraken Desktop data is stored in:

```
/Users/{user}/.gitkraken
```

or using the shorthand:

```
~/.gitkraken
```

---

## How to install GitKraken Desktop on Linux

**System requirements:**
- **.deb**:
  - x64: Ubuntu 20.04+ LTS or Debian 12+
  - Arm64: Ubuntu 22.04+ LTS or Debian 12+
- **.rpm**:
  - x64: RHEL 8+ or Fedora 39+
  - Arm64: RHEL 10+ or Fedora 39+

> **Note:** Other distributions may work, but they are not officially supported.

The commands below download the x64 packages. On Arm64, download `gitkraken-aarch64.deb`, `gitkraken-aarch64.rpm`, or `gitkraken-aarch64.tar.gz` from `https://api.gitkraken.dev/releases/production/linux/arm64/active/` instead. Then use that file name in the install command.

<div class='embed-container embed-container--16-9'>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/Cx4aQzlMSw4?ecver=1" frameborder="0" allowfullscreen></iframe>
</div>

### How to install the .deb package
In your terminal, run:
```bash
wget https://release.gitkraken.com/linux/gitkraken-amd64.deb
sudo apt install ./gitkraken-amd64.deb
```
Or [download the .deb installation package](https://gitkraken.com/download/linux-deb?product=gitkraken&source=help_center).

### How to install the .rpm package
```bash
wget https://release.gitkraken.com/linux/gitkraken-amd64.rpm
sudo dnf install ./gitkraken-amd64.rpm
```
Or [download the .rpm installation package](https://gitkraken.com/download/linux-rpm?product=gitkraken&source=help_center).

> **Note:** For older distributions without `dnf`, use `yum` instead.

### How to install the .tar.gz archive
```bash
wget https://release.gitkraken.com/linux/gitkraken-amd64.tar.gz
sudo tar -xvzf gitkraken-amd64.tar.gz
```
Or [download the .tar.gz archive](https://gitkraken.com/download/linux-gzip?product=gitkraken&source=help_center).

### How to install from Snap

Install GitKraken from [Snapcraft.io](https://snapcraft.io/gitkraken?product=gitkraken&source=help_center).

### Where GitKraken Desktop stores data on Linux

GitKraken Desktop data is stored in:

```
/home/{user}/.gitkraken
```

or

```
~/.gitkraken
```

### How to use GitKraken Desktop with WSL

To use GitKraken Desktop with Windows Subsystem for Linux (WSL), refer to [our WSL setup guide](https://help.gitkraken.com/gitkraken-desktop/windows-subsystem-for-linux/).

---

## How to launch GitKraken Desktop after installation

Once installed, launch GitKraken Desktop as follows:

- **Windows:** Use the Start Menu shortcut or search for GitKraken.
- **macOS:** Open the Applications folder and double-click GitKraken.
- **Linux:** Open a terminal and run:

```bash
gitkraken
```

You're now ready to start using GitKraken Desktop. For help getting started with repositories, branches, and remotes, see the [Getting Started Guide](/gitkraken-desktop/guide/).
