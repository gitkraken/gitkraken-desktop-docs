---
title: Team View in GitKraken Desktop
description: "See which branch each teammate has checked out and which files they are changing with Team View in GitKraken Desktop, plus a warning where your edits overlap."
post_date: "2022-04-22 21:13:28"
post_excerpt: "See which branch each teammate has checked out and which files they are changing with Team View in GitKraken Desktop, plus a warning where your edits overlap."
product: GitKraken Desktop
feature: Team View
content_type: how-to
audience: team-lead
plan_required: Advanced
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [team-view, collaboration, conflicts, activity, teams]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-working-with-repositories"
    nav_label: "Team View"
    nav_order: 160
    nav_parent: "desktop-working-with-repositories"
    page_type: "content"
    card_icon: "users-group"
    card_color: "amber"
    card_description: "See what teammates are working on and spot conflicts"
    rank_math_description: "See which branch each teammate has checked out and which files they are changing with Team View in GitKraken Desktop, plus a warning where your edits overlap."
---
<kbd>Last updated: December 2026</kbd>

Team View in GitKraken Desktop shows each teammate’s checked-out branch, local file changes, and activity status, so you can spot overlapping edits and potential conflicts earlier.

> **Note:** Team View is only available for Advanced subscription tiers or higher. See the <a href="/gitkraken-desktop/teams/">Teams</a> page for more information on managing teams.

## Requirements and limits

- Plan: Advanced subscription tier or higher
- Team requirement: You must belong to a team and select it in <kbd>Preferences &gt; Team</kbd>
- Shared data: Checked-out branch, local file changes, and activity status
- Conflict signal: Team View highlights overlapping local changes with an orange warning icon
- Privacy control: Disable **Share work-in-progress status with my team** to opt out
- Status scope: Users can set themselves to Active or Away; this affects what teammates see

***

## Quick Start


**To enable Team View:**
1. Go to <kbd>Preferences > Team</kbd> and select a team from the dropdown.
2. Optionally check **Use this as the default for all repositories** to persist the selection.

**What Team View shows:**
- Each teammate's currently checked-out branch
- Files with local, uncommitted changes per team member
- Lines added by teammates appear in green; removed lines appear in red
- An orange warning icon appears on files where you and a teammate have overlapping local changes

**To set your status:** Click the circle icon in the top-right corner or use the Profile/Account menu to toggle between Active and Away.

**To stop sharing your work-in-progress:** Disable **Share work-in-progress status with my team** in <kbd>Preferences > General</kbd>.

Team View requires an Advanced plan or higher. Access it from the Team icon in the toolbar.

***

## How to select a team

Select any team you're a member of from the Team dropdown. You can also choose a team for the repository in <kbd>Preferences > Team</kbd>, and optionally check <em>Use this as the default for all repositories</em>.

> **Note:** **Use Team View when:** you want early visibility into teammate activity and overlapping local changes in the same repository. <strong>Don't use it as your only coordination mechanism when:</strong> the work requires broader planning or decisions that still need direct team communication.

For each team member, Team View displays their checked-out branch and any files with local, uncommitted changes.

<figure>
  <img src="/wp-content/uploads/team-view-2025@2x.png" class="help-center-img img-bordered" alt="Team View showing branches and files with changes">
  <figcaption style="text-align:center; color:#888">See teammates' active branches and modified files</figcaption>
</figure>

Lines added by a teammate appear in <span style="color: green;">green</span>, and removed lines in <span style="color: red;">red</span>. If you and a teammate have local changes in the same file, GitKraken displays an <i class="fas fa-exclamation-triangle" style="color:orange"></i> icon to signal a potential conflict.

<figure>
  <img src="/wp-content/uploads/team-view-conflict-2025@2x.png" class="help-center-img img-bordered" alt="Warning icon on file with overlapping edits">
  <figcaption style="text-align:center; color:#888">Potential conflict warning icon on a file</figcaption>
</figure>

Learn more about [how to create a team](/gitkraken-desktop/teams/).

***

## How status indicators work

The <i class="fas fa-circle" style="color:green"></i> **status** icon appears on team member avatars to show who is currently active in GitKraken Desktop. This indicator is visible in both the Team View and the Organization section of Preferences.

> **Note:** **Use status indicators when:** you want a lightweight signal of who is active or away in GitKraken Desktop. <strong>Don't treat them as a full availability guarantee when:</strong> you need confirmation that someone is ready to respond or review work.

<figure>
  <img src="/wp-content/uploads/status-in-teams.png" class="help-center-img img-bordered" alt="Avatars with status circles in Team View">
  <figcaption style="text-align:center; color:#888">Status icons display user activity</figcaption>
</figure>

Users can set their own status to “Active” or “Away” from the circle icon in the top-right corner or via the <kbd>Profile/Account</kbd> menu.

<figure>
  <img src="/wp-content/uploads/active-away-2025@2x.png" class="help-center-img img-bordered" alt="Status toggle in Profile dropdown">
  <figcaption style="text-align:center; color:#888">Manually set your status as Active or Away</figcaption>
</figure>

***

## How to opt out of Team View

You can opt out of team sharing by disabling <em>Share work-in-progress status with my team</em> in <kbd>Preferences > General</kbd>.

> **Note:** **Opt out when:** you do not want to share work-in-progress status with your team from this machine or repository context. <strong>Don't opt out when:</strong> your team relies on Team View to spot conflicts early and coordinate overlapping work.

<figure>
  <img src="/wp-content/uploads/team-setting@2x.png" class="help-center-img img-bordered" alt="Setting to disable team sharing">
  <figcaption style="text-align:center; color:#888">Disable sharing work-in-progress status</figcaption>
</figure>

***

## More team features

Take advantage of these additional collaboration tools:

- [Group users](/gitkraken-desktop/teams/) – Create and manage teams in your GitKraken organization.
- [Share a Workspace](/gitkraken-desktop/workspaces/#how-to-create-a-cloud-workspace) – Manage and collaborate across repositories. <em>Pro plan and above</em>.
- [Share a Cloud Patch](experimental-features/#elementor-toc__heading-anchor-3) – Send a patch file to teammates securely.
