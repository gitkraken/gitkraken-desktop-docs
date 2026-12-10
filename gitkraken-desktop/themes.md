---
title: GitKraken Desktop Themes
description: "GitKraken Desktop has built-in themes and can follow your system's light or dark setting, while custom JSONC themes are disabled as of version 11.8.0."
post_date: "2022-04-22 21:13:28"
post_excerpt: "GitKraken Desktop has built-in themes and can follow your system's light or dark setting, while custom JSONC themes are disabled as of version 11.8.0."
product: GitKraken Desktop
feature: Themes
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [n/a]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [themes, dark-mode, light-mode, customization, jsonc]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-start-here"
    nav_label: "Themes"
    nav_order: 90
    nav_parent: "desktop-start-here"
    page_type: "content"
    card_icon: "palette"
    card_color: "purple"
    card_description: "Light and dark themes and system theme sync"
    rank_math_description: "GitKraken Desktop has built-in themes and can follow your system's light or dark setting, while custom JSONC themes are disabled as of version 11.8.0."
---
<kbd>Last updated: December 2026</kbd>

Switch the GitKraken Desktop theme from <kbd>Preferences > UI Customization</kbd> or the Command Palette, or let the app follow your system’s light or dark setting. Custom themes are disabled as of GitKraken Desktop 11.8.0 while the UI is being modernized, and only built-in themes are available.

## Requirements and limits

- Scope: Built-in themes, system theme sync, and legacy custom theme behavior
- Theme settings location: <kbd>Preferences &gt; UI Customization</kbd>
- Built-in theme support: Available and supported
- Custom theme status: Disabled as of GitKraken Desktop 11.8.0
- Legacy custom theme location: `~/.gitkraken/themes/`
- Invalid-theme behavior: If a theme file contains invalid syntax, GitKraken falls back to the default dark theme
- Markdown on this page about custom themes is historical/reference-only until custom themes are restored

<figure>
  <div class='embed-container embed-container--16-9'>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/_TMprlLc740?ecver=1" frameborder="0" allowfullscreen></iframe>
  </div>
  <figcaption style="text-align:center; color:#888">Watch how to switch and create themes in GitKraken Desktop.</figcaption>
</figure>

***

## Quick Start


**To switch themes:** Go to <kbd>Preferences > UI Customization</kbd> and select a theme, or open the Command Palette and type `switch theme`.

**To sync with your system theme:** Enable the system theme sync option in <kbd>Preferences > UI Customization</kbd>. GitKraken Desktop will follow your OS light or dark setting when supported.

**To create a custom theme:**
1. Open <kbd>Preferences > UI Customization > Theme</kbd> and click the folder to navigate to `~/.gitkraken/themes/`.
2. Copy a `.jsonc-default` template file and rename it with a `.jsonc` extension.
3. Open the file in a text editor and set a unique `meta.name` and a `scheme` value of `light` or `dark`.
4. Save the file. Your custom theme appears in the theme list immediately. Changes take effect live without restarting GitKraken Desktop.

Custom themes have been disabled as of version 11.8.0 while the UI is being modernized. Built-in themes remain available.

***
> **Note:** Custom themes have been disabled in 11.8.0 as we modernize the UI for better performance and maintainability.

***
## How built-in themes work

To change your GitKraken Desktop theme:
- Go to <i class="fas fa-cog"></i> <em class='context-menu'>Preferences <i class='fa fa-caret-right'></i> UI Customization</em>
- Or open the <i class="fa fa-magic" style="transform: rotate(225deg)"></i> [Command Palette](/gitkraken-desktop/command-palette/) and type `switch theme`

<figure>
  <img src="/wp-content/uploads/theme-switch.gif" class="help-center-img img-bordered" alt="Switching GitKraken Desktop themes using Command Palette">
  <figcaption style="text-align:center; color:#888">Switch themes from the Command Palette.</figcaption>
</figure>

### How sync with system theme works

If your OS supports theme switching, GitKraken Desktop can follow your system’s light/dark setting. Enable this from <kbd>Preferences > UI Customization</kbd>.

***

## How custom themes work

GitKraken Desktop supports user-defined themes. To create a custom theme:

### How to locate theme files

Theme files live in:
```
~/.gitkraken/themes/
```
You can open this folder from <kbd>Preferences > UI Customization > Theme</kbd>. Each `.jsonc-default` file is a template.

### How to create a custom theme

1. Copy a `.jsonc-default` file you want to base your theme on.
2. Rename the file (e.g., `MyCustomTheme.jsonc`).
3. Open it in a text editor.
4. Set a unique value for `meta.name`. This is the theme name shown in GitKraken.
5. Define your theme’s `scheme` as either `light` or `dark`.
6. Save your file and return to GitKraken.

Your custom theme will appear under <kbd>Preferences > UI Customization > Theme</kbd>.

### How live theme editing works

Changes to your theme file take effect immediately—no need to restart GitKraken. If the file contains invalid syntax, GitKraken will revert to the default dark theme.

> **Note:** Theme files must follow correct JSONC formatting. Invalid files will be skipped and replaced by the default theme until corrected.

***

## What functions are supported in theme files

### Supported CSS functions
GitKraken supports these CSS functions:
- `calc`
- `hsl` / `hsla`
- `max`, `min`
- `rgb` / `rgba`
- `var`

See [CSS functions](https://www.w3schools.com/cssref/css_functions.asp) for reference.

### Supported LESS functions
Supported LESS functions include:
- `darken`, `lighten`, `fade`
- `saturate`, `desaturate`
- `mix`, `mixLess`

See [LESS functions](https://lesscss.org/functions) for full documentation.

***

## Community themes

Looking for inspiration? Some users share their custom themes online, such as the collection at [jonbunator.github.io/gitkraken-custom-themes](https://jonbunator.github.io/gitkraken-custom-themes). 

Please note that this site is not affiliated with GitKraken, and we do not provide support for external or user-generated themes.
