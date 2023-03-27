# Upstream Rebase

---

An upstream rebase is a process where git commits/patches from an upstream git repository are integrated into our own local fork of the repository.

The main branch of our local repository is usually forked from an upstream main branch and has local commits on top of the last shared commit between the two.

Rebasing requires new upstream commits to be placed on top of last shared commit and under any local commits. Thus, keeping the local commits on the top of the commit history, and having the shared commit history end at a new location.

## Git Rebase

---

In the diagram below, we have a new tag from the upstream main branch that we want to rebase into our own local main branch.

The two branches share the same commits up until a certain release tag (`v2021` in this case).

To complete the rebase, we need to place the new upstream tag `v2022` into our local main branch on top of tag `v2021`, but below our own local commits.

```text
 upstream main:                  local main:                  local main after rebase:

                                                                ┌─────────────────────┐
                                                                │ Local Commits       │
┌─────────────────────┐         ┌─────────────────────┐         ├─────────────────────┤
│ Release Tag (v2022) ├────┐    | Local Commits       │         │ Release Tag (v2022) │
├─────────────────────┤    └───>├─────────────────────┤         ├─────────────────────┤
│ Release Tag (v2021) │         │ Release Tag (v2021) │         │ Release Tag (v2021) │
└─────────────────────┘         └─────────────────────┘         └─────────────────────┘
```

As good practice, rebases should use tags (e.g., v2021 -> v2022) to keep from splitting any code changes that span across several commits.

It's likely that changes made in the upstream will create conflicts when trying to add local commits on top of the new tag. It's important to resolve these conflicts as they appear and to confirm that any changes to local commits are verified to successfully build our images and pass our unit tests.

## Rebasing Commits

---

