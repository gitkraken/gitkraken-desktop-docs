---
title: Bitbucket Integration with GitKraken Desktop
description: Connect GitKraken Desktop with Bitbucket to clone repositories, manage pull requests, and configure SSH authentication.
post_date: "2022-04-22 21:13:28"
post_excerpt: "Connect GitKraken Desktop with Bitbucket to clone repositories, manage pull requests, and configure SSH authentication."
product: GitKraken Desktop
feature: Bitbucket Integration
content_type: how-to
audience: developer
plan_required: Pro
os_support: [Windows, macOS, Linux]
git_hosts: [Bitbucket]
integrations: [Bitbucket]
hosted_variant: cloud
status: GA
last_verified: 2026-12
llms_include: true
tags: [bitbucket, integration, oauth, ssh, pull-requests]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-integrations-with-git-providers"
    nav_label: "Bitbucket"
    nav_order: 50
    nav_parent: "desktop-integrations-with-git-providers"
    page_type: "content"
    card_icon: "brand-bitbucket"
    card_color: "blue"
    card_description: "Clone repositories and manage pull requests on Bitbucket.org"
    rank_math_description: "Connect GitKraken Desktop with Bitbucket to clone repositories, manage pull requests, and configure SSH authentication."
---
<kbd>Last updated: December 2026</kbd>

Bitbucket.org repositories and pull requests are available in GitKraken Desktop once you connect Bitbucket through your GitKraken account. You can then pick repositories from your Bitbucket list when you clone, see forks when you add remotes, set up SSH, and create and view pull requests.

## Requirements and limits

- Integration covered here: Bitbucket.org
- Authentication: Browser-based Bitbucket connection through your GitKraken account (sign in to GitKraken Desktop first)
- Account limit: 1 Bitbucket account per profile; multiple accounts require multiple profiles and a GitKraken Pro subscription
- SSH behavior: GitKraken Desktop uses the key in <kbd>Preferences &gt; SSH</kbd> unless you configure a Bitbucket-specific key or use your system SSH Agent
- Reviewers: You see pull request reviewers only if you have Project Admin permissions on the repository

| Workflow | Supported | Notes |
|----------|-----------|-------|
| Connect Bitbucket account | Yes | Browser-based connection through your GitKraken account |
| Clone and browse repositories | Yes | Uses the integrated repository list |
| SSH key generation and upload | Yes | Uses GitKraken SSH settings unless overridden |
| Create and view pull requests | Yes | Supported directly in GitKraken Desktop |
| Add reviewers to pull requests | Partial | Reviewer visibility depends on Project Admin permissions |
| Multiple Bitbucket accounts | Yes | Requires separate profiles and a Pro subscription |

***

## Quick Start


1. Go to <kbd>Preferences > Integrations</kbd> in GitKraken Desktop.
2. Select **Bitbucket** and click **Connect to Bitbucket**. If you are signed out of your GitKraken account, sign in first.
3. Finish connecting in your browser at gitkraken.dev. If asked, log in to Bitbucket.

To configure SSH access after connecting:
1. In <kbd>Preferences > Integrations</kbd>, click **Generate SSH key and copy to clipboard**.
2. Paste the key into your Bitbucket account SSH settings.

After you connect, GitKraken Desktop shows your Bitbucket repositories when you clone, lists forks when you add remotes, and lets you create and view pull requests. To manage more than 1 Bitbucket account, use multiple [profiles](/gitkraken-desktop/profiles/) with a GitKraken Pro plan.

### What the Bitbucket integration lets you do

- Create new repositories on your Bitbucket account with .gitignore and license templates.
- Generate and copy an SSH key pair for Bitbucket.
- Save authentication in reusable [profiles](/gitkraken-desktop/profiles/).
- Clone from a personalized Bitbucket repository list.
- Add and manage remotes from Bitbucket.
- Create and view pull requests in GitKraken Desktop.

<div class='embed-container embed-container--16-9'>
  <iframe width='560' height='315' src='https://www.youtube.com/embed/sQ4ouJpAeR8?rel=0&vq=hd1080' frameborder='0' allowfullscreen></iframe>
</div>

***

## How to connect Bitbucket

> **Note:** **Before you start:** sign in to your GitKraken account. Bitbucket connects through your GitKraken account, so you can also use the connection on your other computers and profiles. See <a href="/gitkraken-desktop/integrations/#how-integrations-connect-through-your-gitkraken-account">How integrations connect through your GitKraken account</a>.

To authenticate with Bitbucket:

1. Go to <kbd><i class="fas fa-cog"></i> Preferences > Integrations</kbd> in the upper-right corner.

<figure>
  <img alt="Open Preferences to configure integrations" src="/wp-content/uploads/preferences@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Open Preferences to configure integrations</figcaption>
</figure>

2. Select <strong>Bitbucket</strong> and click <button class='button button--success button--ui button--nolink'>Connect to Bitbucket</button>.

