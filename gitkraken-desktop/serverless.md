---
title: GitKraken On-Premise Serverless (Stand-Alone) Setup
description: "Install GitKraken On-Premise Serverless on Windows, macOS, or Linux and activate it with a .dat license file in offline or tightly controlled environments."
post_date: "2022-04-22 21:13:28"
post_excerpt: "Install GitKraken On-Premise Serverless on Windows, macOS, or Linux and activate it with a .dat license file in offline or tightly controlled environments."
product: GitKraken Serverless
feature: Serverless Setup
content_type: overview
audience: enterprise-admin
plan_required: Enterprise
os_support: [Windows, macOS, Linux]
git_hosts: [n/a]
integrations: []
hosted_variant: self-hosted
status: GA
last_verified: 2026-12
llms_include: true
tags: [serverless, on-premise, offline, setup, enterprise]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-on-premise"
    nav_label: "On-Premise Serverless"
    nav_order: 50
    nav_parent: "desktop-on-premise"
    page_type: "content"
    card_icon: "cloud-off"
    card_color: "purple"
    card_description: "Install and license the stand-alone edition"
    rank_math_description: "Install GitKraken On-Premise Serverless on Windows, macOS, or Linux and activate it with a .dat license file in offline or tightly controlled environments."
---
<kbd>Last updated: December 2026</kbd>

GitKraken On-Premise Serverless, also called GitKraken Stand-Alone, is the edition of GitKraken Desktop for teams that work in offline or tightly controlled environments. You install it without a server or an account, and you activate it by loading a `.dat` license file at first launch.

## Requirements and limits

- Product scope: GitKraken On-Premise Serverless / Stand-Alone
- Environment fit: Offline, disconnected, or tightly controlled environments
- Account model: No internet account creation required
- Activation requirement: A `.dat` license file must be loaded at first launch
- License maintenance: Expired or renewed licenses must be updated manually by replacing the `.dat` file or using **Update License**
- Commercial note: Serverless is sold separately from standard subscriptions and separately from Self-Hosted on-premise offerings

**GitKraken On-Premise Serverless** (also known as *GitKraken Stand-Alone*) is for teams that work in disconnected or secure environments. It includes most core <a href="https://www.gitkraken.com/git-client" target=_blank>GitKraken Desktop features</a>, and it:

- Works without internet access
- Requires no account creation
- Requires no server installation

***

## Quick Start


