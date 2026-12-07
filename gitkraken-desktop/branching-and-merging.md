---
title: Branch, Merge, and Rebase in GitKraken Desktop
description: "Create branches in GitKraken Desktop, then merge or rebase them by drag and drop and resolve conflicts in the Merge Tool or an external merge tool."
post_date: "2022-04-22 21:13:28"
post_excerpt: "Create branches in GitKraken Desktop, then merge or rebase them by drag and drop and resolve conflicts in the Merge Tool or an external merge tool."
product: GitKraken Desktop
feature: Branching and Merging
content_type: how-to
audience: developer
plan_required: all
os_support: [Windows, macOS, Linux]
git_hosts: [generic]
integrations: []
hosted_variant: both
status: GA
last_verified: 2026-12
llms_include: true
tags: [branches, merge, rebase, conflicts, squash]
taxonomy:
    category: gitkraken-desktop
custom_fields:
    nav_category: "desktop-working-with-repositories"
    nav_label: "Branch, Merge, and Rebase"
    nav_order: 40
    nav_parent: "desktop-working-with-repositories"
    page_type: "content"
    card_icon: "git-branch"
    card_color: "amber"
    card_description: "Create branches, merge, rebase and resolve conflicts"
    rank_math_description: "Create branches in GitKraken Desktop, then merge or rebase them by drag and drop and resolve conflicts in the Merge Tool or an external merge tool."
---
<kbd>Last updated: December 2026</kbd>

Drag one branch onto another in GitKraken Desktop to merge or rebase it, and create, rename, or delete branches from the Commit Graph or the Left Panel. When a merge has conflicts, resolve them in the built-in Merge Tool or in an external merge tool.

## Key constraints

- Merge strategy: Use merge to preserve branch history; use rebase to move commits onto a new base and keep history more linear
- Merge conflict editor: The in-app merge conflict output editor requires a paid GitKraken license
- Squash merge behavior: With **Squash** enabled, GitKraken Desktop stages the merge result but does not create the final commit automatically
- Branch deletion: Deleting a branch is permanent
- External merge tools: Review the supported and unsupported tool lists before relying on a third-party merge tool

| Action | Use when | Preserves branch history | Rewrites history | Notes |
|--------|----------|--------------------------|------------------|-------|
| Branch | You need isolated work for a feature, fix, or experiment | Yes | No | Can be renamed or deleted later |
| Merge | You want to combine branches and keep the branch structure visible | Yes | No | May create a merge commit |
| Rebase | You want a more linear history before sharing or merging | No | Yes | Replays commits onto a new base |
| Squash merge | You want one final commit from a branch's combined changes | Partial | Yes | Stages the result but does not create the final commit automatically |

<div class='embed-container embed-container--16-9'>
    <iframe width='560' height='315' src='https://www.youtube.com/embed/8-qRKyy-v7I?rel=0&vq=hd1080' frameborder='0' allowfullscreen></iframe>
</div>

