---
title: GitKraken Desktop + GitLab Self-Managed Issues Integration
description: "GitKraken Desktop shows issues from GitLab Self-Managed 13.1 or newer in the Left Panel, view-only for Community users and editable on paid plans."
post_date: "2022-04-22 21:13:28"
post_excerpt: "GitKraken Desktop shows issues from GitLab Self-Managed 13.1 or newer in the Left Panel, view-only for Community users and editable on paid plans."
product: GitKraken Desktop
feature: GitLab Self-Managed Issues Integration
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [GitLab Self-Managed]
integrations: [GitLab Self-Managed]
hosted_variant: self-hosted
status: GA
last_verified: 2026-12
llms_include: true
tags: [gitlab-self-managed, issues, self-hosted, filters, branching]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-integrations-with-issue-trackers"
    nav_label: "GitLab Self-Managed Issues"
    nav_order: 70
    nav_parent: "desktop-integrations-with-issue-trackers"
    page_type: "content"
    card_icon: "brand-gitlab"
    card_color: "green"
    card_description: "Issues from GitLab Self-Managed"
    rank_math_description: "GitKraken Desktop shows issues from GitLab Self-Managed 13.1 or newer in the Left Panel, view-only for Community users and editable on paid plans."
---

<kbd>Last updated: December 2026</kbd>

Issues from your GitLab Self-Managed instance load in the ISSUES section of the GitKraken Desktop Left Panel, where you can preview, filter, and open issue details. This integration shares the GitLab Self-Managed connection, requires GitLab Self-Managed 13.1 or newer, and is view-only for Community users.

> **Note:** The GitLab Self-Managed Issues integration is view-only for Community users. To unlock all features, consider upgrading to a <a href="https://gitkraken.com/pricing?source=help_center&product=gitkraken">paid GitKraken license</a>.

## Requirements and limits

- Integration covered here: GitLab Self-Managed Issues
- Server version: GitLab Self-Managed 13.1 or newer
- Connection model: Shares the same connection as the GitLab Self-Managed integration
- Community plan: View-only access
- Full issue workflows: Paid GitKraken license required for editing, branching, and full issue management

| Capability | Community | Paid plans | Server/version note |
|------------|-----------|------------|---------------------|
| Preview issues | Yes | Yes | Requires GitLab Self-Managed 13.1 or newer |
| Create issues | No | Yes | Requires GitLab Self-Managed 13.1 or newer |
| Edit issue details | No | Yes | Requires GitLab Self-Managed 13.1 or newer |
| Create branches from issues | No | Yes | Requires GitLab Self-Managed 13.1 or newer |
| Filter issues | Yes | Yes | Uses the shared self-managed connection |

---

## Requirements

> **Warning:** This integration requires GitLab Self-Managed version 13.1 or newer.

---

## Quick Start


1. Connect your GitLab Self-Managed instance from <kbd>Preferences > Integrations</kbd> by following the GitLab Self-Managed authentication flow.
2. Open the **ISSUES** section in the Left Panel to load issues from the connected instance.
3. Preview, filter, and open issue details directly in GitKraken Desktop.

To edit issues, create issue-based branches, or open issues in GitLab Self-Managed, use the same workflows documented for [GitLab Issues](/gitkraken-desktop/gitlab-issues/).

---

## How to connect the GitLab Self-Managed Issues integration

The GitLab Self-Managed and GitLab Self-Managed Issues integrations share the same connection.

> **Note:** **Use GitLab Self-Managed Issues in GitKraken Desktop when:** you already have the self-managed GitLab integration connected and want issue workflows next to your repository work. <strong>Connect GitLab Self-Managed first when:</strong> you still need to configure the underlying self-managed GitLab connection.

Set up the integration from the ISSUES section in the Left Panel or from <kbd>Preferences > Integrations</kbd>.

Follow these [GitLab Self-Managed authentication steps](/gitkraken-desktop/gitlab-self-hosted/#how-to-authenticate-with-gitlab-self-managed) to connect your instance.

---

## What the GitLab Self-Managed Issues integration supports

Once connected, the GitLab Self-Managed Issues integration provides the same functionality as the GitLab Issues integration:

> **Note:** **Use the in-app issue workflow when:** you want issue context, filtering, and branching without leaving GitKraken Desktop. <strong>Don't rely on it alone when:</strong> you need broader project-management features outside the issue workflows documented here.

- [Preview GitLab Issues](/gitkraken-desktop/gitlab-issues/#how-to-preview-gitlab-issues)
- [View and Edit GitLab Issue Details](/gitkraken-desktop/gitlab-issues/#how-to-view-and-edit-gitlab-issue-details)
- [Create GitLab Issues](/gitkraken-desktop/gitlab-issues/#how-to-create-a-new-gitlab-issue)
- [Create GitLab Filters](/gitkraken-desktop/gitlab-issues/#how-to-create-gitlab-issue-filters)
- [Create Branch from Issue](/gitkraken-desktop/gitlab-issues/#how-to-create-branches-from-gitlab-issues)
- [Shortcuts to view Issues in GitLab](/gitkraken-desktop/gitlab-issues/#how-to-copy-an-issue-link-or-open-it-in-gitlab)
