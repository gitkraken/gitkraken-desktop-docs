---
title: Hide and Solo Branches in GitKraken Desktop
description: "Hide and Solo in GitKraken Desktop reduce Commit Graph clutter by hiding branches, tags, remotes, and stashes or showing only the ones you solo."
post_date: "2022-04-22 21:13:28"
post_excerpt: "Hide and Solo in GitKraken Desktop reduce Commit Graph clutter by hiding branches, tags, remotes, and stashes or showing only the ones you solo."
product: GitKraken Desktop
feature: Hide and Solo
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-11
llms_include: true
tags: [hide, solo, branches, commit-graph, left-panel]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-working-with-repositories"
    nav_label: "Hide and Solo"
    nav_order: 80
    nav_parent: "desktop-working-with-repositories"
    page_type: "content"
    card_icon: "eye-off"
    card_color: "amber"
    card_description: "Hide or solo branches, tags, remotes and stashes"
    rank_math_description: "Hide and Solo in GitKraken Desktop reduce Commit Graph clutter by hiding branches, tags, remotes, and stashes or showing only the ones you solo."
---
<kbd>Last updated: November 2026</kbd>

Hide and Solo help you reduce Commit Graph clutter in GitKraken Desktop without changing your repository. Use Hide to temporarily remove branches, tags, remotes, or stashes from view, and use Solo to focus only on the references you want to inspect when reviewing history or navigating a busy graph.

## Requirements and limits

- Hide and Solo only change what is visible in the Commit Graph; they do not modify your repository data.
- You can hide or solo branches, tags, remotes, and stashes from the Left Panel.
- Solo mode keeps only the references you explicitly solo visible until you unsolo them.
- Bulk hide and show actions are available from the Left Panel section headers for Remotes, Tags, Branches, and Stashes.

***

<figure class='figure center'>
  <img src="/wp-content/uploads/solo-hide.gif" class="help-center-img img-bordered" alt="Animated demonstration of soloing and hiding branches in GitKraken Desktop's Left Panel">
  <figcaption style="text-align: center; color: #888;">Animation demonstrating hiding and soloing branches from the Left Panel.</figcaption>
</figure>

## How to hide references in the Left Panel

<div class="flex-wrap" style="align-items: flex-start">
  <div class="flex-item">
    <img alt="" src="/wp-content/uploads/gk-hide-icon-green.svg" class='img-responsive' style="width: 70px; height: 70px">
  </div>
  <div class="flex-item">
    <h3>Hide</h3>
    <p>Hiding a branch removes it from the Commit Graph view without affecting your repository.</p>
    <p>To hide a branch, hover over it in the Left Panel and click the <i class='fa fa-eye icon-green'></i> icon that appears. Or right-click the branch and select <kbd>Hide</kbd> from the context menu.</p>
    <p>Hidden branches are marked with a gray <i class='fa fa-eye-slash'></i> icon. Click the icon to show the branch again.</p>
  </div>
</div>

## How to solo branches and remotes

<div class="flex-wrap" style="align-items: flex-start">
  <div class="flex-item">
    <img alt="" src="/wp-content/uploads/gk-solo-icon-orange.svg" class='img-responsive' style="width: 70px; height: 70px">
  </div>
  <div class="flex-item">
    <h3>Solo</h3>
    <p>Soloing a branch hides all others that haven’t been explicitly soloed. This narrows your focus to selected references.</p>
    <p>Right-click a branch and select <kbd>Solo</kbd> to enter Solo Mode. Soloed branches display with an orange <i class='fa fa-dot-circle-o icon-orange'></i> icon.</p>
    <p>To solo or unsolo additional branches, click the semi-opaque icon beside each name.</p>
    <p>You can also hide or solo entire remotes to isolate just the few branches you need.</p>
  </div>
</div>

## How to hide or show all references

You can hide or show all **Remotes**, **Tags**, **Branches**, or **Stashes** from the Left Panel. Right-click the corresponding header to access bulk options.

<figure class='figure center'>
  <img src='/wp-content/uploads/hide-show-all@2x.png' 
       class="help-center-img img-bordered"
       alt="Context menu showing the 'Show all remotes' option after right-clicking the REMOTE section in GitKraken Desktop">
  <figcaption style="text-align: center; color: #888;">
    Right-click section headers to hide or show all references.
  </figcaption>
</figure>
