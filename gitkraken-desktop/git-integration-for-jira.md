---
title: GitKraken Desktop + Git Integration for Jira
description: "The Git Integration for Jira app links Jira Cloud and GitKraken Desktop, so you can open file diffs and commits in Jira and open GitKraken Desktop from Jira."
post_date: "2022-04-22 21:13:28"
post_excerpt: "The Git Integration for Jira app links Jira Cloud and GitKraken Desktop, so you can open file diffs and commits in Jira and open GitKraken Desktop from Jira."
product: Git Integration for Jira
feature: GitKraken Desktop Integration
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [Jira Cloud]
integrations: [Jira Cloud, Git Integration for Jira]
hosted_variant: cloud
status: GA
last_verified: 2026-12
llms_include: true
tags: [jira, integration, commits, diffs, navigation]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-integrations-with-issue-trackers"
    nav_label: "Git Integration for Jira"
    nav_order: 30
    nav_parent: "desktop-integrations-with-issue-trackers"
    page_type: "content"
    card_icon: "link"
    card_color: "green"
    card_description: "Move between Jira issues and GitKraken Desktop"
    rank_math_description: "The Git Integration for Jira app links Jira Cloud and GitKraken Desktop, so you can open file diffs and commits in Jira and open GitKraken Desktop from Jira."
---

<kbd>Last updated: December 2026</kbd>

GitKraken Desktop works with the <a href="https://marketplace.atlassian.com/apps/4984/git-integration-for-jira?product=gitkraken&source=help_center" target="_blank">Git Integration for Jira</a> app so you can jump between Jira issues, commits, and file diffs when your team works in Jira Cloud.

## Requirements and limits

- Scope: Navigation between GitKraken Desktop and Jira via Git Integration for Jira
- Jira requirement: Jira Cloud integration must already be connected in GitKraken Desktop
- Repository requirement: Set <kbd>Preferences &gt; Issue Tracker</kbd> to Jira Cloud for the relevant repository
- Project requirement: A Jira project must be selected in the Left Panel
- App dependency: The Git Integration for Jira app must be installed on the same Jira Cloud instance
- Workflow scope: Navigation between Jira, commits, and file diffs rather than general Jira issue management

---

## What this integration requires

Before using this integration, ensure the following:

1. Connect the [Jira Cloud Integration](/gitkraken-desktop/jira/) in GitKraken Desktop.
2. Set <kbd>Preferences > Issue Tracker</kbd> to use Jira Cloud for the relevant repository.
3. Select a Jira Project in the Left Panel.
4. The Git Integration for Jira app must be installed on the same Jira Cloud instance.

---

## How to open a file diff in Jira

Once connected, a <strong>Open in Jira</strong> button appears in the [file diff view](/gitkraken-desktop/diff/). Clicking this opens the specific file diff in your Jira instance.

<figure>
  <img src="/wp-content/uploads/open-in-jira-2025@2x.png" class="help-center-img img-bordered" alt="Open file diff in Jira from GitKraken">
  <figcaption style="text-align: center; color: #888">Open file diff in Jira from GitKraken.</figcaption>
</figure>

---

## How to open Jira to a commit

Right-click any commit in the graph and choose <strong>Open in Jira</strong>. This launches Jira focused on the selected commit.

<figure>
  <img src="/wp-content/uploads/open-jira-to-commit-2025@2x.png" class="help-center-img img-bordered" alt="Open Jira to a commit from GitKraken">
  <figcaption style="text-align: center; color: #888">Open Jira to a commit from GitKraken.</figcaption>
</figure>

---

## How to open GitKraken Desktop from Jira

Within Jira, Git Integration for Jira adds buttons to open commits and diffs in GitKraken. Look for the GitKraken logo to launch GitKraken Desktop for a deeper view.

<figure>
  <img src="/wp-content/uploads/open-in-gitkraken-2025@2x.png" class="help-center-img img-bordered" alt="Open GitKraken from a Jira issue via Git Integration">
  <figcaption style="text-align: center; color: #888">Open GitKraken from a Jira issue via Git Integration.</figcaption>
</figure>
