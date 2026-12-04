---
title: GitKraken Desktop Teams
description: "Invite members to your organization, assign roles, and create teams in GitKraken Desktop for Team View, shared Workspaces, and Cloud Patches."
post_date: "2022-04-22 21:13:28"
post_excerpt: "Invite members to your organization, assign roles, and create teams in GitKraken Desktop for Team View, shared Workspaces, and Cloud Patches."
product: GitKraken Desktop
feature: Teams
content_type: how-to
audience: team-lead
plan_required: Pro
role_required: [Owner, Admin]
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [teams, collaboration, roles, workspaces, cloud-patches]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-start-here"
    nav_label: "Teams"
    nav_order: 80
    nav_parent: "desktop-start-here"
    page_type: "content"
    entry_title: "Set up your team"
    entry_role: "Team lead"
    entry_desc: "Workspaces, Teams and Team View for shared repositories"
    entry_order: 20
    card_icon: "users"
    card_color: "purple"
    card_description: "Invite members, assign roles and organize teams"
    rank_math_description: "Invite members to your organization, assign roles, and create teams in GitKraken Desktop for Team View, shared Workspaces, and Cloud Patches."
---
<kbd>Last updated: December 2026</kbd>

<div style="display:flex; flex-direction:row-reverse; flex-wrap:wrap; align-items:center; gap:8px 32px; margin-bottom:24px;">
  <p style="flex:1 1 300px; margin:0;">Teams in GitKraken Desktop group the members of your organization for Team View, shared Workspaces, and Cloud Patches. You invite members, assign roles, and create teams from your organization in Preferences. Team availability depends on your GitKraken subscription tier.</p>
  <img src="/wp-content/uploads/GitKraken_Keif_referral.png" alt="" width="1154" height="931" loading="lazy" style="flex:0 0 auto; max-height:200px; width:auto; height:auto; max-width:100%; margin:0 auto;">
</div>

## Requirements and limits

- Pro accounts are limited to 1 team.
- Advanced and Business plans support multiple teams.
- Team-based collaboration features have different plan requirements: Team View requires Advanced or higher, while shared Workspaces require Pro or higher.
- Inviting members requires available licenses, and administrators may be prompted to purchase more when seats are exhausted.

Teams can be used for:
- The [Team View](/gitkraken-desktop/team-view/): View branches and files others are working on and detect potential conflicts. <em>Advanced plan and above</em>
- [Sharing a Workspace](/gitkraken-desktop/workspaces/#how-to-create-a-cloud-workspace): Manage and collaborate on a group of repositories. <em>Pro plan and above</em>
- [Sharing a Cloud Patch](/gitkraken-desktop/experimental-features): Securely send a patch file to other team members.

> **Note:** Pro accounts are limited to 1 Team. Upgrade to an <a href="https://gitkraken.dev/subscription?source=help_center&product=gitkraken">Advanced or Business plan</a> to manage multiple Teams.

***

## Quick Start


**To manage your organization:**
1. Open <kbd>Preferences</kbd> and select your organization name in the sidebar.
2. Click **Invite members** to add users by name, username, or email.
3. Use the ellipsis menu on a member's entry to change their role or remove them.

**To create a team:**
1. In the Organization section, click the **+** icon next to Teams.
2. Name your team, then add members using **Add a member**.

**To rename or delete a team:** Double-click a team name to rename it. Use the ellipsis menu to delete it.

**To remove a team member:** Select the team, then use the ellipsis menu on the member's entry.

Teams are accessible under <kbd>Preferences > Organization</kbd>. Pro accounts support one team. Advanced and Business plans support multiple teams.

***

## How to manage your organization

To manage team members in your Organization:
1. Open <kbd><strong>Preferences</strong></kbd>
2. Select your Organization name from the sidebar

<figure>
  <img src="/wp-content/uploads/organization-2025-2.png" class="help-center-img img-bordered" alt="Navigating to the organization management panel in GitKraken Desktop via Preferences, allowing users to view members, assign roles, and manage teams.">
  <figcaption style="text-align:center; color:#888">Access your organization from the Preferences sidebar.</figcaption>
</figure>

You can:
- <button class="button button--success button--ui button--nolink">Invite members</button> by name, username, or email
- Change roles or remove users via the <i class="fas fa-ellipsis-h"></i> menu

<figure>
  <img src="/wp-content/uploads/edit-users-2025.png" class="help-center-img img-bordered" alt="GitKraken Desktop organization settings showing how admins can manage user permissions, including promoting to admin, assigning billing contact, or removing members.">
  <figcaption style="text-align:center; color:#888">Admins and Owners can edit roles or remove users.</figcaption>
</figure>

If no additional licenses are available, you’ll be prompted to purchase one when inviting a new member.

***

## How to manage teams

Create a new Team by clicking the <i class="fas fa-plus-square" style="color:green"></i> icon.

<figure>
  <img src="/wp-content/uploads/add-team-2025-2.png" class="help-center-img img-bordered" alt="GitKraken Desktop organization view showing how to create a new team to group users by project or department.">
  <figcaption style="text-align:center; color:#888">Click the + icon to group users into a team.</figcaption>
</figure>

You can:
- Delete a team via the <i class="fas fa-ellipsis-h"></i> menu
- Rename a team by double-clicking its name

<figure>
  <img src="/wp-content/uploads/delete-team-2025.png" class="help-center-img img-bordered" alt="GitKraken Desktop team settings menu showing how to delete a team, helping admins manage organization structure and remove outdated groups.">
  <figcaption style="text-align:center; color:#888">Use the menu to delete a team.</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/rename-team-2025.png" class="help-center-img img-bordered" alt="Renaming a team in GitKraken Desktop by editing the team name field, allowing users to keep team structures accurate and up to date.">
  <figcaption style="text-align:center; color:#888">Double-click a team name to rename it.</figcaption>
</figure>

### How to manage team members

To add users to a Team:
1. Select the Team
2. Click <button class="button button--success button--ui button--nolink">Add a member</button>

Remove a user by selecting <i class="fas fa-ellipsis-h"></i> on their entry.

***

## How suggested members work

GitKraken Desktop can suggest users who contribute to the current repository but aren’t in your Organization. Invite them to collaborate.

<figure>
  <img src="/wp-content/uploads/suggested-members-2025.png" class="help-center-img img-bordered" alt="GitKraken Desktop identifying contributors to suggest as members, helping admins quickly invite relevant collaborators based on repository activity.">
  <figcaption style="text-align:center; color:#888">Suggested users based on repository activity.</figcaption>
</figure>
