---
title: GitKraken Desktop & Jira Data Center Issues Integration
description: "GitKraken Desktop connects to Jira Data Center 8.4 or newer with a Personal Access Token, so you can preview, create, and manage Jira issues."
post_date: "2022-04-22 21:13:28"
post_excerpt: "GitKraken Desktop connects to Jira Data Center 8.4 or newer with a Personal Access Token, so you can preview, create, and manage Jira issues."
product: GitKraken Desktop
feature: Jira Data Center Integration
content_type: how-to
audience: developer
plan_required: Advanced
os_support: [Windows, macOS, Linux]
git_hosts: [Jira Data Center]
integrations: [Jira Data Center]
hosted_variant: self-hosted
status: GA
last_verified: 2026-12
llms_include: true
tags: [jira-data-center, issues, pat, self-hosted, jql]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-integrations-with-issue-trackers"
    nav_label: "Jira Data Center Issues"
    nav_order: 20
    nav_parent: "desktop-integrations-with-issue-trackers"
    page_type: "content"
    card_icon: "ticket"
    card_color: "green"
    card_description: "Connect Jira Data Center with a personal access token"
    rank_math_description: "GitKraken Desktop connects to Jira Data Center 8.4 or newer with a Personal Access Token, so you can preview, create, and manage Jira issues."
---

<kbd>Last updated: December 2026</kbd>

Teams that run self-hosted Jira Data Center 8.4 or newer can preview, create, and manage Jira issues from the GitKraken Desktop Left Panel. The integration connects with a Personal Access Token instead of the Jira Cloud authorization flow and requires an Advanced subscription tier or higher.

## Requirements and limits

- Integration covered here: Jira Data Center
- Plan: Advanced subscription tier or higher
- Server version: Jira Data Center 8.4 or newer
- Authentication: Personal Access Token
- SSO note: Some single sign-on configurations are not supported
- Feature scope: Uses the same issue workflows documented for the Jira Cloud integration once connected

| Requirement | Value |
|-------------|-------|
| Plan | Advanced subscription tier or higher |
| Server version | Jira Data Center 8.4 or newer |
| Authentication | Personal Access Token |
| Single sign-on | Some SSO configurations are not supported |
| Feature scope | Uses the same issue workflows documented for the Jira Cloud integration once connected |

<div class='embed-container embed-container--16-9'>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/On83cso-w3U" frameborder="0" allowfullscreen></iframe>
</div>

---

## Requirements

> **Warning:** This integration is only available for <a href="https://www.gitkraken.com/pricing" target="_blank">Advanced subscription tiers</a> or higher.


> **Note:** The Jira Data Center integration requires Jira version 8.4 or newer. Some SSO (single sign-on) configurations are not supported.

---

## Quick Start


1. Go to <kbd>Preferences > Integrations</kbd> or open the **ISSUES** section in the Left Panel.
2. Enter your Jira Data Center host domain and a Personal Access Token from your Jira instance.
3. Once connected, preview issues, open issue details, create issues, and create issue-based branches using the same workflows documented for Jira.

---

## How to connect Jira Data Center

Set up the integration from the ISSUES section in the Left Panel or from <kbd>Preferences > Integrations</kbd>. If you don't see the ISSUES section, right-click any header in the Left Panel and enable it from the context menu.

> **Note:** **Use Jira Data Center integration when:** your organization runs self-hosted Jira Data Center and requires PAT-based setup. <strong>Don't use the Jira Cloud flow when:</strong> your environment depends on self-hosted server versions, PAT authentication, or Data Center-specific compatibility.

<figure>
  <img src="/wp-content/uploads/connect-jira-dc-issues-2025@2x.png" class="help-center-img img-bordered" alt="Open Jira Data Center integration settings">
  <figcaption style="text-align: center; color: #888">Open Jira Data Center integration settings.</figcaption>
</figure>

Enter your Host Domain URL and a Personal Access Token generated in your Jira Data Center instance.

<figure>
  <img src="/wp-content/uploads/connect-jira-dc-2025@2x.png" class="help-center-img img-bordered" alt="Enter domain and access token for Jira Data Center">
  <figcaption style="text-align: center; color: #888">Enter domain and access token for Jira Data Center.</figcaption>
</figure>

Once connected, GitKraken Desktop will confirm the integration.

<figure>
  <img src="/wp-content/uploads/connected-jira-dc-2025@2x.png" class="help-center-img img-bordered" alt="Successful Jira Data Center connection">
  <figcaption style="text-align: center; color: #888">Successful Jira Data Center connection.</figcaption>
</figure>

---

## What the Jira Data Center integration supports

The Jira Data Center integration includes the same functionality as the Jira Cloud integration:

> **Note:** **Use the in-app Jira workflow when:** you want issue preview, issue creation, and issue-based branching inside GitKraken Desktop. <strong>Don't rely on it alone when:</strong> you need Jira administration or broader project workflows outside the integration scope.

- [Preview Jira Issues](/gitkraken-desktop/jira/#how-to-preview-jira-issues)
- [View Jira Issue Details](/gitkraken-desktop/jira/#how-to-view-jira-issue-details)
- [Create New Jira Issue](/gitkraken-desktop/jira/#how-to-create-a-new-jira-issue)
- [Create Filters](/gitkraken-desktop/jira/#how-to-create-jira-filters)
- [Create Branch from Issue](/gitkraken-desktop/jira/#how-to-create-branches-from-jira-issues)
- [Copy Issue link or View in Jira](/gitkraken-desktop/jira/#how-to-copy-an-issue-link-or-open-it-in-jira)

For more information on each feature, refer to the [Jira Cloud integration guide](/gitkraken-desktop/jira/).
