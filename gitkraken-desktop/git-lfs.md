---
title: Using Git LFS in GitKraken Desktop
description: "Set up Git LFS in GitKraken Desktop to track large binary files, from installing Git and Git LFS to adding tracking patterns and fixing common problems."
post_date: "2022-04-22 21:13:28"
post_excerpt: "Set up Git LFS in GitKraken Desktop to track large binary files, from installing Git and Git LFS to adding tracking patterns and fixing common problems."
product: GitKraken Desktop
feature: Git LFS
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [git-lfs, large-files, install, configure, troubleshooting]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-git-workflows-and-extensions"
    nav_label: "Git LFS"
    nav_order: 20
    nav_parent: "desktop-git-workflows-and-extensions"
    page_type: "content"
    card_icon: "file-database"
    card_color: "amber"
    card_description: "Track and manage large files with Git LFS"
    rank_math_description: "Set up Git LFS in GitKraken Desktop to track large binary files, from installing Git and Git LFS to adding tracking patterns and fixing common problems."
---

<kbd>Last updated: December 2026</kbd>

***

With Git and Git LFS installed, GitKraken Desktop can initialize Git LFS in a repository, track large binary files by pattern, and run LFS commands such as pull and prune from the toolbar. Tracking patterns live in the repository's `.gitattributes` file and apply only to new files unless you remove and re-add existing ones.

## Requirements and limits

- Git requirement: Git 2.39.3 or later
- Git LFS requirement: Git LFS 3.0.0 or later
- GitKraken Desktop requirement: Version 7.0.0 or later
- Setup limitation: Git must be installed for Git LFS workflows even though GitKraken Desktop does not usually require Git for basic use
- Tracking limitation: New tracking patterns apply only to new files unless existing files are removed and re-added
- Auto behavior: GitKraken Desktop runs an LFS pull automatically after clone or submodule initialization. GitKraken Desktop also downloads only the LFS files that are still missing after you finish a merge, cherry-pick, revert, or rebase, and after you abort a merge or rebase
- Destructive action warning: `git lfs prune` removes unreferenced LFS objects and should be used carefully

| Requirement | Needed? | Notes |
|-------------|---------|-------|
| Git 2.39.3 or later | Yes | Required for Git LFS workflows |
| Git LFS 3.0.0 or later | Yes | Required before tracking or pulling LFS-managed files |
| GitKraken Desktop 7.0.0 or later | Yes | Minimum supported GitKraken Desktop version for this workflow |
| LFS initialization in the repo | Yes | Initialize before tracking large files |
| `.gitattributes` tracking rules | Yes | Defines which file patterns Git LFS manages |
| Team members using Git LFS | Recommended | Prevents broken large-file workflows across contributors |

***

## Quick Start


**Prerequisites:** Install Git (version 2.39.3 or later) and Git LFS (version 3.0.0 or later), then verify with `git --version` and `git lfs version` in a terminal.

**To initialize Git LFS on an existing repository:**
1. Open the repository in GitKraken Desktop.
2. Go to <kbd>Preferences > LFS</kbd> and click **Initialize LFS**.
3. Commit the change to the `.gitattributes` file that GitKraken Desktop creates.

**To track a file or file type:**
- Go to <kbd>Preferences > LFS</kbd> and add a tracking pattern (e.g., `*.psd`).
- Or right-click a file under WIP in the Commit Panel and select **LFS > Track file pattern**.

**To initialize Git LFS on a new repository:**
- Select **Initialize with LFS** when creating the repository.

After tracking is configured, commit and push files as usual. LFS-tracked files show an **LFS** tag in the Commit Panel. Use the LFS menu in the toolbar to run additional commands such as pull and prune.

## What Git LFS is

<div class='embed-container embed-container--16-9'>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/S03EEusFxoI?ecver=1" frameborder="0" allowfullscreen></iframe>
</div>

