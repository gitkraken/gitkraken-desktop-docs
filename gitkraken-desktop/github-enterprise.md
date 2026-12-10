---
title: GitHub Enterprise Integration with GitKraken Desktop
description: "A personal access token connects GitKraken Desktop to GitHub Enterprise Server, so you can clone repos, add remotes, upload SSH keys, and create pull requests."
post_date: "2022-04-22 21:13:28"
post_excerpt: "A personal access token connects GitKraken Desktop to GitHub Enterprise Server, so you can clone repos, add remotes, upload SSH keys, and create pull requests."
product: GitKraken Desktop
feature: GitHub Enterprise Server Integration
content_type: how-to
audience: developer
plan_required: [Advanced, Business, Enterprise]
os_support: [Windows, macOS, Linux]
git_hosts: [GitHub Enterprise Server]
integrations: [GitHub Enterprise Server]
hosted_variant: self-hosted
status: GA
last_verified: 2026-12
llms_include: true
tags: [github-enterprise-server, self-hosted, token, ssh, pull-requests]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-integrations-with-git-providers"
    nav_label: "GitHub Enterprise Server"
    nav_order: 20
    nav_parent: "desktop-integrations-with-git-providers"
    page_type: "content"
    card_icon: "brand-github"
    card_color: "blue"
    card_description: "Connect GitHub Enterprise Server with a personal access token"
    rank_math_description: "A personal access token connects GitKraken Desktop to GitHub Enterprise Server, so you can clone repos, add remotes, upload SSH keys, and create pull requests."
---
<kbd>Last updated: December 2026</kbd>

To connect GitKraken Desktop to GitHub Enterprise Server, enter your server's host domain and a personal access token in <kbd>Preferences > Integrations</kbd>. Once connected, you can browse repositories when cloning, add remotes, upload SSH keys, and create and view pull requests, with one GitHub Enterprise Server account per profile.

> **Note:** GitHub Enterprise Server integration is available on Advanced, Business, and Enterprise plans.

## Requirements and limits

- Integration covered here: GitHub Enterprise Server
- Plan: Advanced, Business, or Enterprise
- Supported server versions: GitHub Enterprise Server releases from the past year
- Authentication: Personal access token required to connect
- Account limit: One GitHub Enterprise Server account per profile
- SSH behavior: GitKraken uses the key set in <kbd>Preferences &gt; SSH</kbd> unless a GitHub-specific key or system SSH Agent is configured

| Requirement | Value |
|-------------|-------|
| Plan | Advanced, Business, or Enterprise |
| Supported server versions | GitHub Enterprise Server releases from the past year |
| Authentication | Personal access token |
| Account limit | One GitHub Enterprise Server account per profile |
| SSH behavior | Uses <kbd>Preferences &gt; SSH</kbd> unless overridden by a GitHub-specific key or system SSH Agent |
| Hosted variant | Self-hosted GitHub Enterprise Server only |

***

## Quick Start


1. Go to <kbd>Preferences > Integrations</kbd> in GitKraken Desktop.
2. Enter your GitHub Enterprise Server host domain and click the link to generate an access token.
3. Log in to your GitHub Enterprise Server, generate the token, and copy it.
4. Paste the token into GitKraken Desktop and click **Connect**.

To configure SSH access after connecting:
- In <kbd>Preferences > Integrations</kbd>, click **Generate SSH key and add to GitHub Enterprise Server** to generate and upload a new key automatically.
- Or click **Add key to GitHub Enterprise Server** to upload your existing SSH default.

Once connected, you can browse repositories when cloning, add remotes, and create and view pull requests from within GitKraken Desktop. GitKraken Desktop supports one GitHub Enterprise Server account per profile. Use multiple [profiles](/gitkraken-desktop/profiles/) to work with more than one account.

### What you can do after connecting

- Create new repositories on GitHub Enterprise Server with options to add a .gitignore and license file.
- Automatically generate and upload an SSH key to GitHub Enterprise Server.
- [Fork repositories](/gitkraken-desktop/fork/) directly from GitKraken Desktop.
- Save GitHub Enterprise Server authentication into [profiles](/gitkraken-desktop/profiles/).
- Clone repositories using the integrated repo list.
- Add remotes from GitHub Enterprise Server.
- Create and view pull requests within GitKraken.

***

## How to connect GitHub Enterprise Server

> **Note:** GitKraken supports any GitHub Enterprise Server version released within the past year.


> **Note:** **Use GitHub Enterprise Server integration when:** your repositories live on a self-hosted GitHub Enterprise Server instance and require token-based access. <strong>Don't use the GitHub.com integration when:</strong> your environment depends on enterprise host domains, self-hosted server compatibility, or enterprise-specific credentials.

To authenticate with GitHub Enterprise Server:

1. Go to <kbd><i class="fas fa-cog"></i> Preferences > Integrations</kbd> in the upper-right corner.

<figure>
  <img alt="Accessing Preferences and Integrations" src="/wp-content/uploads/preferences@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Accessing Preferences and Integrations</figcaption>
</figure>

2. Enter your GitHub Enterprise Server host domain and follow the link to generate an access token.

<figure>
  <img alt="Enter host and generate access token" src="/wp-content/uploads/gkc-github-enterprise-server-integration.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Enter host and generate access token</figcaption>
</figure>

4. Log in using your GitHub Enterprise Server credentials and copy the token. Paste it into GitKraken and click <button class='button button--success button--ui button--nolink'>Connect</button>.

<figure>
  <img alt="Generate and copy your GitHub Enterprise access token" src='/wp-content/uploads/accesstoken-github-enterprise.png' class='center img-bordered'>
  <figcaption style="color:#888; text-align:center">Generate and copy your GitHub Enterprise access token</figcaption>
</figure>

<figure>
  <img alt="Paste token into GitKraken and connect" src="/wp-content/uploads/gkc-github-enterprise-server-integration-2.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Paste token into GitKraken and connect</figcaption>
</figure>

## How to generate or upload an SSH key for GitHub Enterprise Server

> **Note:** GitKraken uses the SSH key set in <kbd>Preferences > SSH</kbd> unless you configure a GitHub-specific key or enable your system’s SSH Agent.

After connecting your GitHub Enterprise Server account, you can generate a new SSH key and upload it directly:

<figure>
  <img alt="Generate SSH key and upload to GitHub Enterprise" src='/wp-content/uploads/gkc-github-enterprise-server-add-key.png' class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Generate SSH key and upload to GitHub Enterprise</figcaption>
</figure>

You can:

- Click <button class='button button--success button--ui button--nolink'>Generate SSH key and add to GitHub Enterprise Server</button>.
- Use <button class='button button--uiorange button--ui button--nolink'>Add key to GitHub Enterprise Server</button> to upload your SSH default.
- Use _Add existing SSH key_ if you have a saved key pair.

***

## How to use multiple GitHub Enterprise Server accounts

GitKraken supports one GitHub Enterprise Server account per profile. Use [multiple profiles](/gitkraken-desktop/profiles/) to switch between accounts.

> **Note:** **Use multiple profiles when:** you need to switch between separate enterprise servers or distinct enterprise identities. <strong>Don't use multiple profiles when:</strong> one enterprise account already covers the repositories you work with.
