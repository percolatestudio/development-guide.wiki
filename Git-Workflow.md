# Ticket Lifecycle

1. Tickets that are being worked on are created/moved to the "Up Next" sprint, labelled `bug` or `enhancement` as appropriate. Assigned to the person who's working on them.

2. When they are completed, they are labelled `fixed` and assigned to someone to test in development (usually the creator).

3. When tested, they are marked `confirmed` and unassigned.

4. When we stage in preparation for a release, we move them to the "Current Release" milestone. Tickets should be reassigned for QA (ideally to different people to the first two stages).

5. When tickets have been QA-ed on staging, they are unassigned.

6. When deployed to production, all "Current Release" tickets are closed.

If a ticket fails testing at any point (including after deployment to production), it's re-opened, re-assigned, all `fixed`/`confirmed` labels are cleared, and moved back to the "Up Next" milestone.

# Branches

- Basic process is the git-flow model: http://nvie.com/posts/a-successful-git-branching-model/

- All work done to `devel`. Tests should always pass, `devel` should always "work". 

- Feature branches are taken of devel, named `issueno-some-descriptive-name`. E.g. `362-refactor-flip-counts`

- A sufficiently complex feature branch should also be "pull-requested" (i.e. a separate PR should be made from the branch). The PR should be linked to in the description of the issue. [1]

- Hotfixes are named `hotfix-issueno-descriptive-name`.

- Release branches are named `release-weekX` where X is the week of year that the release branch was created in.

- Once the release branch is made, all tickets are moved to "Current Release" and all further commits for the release should be made to the release branch. `devel` is now free for further development.

- When the release is done to production, the release branched is merged (`no-ff`) to `master`, the tickets are closed, and the release branch is deleted.

## Cleaning up branches

We should do periodic cleanups of our branches. A good rule of thumb is once a branch has been merged to master, it's *probably* ok to remove it and after a couple of weeks it's *definitely* ok.

There is a great tool called [git-sweep](https://github.com/myint/git-sweep/) that will delete local branches that it finds have been merged into master (as well as deleting the corresponding remote branch). Install it with `pip install git-sweep3k`, then run  `git sweep --skip=devel`, it'll give you a chance to review which branches it will delete.

Github also has great online [tooling](https://github.com/percolatestudio/verso-web/branches) to review and remove branches. Remember, if branches have been deleted from the remote, run `git fetch --prune` to remove the local references. There doesn't seem to be a great tool to remove local branches that no longer exist on the remote. If you find one, update this wiki and post your solution to slack.

[1] This makes it easy to do code review on branches. Ideally you'd just convert the original ticket to a PR (this can be done), but the problem is that GH auto-closes the PR when it's merged, which we don't want given we don't close the ticket until it hits production.