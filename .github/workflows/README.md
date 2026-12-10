# Workflows

`actions.lock` is GitHub's [workflow dependency lockfile](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles): it records the commit each action resolves to, and GitHub runs that commit.
After adding a workflow or changing a `uses:` line, regenerate it at the repository root with the [gh-actions-lock extension](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies) and commit it with the change:

```sh
gh extension install github/gh-actions-lock   # once
gh actions-lock
```