Git Large File Storage (Git LFS) is a Git extension that helps you manage large binary files. Git LFS stores the actual binary content separately, while Git tracks metadata about these files.

> 💡 Fun fact: Git LFS jokingly stands for "Legendary Fabled Squid" in the GitKraken universe.

### How Git LFS works

- Git LFS tracks specific files or file types based on defined patterns.
- When viewing diffs for LFS-tracked files, you’ll see metadata: a URL, a SHA hash, and file size.
- The actual binary content is stored in `.git/lfs/objects` or hosted on GitHub, GitLab, Bitbucket, or a custom server.
- Git LFS uses Git hooks and filters to manage file commits and retrieval.

<figure>
  <img src='/wp-content/uploads/lfs-ref-2025@2x.png' class="help-center-img img-bordered" alt="LFS file metadata in GitKraken Desktop" />
  <figcaption style="text-align: center; color: #888">LFS file metadata in GitKraken Desktop.</figcaption>
</figure>

To learn more, visit the [Git LFS documentation](https://github.com/git-lfs/git-lfs).

***

## Git LFS requirements

Make sure the following are installed:

- Git version `2.39.3+`
- Git LFS version `3.0.0+`
- GitKraken Desktop version `7.0.0+`

> **Note:** GitKraken Desktop usually does not require <a href="https://git-scm.com/">Git</a>. However, to use Git LFS, Git must be installed.

### How to verify the installation

Run these commands in a terminal or CMD:

```bash
git --version
git lfs version
```

You should see output like:

```bash
git version 2.39.3
git-lfs/3.0.0 (GitHub; windows 386; go 1.8.1; git bd2c9987)
```

To verify paths:

- macOS/Linux:
  ```bash
  which git
  which git-lfs
  ```
- Windows:
  ```cmd
  where git
  where git-lfs
  ```

If versions are missing or outdated, visit:

- [git-scm.com](https://git-scm.com/)
- [git-lfs.github.com](https://git-lfs.github.com/)

### How to update PATH on Windows

1. Search `Env` in the Start Menu.
2. Open <kbd>Environmental Variables</kbd>.
3. Edit the **Path** variable.
4. Click `New` to add paths to Git and Git LFS.

<figure>
  <img src="/wp-content/uploads/lfs-AddPathVariable-0.png" class="help-center-img img-bordered" alt="Windows environment variable dialog">
  <figcaption style="text-align: center; color: #888">Windows environment variable dialog.</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/lfs-add-env-variable-image1-2025@2x.png" class="help-center-img img-bordered" alt="Add Path Environment Variable Step 1">
  <figcaption style="text-align: center; color: #888">Add Path Environment Variable Step 1.</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/lfs-add-env-variable-image2-2025@2x.png" class="help-center-img img-bordered" alt="Add Path Environment Variable Step 2">
  <figcaption style="text-align: center; color: #888">Add Path Environment Variable Step 2.</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/lfs-add-env-variable-image3-2025@2x.png" class="help-center-img img-bordered" alt="Add Path Environment Variable Step 3">
  <figcaption style="text-align: center; color: #888">Add Path Environment Variable Step 3.</figcaption>
</figure>

***

## How to initialize Git LFS

### How to initialize Git LFS on an existing repository

1. Open the repo in GitKraken Desktop.
2. Go to <kbd>Preferences > LFS</kbd> and click **Initialize LFS**.

<figure>
  <img src='/wp-content/uploads/lfs-preferences-2025@2x.png' class="help-center-img img-bordered" alt="LFS tab in Preferences">
  <figcaption style="text-align: center; color: #888">LFS tab in Preferences.</figcaption>
</figure>

3. Commit the change to the `.gitattributes` file.
4. Untrack and re-add existing files to apply the LFS tracking.

<figure>
  <img src='/wp-content/uploads/lfs-gitattributes-2025@2x.png' class="help-center-img img-bordered" alt="Modified .gitattributes file">
  <figcaption style="text-align: center; color: #888">Modified .gitattributes file.</figcaption>
</figure>

### How to initialize Git LFS on a new repository

You can initialize Git LFS during repository creation by selecting _Initialize with LFS_.

<figure>
  <img src='/wp-content/uploads/init-with-lfs-2025@2x.png' class="help-center-img img-bordered" alt="New repo dialog with LFS checkbox">
  <figcaption style="text-align: center; color: #888">New repo dialog with LFS checkbox.</figcaption>
</figure>

***

## How to configure Git LFS

Add file tracking patterns to the `.gitattributes` file. You can do this via:

- <kbd>Preferences > LFS</kbd>
- Unstage pane in the Commit Panel
- Directly editing `.gitattributes`

<figure>
  <img src='/wp-content/uploads/lfs-tracking-patterns-2025@2x.png' class="help-center-img img-bordered" alt="Tracking pattern dialog">
  <figcaption style="text-align: center; color: #888">Tracking pattern dialog.</figcaption>
</figure>

To track a file:

1. Right-click it under WIP.
2. Select **LFS > Track file pattern**.

<figure>
  <img src='/wp-content/uploads/add-tracked-file-lfs-2025@2x.png' class="help-center-img img-bordered" alt="LFS file tracking menu">
  <figcaption style="text-align: center; color: #888">LFS file tracking menu.</figcaption>
</figure>

> **Note:** GitKraken Desktop runs an LFS pull automatically after clone or submodule initialization. GitKraken Desktop also downloads only the LFS files that are still missing after you finish a merge, cherry-pick, revert, or rebase, and after you abort a merge or rebase.

Files tracked by LFS will show an LFS tag in the Commit Panel:

<figure>
  <img src='/wp-content/uploads/lfs-tags-2025@2x.png' class="help-center-img img-bordered" alt="LFS tag in commit panel">
  <figcaption style="text-align: center; color: #888">LFS tag in commit panel.</figcaption>
</figure>

Clicking on the file shows the LFS reference information:

<figure>
  <img src='/wp-content/uploads/lfs-ref-2025@2x.png' class="help-center-img img-bordered" alt="LFS reference information">
  <figcaption style="text-align: center; color: #888">LFS reference information.</figcaption>
</figure>

Use the LFS menu in the toolbar to run commands:

<figure>
  <img src='/wp-content/uploads/lfs-actions-2025@2x.png' class="help-center-img img-bordered" alt="LFS toolbar menu">
  <figcaption style="text-align: center; color: #888">LFS toolbar menu.</figcaption>
</figure>

> ⚠️ Prune is destructive. Use with caution. See the [Git LFS prune docs](https://github.com/git-lfs/git-lfs/blob/main/docs/man/git-lfs-prune.adoc).

***

## Git LFS FAQs and troubleshooting

### LFS not showing in Preferences?
Check if your PATH includes Git and Git LFS. See [Verify Installation](#how-to-verify-the-installation).

### LFS button disappeared?
You may have switched to a repo without LFS. Use the menu: <kbd>Hamburger > LFS > Initialize</kbd>.

### Tracking pattern not working?
Only new files match new patterns. Remove and re-add existing files.

### LFS prompts for credentials?
Enter credentials for your LFS server or Git host.

### SSH issues with LFS?
SSH must be configured in both GitKraken and your CLI. [GitHub SSH Agent guide](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/)

### Homebrew on macOS not in path?
Run:
```bash
sudo launchctl config user path "/opt/homebrew/bin:$PATH"
```
More at [Homebrew FAQ](https://docs.brew.sh/FAQ#my-mac-apps-dont-find-usrlocalbin-utilities).

---

## Git LFS summary

To use Git LFS in GitKraken Desktop:

1. Install Git, Git LFS, and GitKraken Desktop.
2. Initialize LFS via Preferences or during repo creation.
3. Add file tracking patterns.
4. Commit and push as usual.

Need more? Visit the [Git LFS GitHub](https://github.com/git-lfs/git-lfs).
