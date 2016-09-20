# Using git

Merging git branches and pull requests should be done only using fast-forward merges and not merge commits. This will keep the git history easy to read for humans. Results of `git bisect` will also be much easier to understand.

## Merging github pull requests to avoid merge commits

Say that somebody created a pull request called `foo`. Assuming you are on the up-to-date `sessions` branch you can merge the pull request from the command line by running the following commands:

```
git fetch origin                 # grab the pull request from master repository
git checkout -b foo origin/foo   # create a local branch for the pull request
git rebase sessions              # rebase pull request on top of latest changes
git checkout sessions            # switch to sessions branch
git merge --ff-only foo          # merge pull request into sessions
git push origin sessions         # push changes to the public repo
```

(Remember to replace `foo` with the actual name of the pull request branch.)

Two crucial parts in the above procedure are:

  * using `rebase` in step (3). This ensures that changes in the pull request are applied on top of the latest code in the repository. Note that if the pull request branch is already rebased on top of latest changes in the repository this will be a no-op.
  * using `--ff-only` when merging in step (5). This ensures that no merge commit is created. If it is not possible to merge the branch with a fast-forward merge then the merge will be aborted. Note that git by default will use fast-forward merging whenever possible - it will be possible in this scenario since we have done a rebase - and `--ff-only` flag acts only as a safeguard. In general, this flag is generally useful to ensure that no merge commits are being created by accident.

## Interactive rebasing

You can run rebase in interactive mode by providing `-i` switch. To rebase your current branch interactively on top of `sessions` branch you need to run:

```
git rebase -i sessions
```

This will allow you to clean up commit history during a rebase by:

  * squashing commits. Useful when the branch contains lots of small work-in-progress commits that don't really matter.
  * reordering commit history.
  * omitting some commits.
  * editing commit messages.