Looking for a quick summary? See [how GitKraken solves merge conflicts](https://www.gitkraken.com/developer-problems/merge-conflicts?product=gitkraken&source=help_center).

***

## Quick Start


**To create and check out a branch:**
1. Right-click any commit in the graph and select **Create branch here**.
2. Enter a branch name and press <kbd>Enter</kbd>.
3. Double-click the branch label in the graph or Left Panel to check it out.

**To merge a branch:**
1. Check out the branch you want to merge into.
2. Right-click the source branch in the Left Panel and select **Merge**, or drag and drop it onto the target branch.
3. If conflicts occur, click a conflicted file in the Commit Panel to open the Merge Tool. Select lines from each side, save the output, and commit.

**To rebase:**
1. Drag the source branch onto the target branch and select **Rebase**.
2. Resolve any conflicts if prompted, then confirm.

To delete a branch, first check out a different branch, then right-click the target branch and select **Delete**. Use <kbd>Shift</kbd> or <kbd>Ctrl/⌘</kbd> in the Left Panel to select and delete multiple branches at once.

***

## How to create and manage branches

Create a new branch when working on a feature or fix. Right-click any commit to open the context menu and create a branch.

> **Note:** **Use branches when:** you want to isolate a feature, fix, or experiment from the main line of development. <strong>Do not keep branches around when:</strong> the work is complete and the branch can be merged or deleted to reduce graph clutter.

<figure>
  <img src="/wp-content/uploads/add-branch@2x.png" class="help-center-img img-bordered" alt="Right-click menu in GitKraken Desktop showing option to create a new branch from a selected commit">
  <figcaption style="text-align:center; color:#888">Create a branch by right-clicking on a commit</figcaption>
</figure>

A branch is a pointer to a specific commit. Use branches to isolate changes from the main codebase. Consider adopting [GitFlow](/gitkraken-desktop/git-flow/) for structured branching strategies.

### How to check out a branch

Checking out a branch updates the files in your working directory to match that branch.

To update your working directory:
- Double-click a branch label from the Commit Graph or the Left Panel
- Right-click a branch from the Commit Graph or the Left Panel and select **Checkout**

After the checkout, GitKraken Desktop selects the new HEAD commit. If you have uncommitted changes, it selects the WIP node instead, so the Commit Panel is ready for your next commit.

<figure>
  <img src="/wp-content/uploads/add-branch-2025.gif" class="help-center-img img-bordered" alt="Animated view of creating and checking out a new branch in GitKraken Desktop from the right-click context menu on a commit">
  <figcaption style="text-align:center; color:#888">Creating and checking out a new branch</figcaption>
</figure>

If you are on the wrong branch, [stash](/gitkraken-desktop/stashing) your changes, switch branches, and pop the stash.

If you only need a subset of files checked out, see [Sparse Checkout](/gitkraken-desktop/open-clone-init/#how-sparse-checkout-works).

### How to rename a branch

Right-click the branch label or use the Left Panel to rename the current branch.

<figure>
  <img src="/wp-content/uploads/rename-branch@2x.png" class="help-center-img img-bordered" alt="Context menu in GitKraken Desktop with the Rename branch option selected for the branch 'branch-rename'">
  <figcaption style="text-align:center; color:#888">Rename a branch from the graph or Left Panel</figcaption>
</figure>

You can also rename a branch from the Command Palette (<kbd>Ctrl/⌘ + P</kbd>):

<figure>
  <img src="/wp-content/uploads/rename-branch-command-palette@2x.png" class="help-center-img img-bordered" alt="Command Palette in GitKraken Desktop showing filtered results for 'Rename Branch'">
  <figcaption style="text-align:center; color:#888">Search for "Rename Branch" in Command Palette</figcaption>
</figure>

### How to delete a branch

To delete a branch:
1. Switch to another branch.
2. Right-click the branch you want to delete.
3. Select **Delete**.

If the branch is checked out in a [worktree](/gitkraken-desktop/worktrees/), its context menu shows <kbd>Remove this worktree</kbd> and <kbd>Remove worktree and delete branch</kbd> instead of **Delete**. When you select a local branch and its remote branch together, the menu offers to remove the worktree and delete both branches. GitKraken Desktop asks you to confirm, removes the worktree first, and deletes no branch if the worktree cannot be removed.

Use multi-select in the Left Panel to delete several branches at once:
- <kbd>Shift</kbd> to select a range
- <kbd>Ctrl/⌘</kbd> to select specific branches

<figure>
  <img src="/wp-content/uploads/multi-delete-branches.gif" class="help-center-img img-bordered" alt="Confirmation prompt for deleting multiple local branches in GitKraken Desktop">
  <figcaption style="text-align:center; color:#888">Select and delete multiple branches</figcaption>
</figure>

> **Caution:** Deleting a branch is permanent.

### How to pin a branch to the left

Pinning a branch fixes it to the left side of the Commit Graph so that its direct commit history always appears on the left. Pin a long-lived branch such as `main` or a production branch to keep a stable reference point for seeing how other branches merge into it.

To pin a branch:
1. Right-click a branch label in the Commit Graph or the Left Panel.
2. Select **Pin to Left**.

<figure>
  <img src="/wp-content/uploads/pin-to-left.png" class="help-center-img img-bordered" alt="Right-click context menu on a branch in the GitKraken Desktop Commit Graph with the 'Pin to Left' option visible at the bottom of the menu">
  <figcaption style="text-align:center; color:#888">Select "Pin to Left" from the branch context menu</figcaption>
</figure>

While a branch is pinned, a pin button appears in the **Graph** column header. Click it to jump to and select the pinned branch's latest commit. Hover over the button to see the **Jump to pinned branch** tooltip.

<figure>
  <img src="/wp-content/uploads/gkd-graph-jump-to-pinned-branch-01-v3@2x.png" class="help-center-img img-bordered" alt="The top of the Commit Graph with a branch pinned to the left: its highlighted label, feature/api…, carries a pin icon and its line is the leftmost in the graph. The highlighted thumbtack button in the GRAPH column header shows the tooltip &quot;Jump to pinned branch&quot;.">
  <figcaption style="text-align:center; color:#888">Jump to the pinned branch from the Graph column header</figcaption>
</figure>

To unpin a branch, right-click the branch label again and select **Unpin from Left**.

### When to use Smart Branch Visibility

Smart Branch Visibility reduces visual noise in the Commit Graph by displaying only the branches most relevant to your current work. When it is on, the graph shows only your checked-out branch, its target branch, and their upstream branches, and hides all other branches.

Use Smart Branch Visibility in repositories with many branches, where the full graph can be difficult to navigate.

To enable Smart Branch Visibility:
1. Click the gear icon in the top-right corner of the Commit Graph header.
2. Select **Smart Branch Visibility**.

<figure>
  <img src="/wp-content/uploads/smart-visibility.png" class="help-center-img img-bordered" alt="GitKraken Desktop Commit Graph with Smart Branch Visibility enabled, showing a filtered branch list in the Left Panel and the column settings dropdown with the Smart Branch Visibility option checked">
  <figcaption style="text-align:center; color:#888">Enable Smart Branch Visibility from the Commit Graph column settings</figcaption>
</figure>

Smart Branch Visibility activates on your currently checked-out branch. To disable it, follow the same steps and clear **Smart Branch Visibility**.

***

## How to merge branches

Merging combines changes from one branch into another. To merge:
- Drag and drop one branch onto your target branch
- Right-click the source branch and choose **Merge**

> **Note:** **Use merge when:** you want to preserve the full branch history. <strong>Use rebase when:</strong> you want to move commits onto a new base and keep the history more linear before sharing or merging.


> **Note:** **Do not use merge when:** your team expects a rebased, linear branch before review or integration. <strong>Do not use rebase when:</strong> collaborators are already building on the commits you plan to rewrite.

<figure>
  <img src="/wp-content/uploads/merge-right@2x.png" class="help-center-img img-bordered" alt="Context menu showing option to merge dev branch into production branch in GitKraken Desktop">
  <figcaption style="text-align:center; color:#888">Merge via drag-and-drop or right-click</figcaption>
</figure>

If the branches have no conflicts, GitKraken Desktop merges the changes automatically.

> **Warning:** The in-app merge conflict output editor is available with a <a href="https://gitkraken.com/pricing?product=gitkraken&source=help_center" target="_blank">Paid</a> license.

### When to use squash merges

When you enable the **Squash** setting, GitKraken Desktop stages all changes from the source branch locally without creating a merge commit automatically. You then commit the squashed result manually, which produces a single, clean commit on the target branch.

> **Note:** **Use squash merges when:** you want one clean commit on the target branch and do not need to preserve each feature-branch commit. <strong>Do not use squash when:</strong> the individual commits matter for auditing, review context, or future debugging.

Squash merges keep a linear history on your main branch without the individual commits from a feature branch.

To enable squash merges:
1. Go to **Preferences** > **Commit**.
2. Under **Merge Behavior**, select the **Squash** checkbox.

<figure>
  <img src="/wp-content/uploads/squash-merge.png" class="help-center-img img-bordered" alt="GitKraken Desktop Preferences panel open to the Commit section, with the Merge Behavior area highlighted showing the Squash checkbox and its description: 'When enabled, merging branches locally will stage all changes without creating a merge commit automatically. You will need to commit manually.'">
  <figcaption style="text-align:center; color:#888">Enable the Squash toggle under Preferences > Commit > Merge Behavior</figcaption>
</figure>

After merging with squash enabled, review the staged changes in the Commit Panel and commit them manually.

> **Note:** With squash enabled, GitKraken Desktop stages all changes but does not create the merge commit for you. You must commit manually to complete the merge.

### How to resolve conflicts in the Merge Conflict Editor

When conflicts occur, the Commit Panel shows the conflicted files. Click a file to open the Merge Tool. If the conflicts are between branches from two coding agents, see [Resolve Merge Conflicts Between AI Agent Branches](/gitkraken-desktop/agent-merge-conflicts/).

<figure>
  <img src="/wp-content/uploads/merge-conflict@2x.png" class="help-center-img img-bordered" alt="GitKraken Desktop Commit Panel showing the conflicting file test.txt when merging origin/test-merge-pr into multi-conflict-left.">
  <figcaption style="text-align:center; color:#888">Conflicted files shown in Commit Panel</figcaption>
</figure>

The Merge Tool shows:
- Current branch on the left
- Target branch on the right
- Output at the bottom

<figure>
  <img src="/wp-content/uploads/merge-tool2@2x.png" class="help-center-img img-bordered" alt="GitKraken Desktop merge conflict tool showing side-by-side comparison of conflicting lines in glo/calendar.md">
  <figcaption style="text-align:center; color:#888">Review and resolve conflicts in the Merge Tool</figcaption>
</figure>

Use checkboxes or click <button class='button button--success button--ui button--nolink'>+</button> to select lines. Use arrow keys to navigate conflicts.

<figure>
  <img src="/wp-content/uploads/merge-tool-toggle.gif" class="help-center-img img-bordered" alt="GitKraken Desktop Merge Tool selecting specific changes from each side to resolve merge conflicts.">
  <figcaption style="text-align:center; color:#888">Select changes from either side to build the output.</figcaption>
</figure>

After resolving, save and commit the output.

> **Tip:** Use <kbd>Ctrl/⌘ + F</kbd> to search inside the Merge Tool.

<figure>
  <img src="/wp-content/uploads/merge-tool-gif.gif" class="help-center-img img-bordered" alt="Resolving a merge conflict in the GitKraken Desktop Merge Tool by selecting side B, saving, and clicking Commit and Merge.">
  <figcaption style="text-align:center; color:#888">Animated merge resolution process</figcaption>
</figure>

### How to use an external merge tool

Set your preferred merge tool under <em>Preferences > External Tools</em>.

> **Note:** **Use the built-in merge tool when:** you want to stay inside GitKraken Desktop and the supported editor meets your needs. <strong>Use an external merge tool when:</strong> your team already relies on a supported third-party tool or you need a workflow GitKraken Desktop does not provide directly.

Supported tools:
- Beyond Compare
- FileMerge
- Kaleidoscope
- KDiff
- Araxis
- P4Merge

<figure>
  <img src="/wp-content/uploads/configureExternalTool@2x.png" class="help-center-img img-bordered" alt="Preferences panel showing merge tool selection dropdown with Kaleidoscope selected.">
  <figcaption style="text-align:center; color:#888">Select a merge tool in Preferences</figcaption>
</figure>

If your merge tool does not appear in the list, make sure its command line tools are installed:

<figure>
  <img src="/wp-content/uploads/beyond-compare@2x.png" class="help-center-img img-bordered" alt="Beyond Compare application menu showing the Install Command Line Tools option.">
  <figcaption style="text-align:center; color:#888">Sample view of configured merge tool</figcaption>
</figure>

Unsupported tools include:
- Meld
- SemanticMerge
- TortoiseMerge
- WinMerge

For compatibility details, see [Git Config merge tools](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration#_external_merge_tools).

### How to resolve conflicts with Take Current or Take Incoming

Right-click a conflicted file and select:
- `Take current (branch)`: Use your current branch's changes
- `Take incoming (branch)`: Use changes from the incoming branch

<figure>
  <img src="/wp-content/uploads/current-incoming.png" class="help-center-img img-bordered" alt="Merge conflict resolution menu with options to take the current branch (branch-2) or the incoming branch (branch-1).">
  <figcaption style="text-align:center; color:#888">Quick resolve using current or incoming options</figcaption>
</figure>

***

## How Conflict Prevention works

**Conflict Prevention** in GitKraken Desktop warns you about potential conflicts before a merge. See [Conflict Prevention](/gitkraken-desktop/conflict-prevention/).

> **Warning:** Conflict Prevention is available on the Advanced plan or higher.

***

## How to rebase commits

Rebasing moves commits from one branch onto another for a cleaner history.

<div class='embed-container embed-container--16-9'>
<iframe width="560" height="315" src="https://www.youtube.com/embed/xot40u-_1FI" frameborder="0" allowfullscreen></iframe>
</div>

To rebase:
- Drag and drop the source branch onto the target branch
- Select <kbd>Rebase</kbd> from the menu

<figure>
  <img src="/wp-content/uploads/select-rebase@2x.png" class="help-center-img img-bordered" alt="Rebase menu with the option to rebase the testfill2 branch onto origin/develop.">
  <figcaption style="text-align:center; color:#888">Rebase one branch onto another</figcaption>
</figure>

<figure>
  <img src="/wp-content/uploads/select-rebase-sidebar@2x.png" class="help-center-img img-bordered" alt="Sidebar context menu showing options to fast-forward, merge, or rebase the testfill2 branch onto master.">
  <figcaption style="text-align:center; color:#888">Sidebar shows rebase confirmation</figcaption>
</figure>

Rebasing rewrites history but results in a more linear and readable commit tree.

To rebase every branch in a GitHub.com pull request stack at once, right-click a local branch in the stack and select **Rebase all branches in PR stack**, which names the stack and its base branch, such as **Rebase all branches in PR stack 11 onto origin/main**. See [How to rebase a pull request stack](/gitkraken-desktop/pull-requests/#how-to-rebase-a-pull-request-stack).

### How to rebase a range of commits onto another branch

You can rebase a specific range of commits onto another branch without performing a full interactive rebase. Use this to move only a subset of commits from your current branch onto a target branch.

GitKraken Desktop provides 2 ways to do this:

#### Option 1: Multi-select a range of commits

1. Check out the target branch.
2. In the Commit Graph, hold <kbd>Shift</kbd> and click to select a range of commits on the source branch.
3. Right-click the base branch and select **Rebase N commits onto [branch]**.

<figure>
  <img src="/wp-content/uploads/rebase-N-commits.png" class="help-center-img img-bordered" alt="GitKraken Desktop Commit Graph showing a right-click context menu on a branch with the 'Rebase 4 commits onto gitkraken/main' option highlighted, after a range of commits has been selected">
  <figcaption style="text-align:center; color:#888">Right-click the target branch after selecting a commit range to rebase</figcaption>
</figure>

#### Option 2: Select a single pivot commit

1. Select one commit in the middle of your current branch. The commits between the selected commit and the head of the branch must not include a merge commit.
2. Right-click the target branch.
3. Select **Rebase N commits onto [branch]**.

GitKraken Desktop rebases the selected commit and all subsequent commits up to the branch head onto the target branch.

### How to rebase onto a specific commit

If a commit in the graph has no branches attached to it, you can rebase the current branch onto that exact commit:

1. Right-click the commit in the Commit Graph.
2. Select **Rebase [branch] onto this commit**.

GitKraken Desktop replays the commits from the current branch's HEAD onto the selected commit, so you can rebase onto a specific point in history without creating a temporary branch.
