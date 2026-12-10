---
title: GitLab Self-Managed Integration with GitKraken Desktop
description: Connect GitKraken Desktop with your GitLab Self-Managed server to manage repositories, SSH keys, and pull requests using personal access tokens.
post_date: "2022-04-22 21:13:28"
post_excerpt: "Connect GitKraken Desktop with your GitLab Self-Managed server to manage repositories, SSH keys, and pull requests using personal access tokens."
product: GitKraken Desktop
feature: GitLab Self-Managed Integration
content_type: how-to
audience: developer
plan_required: Pro
os_support: [Windows, macOS, Linux]
git_hosts: [GitLab Self-Managed]
integrations: [GitLab Self-Managed]
hosted_variant: self-hosted
status: GA
last_verified: 2026-12
llms_include: true
tags: [gitlab-self-managed, self-hosted, pat, ssh, pull-requests]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-integrations-with-git-providers"
    nav_label: "GitLab Self-Managed"
    nav_order: 40
    nav_parent: "desktop-integrations-with-git-providers"
    page_type: "content"
    card_icon: "brand-gitlab"
    card_color: "blue"
    card_description: "Connect GitLab Self-Managed with a personal access token"
    rank_math_description: "Connect GitKraken Desktop with your GitLab Self-Managed server to manage repositories, SSH keys, and pull requests using personal access tokens."
---
<kbd>Last updated: December 2026</kbd>

With a personal access token, GitKraken Desktop connects to your GitLab Self-Managed server so you can clone from your self-hosted repository list, add remotes, upload SSH keys, and create or view pull requests. This integration requires a Pro subscription tier or higher.

> **Note:** GitLab Self-Managed integration requires a <a href="https://www.gitkraken.com/pricing?source=help_center&product=gitkraken" target="_blank">Pro subscription</a> tier or higher.

## Requirements and limits

- Integration covered here: GitLab Self-Managed
- Plan: Pro subscription tier or higher
- Supported server versions: GitLab Self-Managed releases from the past year
- Authentication: Personal access token with `api` and `read_user` scopes
- Token setup note: Leave token expiration blank when following this workflow
- Account limit: One GitLab Self-Managed account per profile; use Profiles for multiple accounts
- SSH behavior: GitKraken uses the key in <kbd>Preferences &gt; SSH</kbd> unless you configure a GitLab-specific key or system SSH Agent

| Requirement | Value |
|-------------|-------|
| Plan | Pro subscription tier or higher |
| Supported server versions | GitLab Self-Managed releases from the past year |
| Authentication | Personal access token |
| Required token scopes | `api`, `read_user` |
| Token setup note | Leave expiration blank when following this workflow |
| Account limit | One GitLab Self-Managed account per profile |
| SSH behavior | Uses <kbd>Preferences &gt; SSH</kbd> unless overridden by a GitLab-specific key or system SSH Agent |

<div class='embed-container embed-container--16-9'>
  <iframe width="560" height="315" src="https://www.youtube.com/embed/BhIX7fGSM8k?ecver=1" frameborder="0" allowfullscreen></iframe>
</div>

***

## Quick Start


1. Go to <kbd>Preferences > Integrations</kbd> in GitKraken Desktop.
2. Select **GitLab Self-Managed**, enter your host domain, and click **Generate a token on GitLab**.
3. Log in to your GitLab instance, generate a Personal Access Token with the `api` and `read_user` scopes (leave expiration blank), and copy the token.
4. Paste the token into GitKraken Desktop and click **Connect**.

To configure SSH access after connecting:
- In <kbd>Preferences > Integrations</kbd>, click **Generate SSH key and add to GitLab** to generate and upload a key automatically.
- Or click **Add key to GitLab** to upload your existing SSH default.

Once connected, GitKraken Desktop lets you clone from your self-hosted repository list, add remotes, and create or view pull requests. To manage more than one GitLab Self-Managed account, use multiple [profiles](/gitkraken-desktop/profiles/) with a GitKraken Pro plan.

### What the GitLab Self-Managed integration lets you do

- Create new repositories with optional .gitignore and license files.
- Automatically generate an SSH key and upload it to GitLab Self-Managed.
- Save authentication credentials using [profiles](/gitkraken-desktop/profiles/).
- Clone from your GitLab Self-Managed repository list.
- Add and manage remotes for GitLab Self-Managed.
- Create and view pull requests.
- Manage [GitLab Self-Managed Issues](/gitkraken-desktop/gitlab-self-managed-issues/).

***

## How to authenticate with GitLab Self-Managed

> **Note:** GitKraken supports any version of GitLab Self-Managed released within the past year.


> **Note:** **Use GitLab Self-Managed integration when:** your repositories live on a self-hosted GitLab server and you need PAT-based access. <strong>Do not use the GitLab.com integration when:</strong> your environment requires self-managed host domains, self-hosted auth, or server-version compatibility checks.

To authenticate:

1. Navigate to <kbd><i class="fas fa-cog"></i> Preferences > Integrations</kbd> in the upper-right corner.

<figure>
  <img alt="Open Preferences to access Integrations" src="/wp-content/uploads/preferences@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Open Preferences to access Integrations</figcaption>
</figure>

2. Choose **Gitlab Self-Managed**. Enter your GitLab Self-Managed host domain. Click <button class='button button--success button--ui button--nolink'>Generate a token on GitLab</button> and follow the link.

<figure>
  <img alt="Connect to GitLab Self-Managed" src="/wp-content/uploads/connect-gitlab-self-managed-2025@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Connect to GitLab Self-Managed</figcaption>
</figure>

4. In your browser, log in and generate a token. Required scopes: `api` and `read_user`. Leave expiration blank.

<figure>
  <img alt="Create a personal access token for GitLab" src="/wp-content/uploads/access-token-gitlab-self-managed@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Create a personal access token for GitLab</figcaption>
</figure>

5. Copy and paste the token into GitKraken, then click <button class='button button--success button--ui button--nolink'>Connect</button>.

<figure>
  <img alt="Token successfully connected in GitKraken" src="/wp-content/uploads/connect-gitlab-self-managed-PAT-2025@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Token successfully connected in GitKraken</figcaption>
</figure>

***

## How to generate an SSH key for GitLab Self-Managed

> **Note:** GitKraken uses the SSH key from <kbd>Preferences > SSH</kbd> unless overridden with a GitLab-specific key or a system SSH Agent.

1. Open <kbd>Preferences > Integrations</kbd>.
2. Click <button class='button button--success button--ui button--nolink'>Generate SSH key and add to GitLab</button>.

<figure>
  <img alt="Generate and upload SSH key to GitLab Self-Managed" src="/wp-content/uploads/add-key-gitlab-self-managed-2025@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Generate and upload SSH key to GitLab Self-Managed</figcaption>
</figure>

You can also:

- Use <button class='button button--uiorange button--ui button--nolink'>Add key to GitLab</button> for an existing SSH Default.
- Use _Add existing SSH key_ to upload a saved key manually.

***

## How to connect multiple GitLab Self-Managed accounts

GitKraken supports one GitLab Self-Managed account per profile. Use multiple [profiles](/gitkraken-desktop/profiles/) with GitKraken Pro to manage separate accounts.

> **Note:** **Use multiple profiles when:** you need to switch between separate GitLab Self-Managed servers or identities. <strong>Don't use multiple profiles when:</strong> one self-hosted account already covers the repositories you need to manage.
