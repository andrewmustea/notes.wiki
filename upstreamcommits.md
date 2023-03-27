# Upstreaming Commits or Patches

---

Upstreaming a commit/patch is the process of taking local code changes in our own Overlake repositories and merging them into the original open-source repository.

## Sending Patches

---

Different repositories have different ways of merging commits which usually depend on how the repository is hosted.

Repositories hosted on GitHub or GitLab can use Pull Requests or Merge Requests to merge commits onto their main branch respectively.

Other repositories may still use an email list to maintain their code base.

## Pull/Merge Requests

---

You can create Pull/Merge Requests on upstream repositories just as you would on our Overlake repositories.

1. Go to your desired repository's main GitHub/GitLab page and fork your own copy of the repository using your GitHub/GitLab account.

2. In your machine's local git repository, set your forked fork as a remote.

    ```bash
    git remote add upstream https://github.com/<username>/<repository-name>
    ```

3. Create a new branch based off the main branch of your forked repository.

    ```bash
    git checkout upstream/main -b <new-branch-name>
    ```

4. Cherry-pick the commits you want to send upstream and publish the branch to the remote.

    ```bash
    git cherry-pick <commit-id>...
    git push upstream
    ```

5. On your GitHub/GitLab repository's main page or on the page for your new branch, create a pull request onto the upstream main branch.

6. Follow the guidelines set by the upstream maintainers.

## Email Lists

---

- TODO: Add email steps
