---
title: How to Search Git Commits in GitKraken Desktop
description: "Commit search in GitKraken Desktop finds commits by message, SHA, or author, and you can load more Commit Graph history when results look incomplete."
post_date: "2022-04-22 21:13:28"
post_excerpt: "Commit search in GitKraken Desktop finds commits by message, SHA, or author, and you can load more Commit Graph history when results look incomplete."
product: GitKraken Desktop
feature: Commit Search
content_type: reference
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-11
llms_include: true
tags: [search, commits, graph, command-palette, history]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-working-with-commits"
    nav_label: "Search Git Commits"
    nav_order: 40
    nav_parent: "desktop-working-with-commits"
    page_type: "content"
    card_icon: "search"
    card_color: "green"
    card_description: "Find commits by message, SHA or author"
    rank_math_description: "Commit search in GitKraken Desktop finds commits by message, SHA, or author, and you can load more Commit Graph history when results look incomplete."
---
<kbd>Last updated: November 2026</kbd>

Search commit history in GitKraken Desktop by message, SHA, or author from the search bar or the Command Palette. If the Commit Graph has not loaded enough history, results can look incomplete, so you can set how many commits the graph loads in Preferences.

## Requirements and limits

- Search scope: Commit message, SHA, and author
- Default graph depth: GitKraken Desktop initially displays up to 2000 commits in the Commit Graph
- Search limitation: If the graph is not loading enough history, search results can appear incomplete
- Graph setting: Adjust <kbd>Initial Commits in Graph</kbd> or enable <kbd>Show All Commits in Graph</kbd> in Preferences
- Global access: You can jump into commit search from anywhere by opening the Command Palette

***
## How the initial number of displayed commits works

By default, GitKraken Desktop displays up to 2000 commits on the Commit Graph. To view a deeper history of your repo, set the initial number of commits to display on the graph to your preference. 

> **Note:** **Increase graph depth when:** search results look incomplete because GitKraken Desktop has not loaded enough history. <strong>Don't raise the limit unnecessarily when:</strong> the missing result is likely due to the query itself rather than the current graph depth.

Navigate to <kbd>Preferences</kbd> from the gear menu in the upper right corner, and find <kbd>Initial Commits in Graph</kbd> under <kbd>General</kbd>. There is no limit to how many commits can be displayed. 

<figure>
  <img src='/wp-content/uploads/max-commits-2025.png' 
       class="help-center-img img-bordered" 
       alt="Preferences > General view in GitKraken Desktop, with 'Initial Commits in Graph' highlighted to show where to set the number of commits to display.">
  <figcaption style="color:#888; text-align:center">Set the number of commits to display in the Commit Graph from Preferences.</figcaption>
</figure>

Above this setting, you'll also find an option to <kbd>Show All Commits in Graph</kbd> for large repositories. 

## How the search bar works

The search bar in the upper right of the application defaults to commit search.

> **Note:** **Use commit search when:** you know part of a message, SHA, or author and want to jump directly to matching commits. <strong>Use the Command Palette when:</strong> you need to start a search workflow from anywhere in the app instead of from the current repo view.

<figure>
  <img src='/wp-content/uploads/commit-search-2025.png' 
       class="help-center-img img-bordered" 
       alt="GitKraken Desktop view showing a commit search for the term 'unbreak'. The search bar and match are highlighted in the interface.">
  <figcaption style="color:#888; text-align:center">Use the search bar to find commits by message, SHA, or author.</figcaption>
</figure>

Search commits by message, SHA, or author. GitKraken Desktop updates the results live and highlights the commit in the Commit Graph.

To search from anywhere in the app, open the Command Palette:

<table class='table table--bordered table--shortcuts'>
    <thead>
        <tr>
            <th>&nbsp;</th>
            <th>Mac</th>
            <th>Windows/Linux</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Toggle Command Palette</td>
            <td><kbd>&#8984;</kbd><kbd>P</kbd></td>
            <td><kbd>Ctrl</kbd><kbd>P</kbd></td>
        </tr>
    </tbody>
</table>