1. Download the GitKraken Serverless installer for your operating system from the [downloads page](https://www.gitkraken.com/download-on-premise-serverless).
2. Install the application:
   - **Windows**: Double-click the `.exe` file and follow the setup prompts.
   - **macOS**: Open the DMG and drag the GitKraken icon to your Applications folder.
   - **Linux (.deb)**: Run `wget https://release.gitkraken.com/linux-standalone/gitkraken-amd64.deb && dpkg -i gitkraken-amd64.deb`.
3. At first launch, load your `.dat` license file when prompted. If you do not have the file, contact your GitKraken administrator.

If your license expires, replace the `.dat` file in one of the supported directories or click the license text in the bottom-left corner of the app and select **Update License**.

<figure class='figure center'>
  <img alt="GitKraken Serverless with a repository open in the Commit Graph, and the license text and SERVERLESS badge in the footer." src="/wp-content/uploads/serverless-example-2025@2x.png" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Example view of GitKraken Serverless in use.</figcaption>
</figure>

> **Note:** GitKraken Desktop Self-Hosted and On-Premise Serverless versions are sold separately from standard subscriptions. To purchase, see the <a href='https://www.gitkraken.com/git-client/on-premise-pricing'>On-Premise Pricing</a> page.


> **Note:** To request a trial key, email <a href="mailto:sales@gitkraken.com">sales@gitkraken.com</a>.

***

## Feature support

GitKraken On-Premise Serverless uses the same GitKraken Desktop client feature set as other supported on-premises deployments.
Features that require connectivity to GitKraken cloud services or to external cloud hosting providers are not available.

### What is included

The following feature categories are fully supported in Serverless:

| Category | Included | Notes |
| --- | --- | --- |
| **Core Git client** | All standard Git operations, including commits, branches, merges, rebases, diffs, stashing, tagging, interactive rebase, cherry pick (including multi-commit interactive cherry pick), worktrees, shallow clone, and undo or redo of rebase and cherry pick operations. | |
| **Agents view and coding agent session workflows** | The Agents view and worktree-based coding agent session workflows are available in the on-premises GitKraken Desktop client. | Available coding agents depend on your security policy, internal approvals, client version, and local environment. OpenCode and Gemini CLI can run fully air-gapped against an internal model endpoint; Claude Code, Codex CLI, Copilot CLI, and Cursor CLI are supported when internally permitted and reachable. |
| **Embedded terminal for manual coding agent workflows** | You can run coding agents manually in the embedded terminal, including agents that GitKraken Desktop does not explicitly integrate with. | See [GitKraken Terminal Guide](/gitkraken-desktop/terminal/). |
| **Launchpad** | Track pull requests and issues in a single view and filter by repository, branch, milestone, or sprint. Launchpad works with the following on-premises integrations: GitHub Enterprise Server, GitLab Self-Managed, Bitbucket Server and Data Center, Azure DevOps Server, and Jira Data Center. | For a description of the differences between cloud and on-premises Launchpad, see [How On-Premise Launchpad differs from Cloud Launchpad](/gitkraken-desktop/gitkraken-launchpad/#how-on-premise-launchpad-differs-from-cloud-launchpad). |
| **Local Workspaces** | Organize multiple local Git repositories in one view. You can see the branch status of each repository and run multi-repository actions, such as fetch and pull, from a single place. | Cloud Workspaces are not available in Serverless. |
| **Conflict detection** | GitKraken Desktop detects potential conflicts with your target branch before you reach the merge step and alerts you when your checked-out branch has diverged from its pull request target. | |
| **GitKraken AI (bring your own key)** | All GitKraken AI features are available when you configure a Custom URL that points to a private or internal AI endpoint. | For setup instructions, see [GitKraken AI in Serverless](#gitkraken-ai-in-serverless). |
| **ARM builds** | A native ARM installer is available for machines with ARM architecture. | |
| **On-premises integrations** | GitKraken Serverless supports integrations with self-hosted Git hosting services and issue trackers. | For the full list, see [Supported on-premises integrations](#supported-on-premises-integrations). |

### What is not available

The following features require connectivity to GitKraken cloud services (`gitkraken.dev`) or to external cloud hosting providers and are not available in Serverless:

- Cloud Workspaces and features that depend on them, including Launchpad Team View, Launchpad Saved Views, and Launchpad snooze and pin
- GitKraken Insights
- GitKraken Code Review, including the **Review on GitKraken.dev** and **Review Pull Request** actions for pull requests
- GitKraken AI using the default GitKraken-hosted provider
- Cloud Patch sharing
- Org Member conflict detection
- Integrations with cloud-hosted services: GitHub.com, GitLab.com, Bitbucket.org, Azure DevOps cloud, Jira Cloud, and Trello

Local GitKraken Desktop workflows such as worktrees, the Agents view, and terminal-based coding agent workflows remain available unless they depend on a cloud-only or otherwise unsupported external service. For coding agents, availability depends on what your organization approves and what services are reachable from the environment.

### Feature support table

| Feature | Supported | Notes |
|---|---|---|
| Core Git client (commits, branches, merges, rebase, diff, stash) | Yes | |
| Interactive Rebase | Yes | |
| Multi-commit Cherry Pick | Yes | |
| Worktrees | Yes | Requires version 10.5.0 or later |
| Agents view and coding agent session workflows | Yes | Available in the on-premises GitKraken Desktop client; available coding agents depend on security policy, internal approvals, client version, and local environment |
| Embedded terminal for manual coding agent workflows | Yes | You can run coding agents manually in the embedded terminal |
| Shallow Clone | Yes | |
| Undo rebases, cherry picks, and AI Commit Compose | Yes | |
| Local Workspaces | Yes | Stored on-device only; not shareable across machines |
| Cloud Workspaces | No | Requires gitkraken.dev |
| Launchpad with on-premises integrations | Yes | See supported integrations list |
| Launchpad Cloud Workspace filtering | No | |
| Launchpad Team View | No | |
| Launchpad Saved Views | No | |
| Launchpad snooze and pin | No | |
| Conflict detection (target branch) | Yes | |
| Conflict detection (Org Member awareness) | No | Requires cloud GitKraken Org |
| Cloud Patch sharing | No | |
| GitKraken AI (default hosted provider, no key required) | No | Requires GitKraken cloud services |
| GitKraken AI (Custom URL or bring your own key) | Yes | Per-user opt-in; you provide the AI infrastructure |
| ARM builds | Yes | Separate ARM installer available |
| GitHub Enterprise Server integration | Yes | |
| GitLab Self-Managed integration | Yes | |
| Bitbucket Server and Data Center integration | Yes | |
| Azure DevOps Server integration | Yes | |
| Jira Data Center integration | Yes | |
| GitHub.com, GitLab.com, Bitbucket.org, Azure DevOps cloud, Jira Cloud | No | Require outbound internet access |
| GitKraken Insights | No | Requires gitkraken.dev |
| GitKraken Code Review (**Review on GitKraken.dev**) | No | Requires gitkraken.dev |

### GitKraken AI in Serverless

GitKraken AI is available in GitKraken Serverless when you configure a Custom URL that directs AI requests to a private or internal service. The default GitKraken-hosted AI provider is not accessible in offline or air-gapped environments.

**To enable GitKraken AI in Serverless:**

1. Go to <kbd>Preferences > GitKraken AI</kbd>.
2. Select **Custom URL** as the provider.
3. Enter the endpoint URL for your internal AI service.
4. If your endpoint requires authentication, enter an API key.

Custom URL is an opt-in, per-user setting. GitKraken does not validate or support the configuration of third-party or self-hosted AI endpoints.

When you configure a Custom URL, the following AI features are available:

- Commit message generation
- Commit Composer (Preview)
- Explain commits
- Explain branch changes
- Pull request title and description generation (requires a configured on-premises integration)
- Auto-resolve merge conflicts (Preview)
- Stash message generation


### Supported on-premises integrations

GitKraken Serverless supports the following self-hosted integrations. These integrations communicate only within your network and do not require outbound internet access:

- GitHub Enterprise Server
- GitLab Self-Managed
- Bitbucket Server and Data Center
- Azure DevOps Server
- Jira Data Center
- Any custom remote hosting service available over HTTPS or SSH authentication

The cloud-hosted counterparts of these services (GitHub.com, GitLab.com, Bitbucket.org, Azure DevOps cloud, and Jira Cloud) are not supported in Serverless because they require outbound internet connectivity.

***

## How to install GitKraken Serverless

To install GitKraken Serverless:

<ol>
<li><a href="https://www.gitkraken.com/download-on-premise-serverless" target=_blank>Download GitKraken Serverless</a></li>
<li>Install GitKraken Serverless</li>
<li>Load your <code>.dat</code> license file</li>
</ol>

---

### How to download GitKraken Serverless

Download the client for your operating system from the <a href="https://www.gitkraken.com/download-on-premise-serverless" target=_blank>downloads page</a>.

If the page is inaccessible, contact your GitKraken administrator for internal distribution options.

---

### How to install GitKraken Serverless on each platform

#### Windows (.exe)

**System Requirements:** Windows 10+

**Install:** Double-click the downloaded `.exe` file and follow the setup instructions.

**Data Location:**
- `C:\Users\{user}\AppData\Roaming`
- `%APPDATA%\.gitkraken` (for older versions)

<figure class='figure center'>
  <img alt="The Enterprise License dialog says this copy of GitKraken is unlicensed and offers Add License and Quit GitKraken buttons." src="/wp-content/uploads/license.png" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Prompt to load license file after install.</figcaption>
</figure>

---

#### macOS (.dmg)

**System Requirements:**
- Intel: macOS 13+
- Apple Silicon: macOS 13+

**Install:** Open the DMG file and drag the GitKraken icon into your Applications folder.

**Data Location:** `/Users/{user}/.gitkraken` (or `~/.gitkraken`)

---

#### Linux (.deb, .rpm, .tar.gz)

**System Requirements:**
- `.deb`:
  - x64: Ubuntu 20.04+ LTS or Debian 12+
  - Arm64: Ubuntu 22.04+ LTS or Debian 12+
- `.rpm`:
  - x64: RHEL 8+ or Fedora 39+
  - Arm64: RHEL 10+ or Fedora 39+

**Install Commands:**

`.deb`
```
wget https://release.gitkraken.com/linux-standalone/gitkraken-amd64.deb
dpkg -i gitkraken-amd64.deb
```

`.tar.gz`
```
wget https://release.gitkraken.com/linux-standalone/gitkraken-amd64.tar.gz
tar -xvzf gitkraken-amd64.tar.gz
```

`.rpm`
```
wget https://release.gitkraken.com/linux-standalone/gitkraken-amd64.rpm
sudo dnf install ./gitkraken-amd64.rpm
```

> **Note:** For older distributions, use `yum` if `dnf` is not available.

**Data Location:** `/home/{user}/.gitkraken` (or `~/.gitkraken`)

---

### How to load the license file

At first launch, GitKraken Serverless prompts you to load the `.dat` license file.

If you do not have the file, contact your GitKraken administrator. Administrators can get it from app.gitkraken.com. For older accounts or help locating the file, <a href="https://help.gitkraken.com/gitkraken-desktop/contact-support/">contact support</a>.

<figure class='figure center'>
  <img alt="The GitKraken Serverless New Tab with Repositories and Workspaces options, and the license text in the footer." src="/wp-content/uploads/serverless-2025@2x.png" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">GitKraken Serverless ready after license activation.</figcaption>
</figure>

---

### Where GitKraken checks for license files

GitKraken Serverless checks these locations for license files:

**Linux/macOS:**
- `/usr/local/share/gitkraken`
- `/usr/share/gitkraken`
- Directory above application
- Application directory
- `~/.gitkraken`

**Windows:**
- `C:\ProgramData\GitKraken`
- Directory above the `.exe`
- Directory of the `.exe`
- `%APPDATA%\.gitkraken`

---

### How to update the license file

If your license expires, do one of the following:

- Replace the file in one of the license file locations.
- In GitKraken Serverless, click the license text in the bottom-left corner and select <kbd>Update License</kbd>.

<figure class='figure center'>
  <img alt="The Serverless License dialog, opened from the license text in the footer, shows the licensee, number of users, expiry date, and an Update License button." src="/wp-content/uploads/serverless-license-2025@2x.png" class="help-center-img img-bordered">
  <figcaption style="text-align: center; color: #888;">Update your license manually from the client footer.</figcaption>
</figure>