<figure>
  <img alt="Preferences > Integrations > Bitbucket in GitKraken Desktop: the Bitbucket card reads Not Connected with a Connect to Bitbucket button, and a Manage Integrations button sits at the top right of the pane." src="/wp-content/uploads/connect-bitbucket-2025-v3@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Click to authenticate via Bitbucket</figcaption>
</figure>

3. Your default browser opens gitkraken.dev. Log in to Bitbucket if asked, then follow the prompts to return to GitKraken Desktop. The Bitbucket card then reads **Connected to your Bitbucket integration**.

<figure>
  <img alt="Login success prompt from Bitbucket" src="/wp-content/uploads/bitbucket-success-1@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Login success prompt from Bitbucket</figcaption>
</figure>

***

## How to generate SSH keys for Bitbucket

> **Note:** GitKraken Desktop uses your SSH key from <kbd>Preferences > SSH</kbd> unless you configure a Bitbucket-specific key or enable your system SSH Agent.

After you connect Bitbucket:

1. Go to <kbd>Preferences > Integrations</kbd>.
2. Click <button class='button button--success button--ui button--nolink'>Generate SSH key and copy to clipboard</button>.
3. Paste the key into your Bitbucket account settings.

<figure>
  <img alt="Copy and add your new SSH key to Bitbucket" class="img-bordered center aligncenter" decoding="async" src='/wp-content/uploads/ssh-bitbucket-2025@2x.png' class="img-bordered" class="help-center" style="display:inline-block;">
  <figcaption style="color:#888; text-align:center">Copy and add your new SSH key to Bitbucket</figcaption>
</figure>

### How to move SSH remotes to ssh.bitbucket.org

On November 12, 2026, Bitbucket Cloud stops accepting SSH connections to `bitbucket.org`. SSH remotes must use `ssh.bitbucket.org` instead. GitKraken Desktop recognizes remotes on `ssh.bitbucket.org` as Bitbucket remotes, so they use your Bitbucket integration's SSH key.

From November 12, 2026, when a fetch, pull, or push fails on an SSH remote that still uses `bitbucket.org`, GitKraken Desktop shows a **Bitbucket SSH host has changed** notification. To move the remote:

1. Click **Update remote** in the notification. If remotes failed in more than 1 repository, the button reads **Update remotes**.
2. GitKraken Desktop changes the remote's SSH URLs to `ssh.bitbucket.org` and shows **Remote updated**.

<figure>
  <img src="/wp-content/uploads/gkd-bitbucket-ssh-host-01-v2@2x.png" style="max-width: 50%; height: auto; margin: 0 auto;" class="help-center-img img-bordered" alt="GitKraken Desktop notification titled &quot;Bitbucket SSH host has changed&quot;: &quot;Fetch failed for 'origin'. Bitbucket no longer accepts SSH connections to bitbucket.org, and SSH remotes now need to use ssh.bitbucket.org.&quot; with the Update remote button.">
  <figcaption style="color:#888; text-align:center">The notification for a remote that still uses bitbucket.org</figcaption>
</figure>

- If a clone from `bitbucket.org` fails, the notification has no button. Clone again with the `ssh.bitbucket.org` URL.
- If a `url.*.insteadOf` or `url.*.pushInsteadOf` rule in your Git config points to `bitbucket.org`, the notification asks you to change that rule to `ssh.bitbucket.org` instead.

***

## What Bitbucket OAuth enables in GitKraken Desktop

> **Note:** **Use the Bitbucket integration when:** you want repository discovery, remotes, and pull request workflows tied to Bitbucket.org inside GitKraken Desktop. <strong>For self-hosted Bitbucket:</strong> see <a href="/gitkraken-desktop/bitbucket-data-center/">Bitbucket Data Center</a>.

With Bitbucket connected, GitKraken Desktop shows:

- A searchable list of Bitbucket repositories when cloning:

<figure>
  <img alt="Cloning from your Bitbucket repositories" src="/wp-content/uploads/clone@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Cloning from your Bitbucket repositories</figcaption>
</figure>

- A list of forks when adding remotes:

<figure>
  <img alt="Forks available for remote setup" src="/wp-content/uploads/remote@2x.png" class="help-center-img img-bordered">
  <figcaption style="color:#888; text-align:center">Forks available for remote setup</figcaption>
</figure>

You can still enter repository URLs manually.

***

## How to connect multiple Bitbucket accounts

GitKraken Desktop supports 1 Bitbucket account per profile. With GitKraken Pro, use multiple [profiles](/gitkraken-desktop/profiles/) to manage several Bitbucket identities.

> **Note:** **Use multiple profiles when:** you need separate Bitbucket identities or workspaces in the same GitKraken Desktop install. <strong>Do not use multiple profiles when:</strong> one Bitbucket account already covers the repositories you work with.

## How Bitbucket pull request reviewers work

Bitbucket supports pull request reviewers. If you have Project Admin permissions on the repository, GitKraken Desktop shows reviewer details.