> Completing a rebase may require you to set a default git editor. If you haven't set one or aren't sure what your git editor is, read this section on [setting your default git editor](/CHIE-Firmware/CHIE-Firmware-Teams/Control-Plane-Firmware-Eng/Overlake-FW/Onboarding-Resources/Git-Setup.md#setting-your-default-editor).

There are two methods of rebasing a branch from its upstream. Cherry-picking specific commits into your branch or using a rebase.

Both methods will move commits into the commit branch history, but interactive rebases are usually preferred as it's easier to keep track of the commits you're rebasing.

### Cherry-Picking

The command `git cherry-pick` will take any commit from any branch and place it on top of your current branch.

```bash
git cherry-pick <commit-id>
```

The `cherry-pick` command is useful if you want to move only one to a few commits to the top of your branch or if you want to change the order of a few commits.

You can also run multiple cherry-picks in one command if the commits you're working with are in consecutive order.

```bash
git cherry-pick <first-id>^..<last-id>
```

When git runs a cherry-pick, it attempts to auto-merge each of the changed files until each of the cherry-pick commands are complete or a merge-conflict arises. A merge-conflict happens when git tries to add changes to a file but the file already has changes on the same lines. Git will then pause its cherry-pick attempt and ask for a manual merge from the user.

When encountering a merge-conflict, you will enter a new git state where the commit you tried to cherry-pick has a problem when trying to

#### Revision Selection

The '^..' characters tell git that you want to inclusively cherry-pick all commits from the first commit id to the second commit id. If you don't want to include the first commit in this range, remove the carat and put only the '..' characters between them.

> See the official git [Revision Selection Page](https://git-scm.com/book/en/v2/Git-Tools-Revision-Selection) for more info.

As an example, lets say that you had consecutive commits AAAAAAAA, BBBBBBBB, CCCCCCCC, and DDDDDDDD that you wanted to cherry pick onto your current HEAD.

You could run the cherry-pick command once for each commit like so:

```bash
git cherry-pick AAAAAAAA
git cherry-pick BBBBBBBB
git cherry-pick CCCCCCCC
git cherry-pick DDDDDDDD
```

Or, you could run the following command just once:

```bash
git cherry-pick AAAAAAAA^..DDDDDDDD
```

The end result will be the same and you'll have the commits placed one after the other on the current HEAD.

### Rebases

The `git rebase` command is a shortcut to completing multiple cherry-picks from a specific commit or from another branch.

```bash
git rebase <commit-id>
```

```bash
git rebase <remote>/<branch-name>
```

The rebase command without an interactive flag will automatically select all of the commits up to a given commit or branch and will cherry-pick them in chronological order before any local commits that differ between the two branches.

Git will then try to auto-merge the commits one at a time until git either rebases all of the commits or runs into an auto-merge conflict. If auto-merge fails to apply the commit, git will prompt you to manually merge the changes and to amend the commit with the merge conflict.

### Interactive Rebases

When running a rebase with `--interactive` flag, your git editor will open a file called a todo file. In the file, there will be commits with the word `pick` at the beginning of each line and a small commented out paragraph detailing the rebase todo syntax.

```text
Rebase AAAAAAAA..BBBBBBBBB onto CCCCCCCC (XX commands)

Commands:
p, pick <commit> = use commit
r, reword <commit> = use commit, but edit the commit message
e, edit <commit> = use commit, but stop for amending
s, squash <commit> = use commit, but meld into previous commit
f, fixup [-C | -c] <commit> = like "squash" but keep only the previous
                   commit's log message, unless -C is used, in which case
                   keep only this commit's message; -c is same as -C but
                   opens the editor
x, exec <command> = run command (the rest of the line) using shell
b, break = stop here (continue rebase later with 'git rebase --continue')
d, drop <commit> = remove commit
l, label <label> = label current HEAD with a name
t, reset <label> = reset HEAD to a label
m, merge [-C <commit> | -c <commit>] <label> [# <oneline>]
.       create a merge commit using the original merge commit's
.       message (or the oneline, if no original merge commit was
.       specified); use -c <commit> to reword the commit message

These lines can be re-ordered; they are executed from top to bottom.

If you remove a line here THAT COMMIT WILL BE LOST.

However, if you remove everything, the rebase will be aborted.
```

The commands that are detailed above can replace the original `pick` commands that are placed in front of the commit SHAs and messages.

For example, if you wanted to rebase a branch and wanted to exclude a commit, reword a commit message, edit a commit, but leave the last one untouched, it would look something like this:

```text
drop AAAAAAAA commit to be removed
reword BBBBBBBB commit to have its message reworded
edit CCCCCCCC commit to be edited
pick DDDDDDDD commit to be cherry-picked without changes
```

If you run the `edit` command on a commit or when an auto-merge fails, you'll be placed in a state where all of the previous commits have been added to your branch but your current staged changes will be waiting for a merge. You can run `git mergetool` to open show a diff of each file and make changes.

Once you're done making your changes, stage them, amend the commit, then run `git rebase --continue`.

The rebase process should continue to follow your commands from the todo file and will request manual merges on failed auto-merge commits until all commits are accounted for.

If you're unsure of what state you're in, or if you're even in the rebase process, you can run a `git status` command to show how far along the rebase process you are.

The example below shows what a `git status` would look like when in the middle of a rebase:

```text
interactive rebase in progress; onto AAAAAAAA
Last command done (1 command done):
   edit BBBBBBBB commit to be edited
Next commands to do (XX remaining commands):
   pick CCCCCCCC commit to be cherry-picked without changes
  (use "git rebase --edit-todo" to view and edit)
You are currently editing a commit while rebasing branch 'branch-to-go-on-top' on 'AAAAAAAA'.
  (use "git commit --amend" to amend the current commit)
  (use "git rebase --continue" once you are satisfied with your changes)
```

There are several commands you can run while editing a commit during a rebase as denoted by the status message:

- `git rebase --edit-todo`
  - Modify the original todo file that was brought up when you first ran the interactive rebase. This will let you change any of the commit commands if needed.
- `git rebase --continue`
  - Move on to the next command in the todo list.
  - If you have any unmerged changes, git will ask to confirm your decision before continuing.
- `git rebase --skip`
  - Cancel the current commit cherry-pick and move on to the next todo command.
- `git rebase --abort`
  - Abandon the rebase and reset your git the state you had right before you ran the git rebase command.
  - __Warning__: None of the changes you made during the rebase will be saved.

## Interactive Rebasing Tips

---

The most difficult part of any rebase comes from fixing your merge-conflicts while preserving the file history as much as possible. Follow the next few tips to make it as easy as possible for you to complete the rebase.

1. Look over the git history of your current branch and the tag you're trying to rebase before starting.

    - Having a good understanding of what is being brought into your branch can make managing commits easier.
    - Some features from the upstream are split into multiple commits and may not make sense when rebasing one commit at a time.

2. Look for commits starting with "revert" and try to drop both the original commit and the reverted one.

    - Previous rebasing or cherry-picking may have altered the reverted commit SHA.
    - If the commits are adjacent, squash them into the original.

3. Drop commits that have been upstreamed.

    - Use `git diff` on the local commit against the upstream commit to verify that they are the same.

4. Be careful with commits that only ___add___ files.

    - These commits may appear to apply but can create multiple definitions or duplicate code.
    - If in doubt, mark the commit with the `edit` command and use `git diff --cached` when hit.

5. Avoid changing the commit message, even if conflicts must be resolved.

    - Rebasing/cherry-picking preserves the commit author and date but changes the `Committed by` and SHA. If you edit the message, the edit will be attributed to the original author and the old message will be deleted from history.

6. If a merge conflict occurs, double check the changes you make are correct before amending the commit (`git diff OLDSHA~1 OLDSHA` vs `git diff --cached`).

    - Make sure the resolution has the same effect as the original commit you are picking.
    - If the change has already been upstreamed, use `git rebase --skip` to drop the current commit.

7. Don't be afraid to make more than one pass.

    - After each pass, create a tag at the current HEAD before going back to keep your rebase history.
    - If you don't create a tag, any of the changes you made during the previous rebase may get overwritten or lost.
    - Use `git rebase -i -f` to force rebase HEAD onto the upstream, even if they share a common base.

## Overlake Firmware Upstream Rebasing

---

### Setting Your Upstream

To rebase a local branch with an upstream, we first need the upstream repository to be available to your local git repository.

You can add remote repositories using `git remote add`.

```bash
git remote add <remote-name> <url-or-local-path>
```

If you set the wrong url or path for a remote, you can change it by running:

```bash
git remote set-url <remote-name> <new-url-or-local-path>
```

If you want to see what remote repositories you currently have, you can run either:

```bash
git remote --verbose
# or
git remote -v
```

Once you have your remote set, fetch all changes to your local repository.

```bash
git fetch --all
```

If you have remotes that you'd like to remove or rename, you can also run `git remote remove` or `git remote rename` respectively.

Run `man git remote` for more information on remote repositories.

### Example Upstream Remote

Lets say you wanted to have your local OP-TEE repository to add the original github OP-TEE repository as your `upstream` remote, you would run:

```bash
git remote add upstream https://github.com/OP-TEE/optee_os.git
```

### Setting up and Running the Rebase

1. Verify the upstream tag you want to rebase with by checking its commit history.

    ```bash
    git log tags/<upstream-tag-name>
    ```

2. Create a new branch using the main branch of the local repository you want to rebase.

    ```bash
    git checkout <branch_to_be_rebased> -b <new-rebased-branch>
    ```

3. Verify that you're now on the correct branch with the local commits you want to rebase.

    ```bash
    git log
    ```

4. Start the rebase.

    ```bash
    git rebase -p -i tags/<upstream-tag-id>
    ```

5. Your git editor should open a todo file that shows a list of commits to be picked. Read through the interactive rebase section and the rebasing tips for more info on todo files.

6. Resolve any merge conflicts by amending the conflicting commit and continue the rebase.

    ```bash
    git add <files-with-resolving-changes>
    git commit --amend
    git rebase --continue
    ```

### Final Note

Build and test each of your merge conflict resolutions to catch errors as they arise.

It can be helpful to tag the commits that cause merge conflicts while you fix them. If you find that the changes you made were incorrect later in the rebase, you can easily return to the commit and resolve the conflict in a different way.

## Examples

---

### OP-TEE Example

This next section will go over a previous OP-TEE rebase to version 3.17.0 and what commands were used to complete it.

1. Add the upstream remote url to your git repository and refresh the remotes.

    ```bash
    git remote add upstream https://github.com/OP-TEE/optee_os
    git fetch --all
    ```

2. Check that the git tag you want to rebase with has the correct commits. In this case, we want to rebase using the `3.17.0` tag.

    ```bash
    git log tags/3.17.0
    ```

    The first entry should look something like this:

    ```text
    commit f9e550142dd4b33ee1112f5dd64ffa94ba79cefa (tag: 3.17.0)
    Author: Jerome Forissier <jerome.forissier@linaro.org>
    Date:   Fri Mar 25 13:14:21 2022 +0100

        Update CHANGELOG for 3.17.0

        Update CHANGELOG for 3.17.0 and collect Tested-by tags.
    ```

    You can also run `git log --oneline` if you want a more concise list of commit messages.

3. Create and checkout a new branch of the main OverlakeFW branch. For OP-TEE, the main branch is `optee-os-msft` and the new rebased branch will be called `optee_rebase_3.17.0`.

    ```bash
    git checkout optee-os-msft -b optee_rebase_3.17.0
    ```

4. Run another `git log` to check that our branch has the right OverlakeFW commits.

    ```text
    commit b447c3013dba2ff9b4269812eeca0ec6ddc13f00 (HEAD -> optee_rebase_3.17.0, origin/optee-os-msft, origin/HEAD, optee-os-msft)
    Merge: 2e34c225 506a5e28
    Author: Stephen Carlson <stcarlso@microsoft.com>
    Date:   Fri Jun 3 23:21:52 2022 +0000

        Merged PR 1416: Use ITS instead of SB to enforce GP secure lock

        When determining Glacier Peak secure lock, OP-TEE previously used the
        secure boot status, enforcing secure lock if a signed production
        firmware passed all required security validation. However, this
        condition would be true on Minimally Fused boards running production
        signed firmware, which is inconvenient for factory builds and testing.

        Use the ITS status from fusing instead to enable AB (secure lock), so
        that minimal fused boards will never enforce verified boot rules.

        Since testing of this change will only succeed with an ESRP signed
        image, the CI build after this PR completes will be used to test it.

        Related work items: #1633
    ```

5. Run the interactive rebase.

    ```bash
    git rebase -p -i tags/3.17.0
    ```

    Your git editor should open a file that looks like this:

    ```text
    pick 896c949a SPI PTA changes on top of BRCM Beta 7 release
    pick 45559284 spi-cerberus integration
    pick da2320c7 SPI Performance Fixes
    pick cd3e46cf Firmware Update PTA support
    pick e809ef2c MCTP protocol changes and pta code refactor
    pick 5f5f7556 Fix for PFM updates in PTA
    pick 6120b166 ekc_support
    pick 19a3daad restrict_spi_access
    pick 45634376 Cerberus PTA changes for running cerberus_utility over SPI transport
    pick 70a56104 optee-os: cerberus pta: decrypt support for unseal
    ...
    ```

6. After confirming that there are no reverts present in the commit list, save and quit the file to begin the rebase process.

7. Handle and merge conflicts as they arise.
