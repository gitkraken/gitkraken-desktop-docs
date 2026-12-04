---
title: Create and Manage GitHub Actions Workflows in GitKraken Desktop
description: "Create, edit, and delete GitHub Actions workflows from GitKraken Desktop by committing the YAML files in your repository's .github/workflows directory."
post_date: "2022-04-22 21:13:28"
post_excerpt: "Create, edit, and delete GitHub Actions workflows from GitKraken Desktop by committing the YAML files in your repository's .github/workflows directory."
product: GitKraken Desktop
feature: GitHub Actions
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [GitHub]
integrations: [GitHub]
hosted_variant: cloud
status: GA
last_verified: 2026-11
llms_include: true
tags: [github-actions, workflows, yaml, automation, github]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-git-workflows-and-extensions"
    nav_label: "GitHub Actions"
    nav_order: 40
    nav_parent: "desktop-git-workflows-and-extensions"
    page_type: "content"
    card_icon: "brand-github"
    card_color: "amber"
    card_description: "Manage GitHub Actions workflow files"
    rank_math_description: "Create, edit, and delete GitHub Actions workflows from GitKraken Desktop by committing the YAML files in your repository's .github/workflows directory."
---

<kbd>Last updated: November 2026</kbd>

GitHub Actions workflows in GitKraken Desktop are managed by editing the YAML files stored in your repository's `.github/workflows` directory. As of GitKraken Desktop 11.10, workflow management is no longer available from the Left Panel, so you create, edit, and delete workflows by committing changes to those files.

## Requirements and limits

- GitKraken Desktop 11.10 and later manages workflows by editing files in your repository instead of using a Left Panel Actions view.
- Store workflow definitions in the repository's `.github/workflows` directory.
- Creating, editing, and deleting workflows requires staging and committing the YAML file changes.
- Existing GitHub Actions workflows continue to run after the Left Panel deprecation; only the management workflow changed.

<div class='embed-container embed-container--16-9'>
    <iframe width='560' height='315' src='https://www.youtube.com/embed/qr3vwIvXUfc?rel=0&vq=hd1080' frameborder='0' allowfullscreen></iframe>
</div>

***

> **Warning:** **Deprecation notice 🧟 — GitKraken Desktop 11.10:** GitHub Actions has been removed from the Left Panel to simplify navigation. Existing workflows will continue to run normally. To update workflow files, edit and commit them directly within your repository.


## Quick Start


**To create a workflow:**
1. In your repository, create a `.github/workflows` directory if one does not already exist.
2. Add a new YAML workflow file to that directory.
3. Stage and commit the file. GitHub Actions detects and registers the workflow automatically.

**To edit an existing workflow:**
1. Open the workflow file from your repository's `.github/workflows` directory.
2. Make your changes, then stage and commit them.

**To delete a workflow:**
1. Delete the workflow YAML file from your repository's `.github/workflows` directory.
2. Stage and commit the deletion. GitHub Actions stops running the deleted workflow.

For workflow syntax, triggers, and advanced configuration options, refer to the [GitHub Actions Documentation](https://docs.github.com/en/actions).

---

## How to manage GitHub Actions workflows in GitKraken Desktop

As of version 11.10, GitHub Actions workflow management is handled by editing YAML files directly in your repository’s `.github/workflows` directory.

### How to create a workflow

1. Navigate to your repository’s `.github/workflows` directory. Create it if it does not already exist.
2. Add a new YAML file for your workflow.
3. Stage and commit the file. GitHub Actions automatically detects and registers the new workflow.

### How to edit a workflow

1. Open the workflow file from your repository’s `.github/workflows` directory.
2. Make your changes.
3. Stage and commit the updated file.

### How to delete a workflow

1. Delete the workflow YAML file from your repository’s `.github/workflows` directory.
2. Stage and commit the deletion. GitHub Actions stops running the deleted workflow.

---

## Where to learn more about GitHub Actions syntax

For workflow syntax, best practices, and advanced automation examples, visit the [GitHub Actions Documentation](https://docs.github.com/en/actions).
