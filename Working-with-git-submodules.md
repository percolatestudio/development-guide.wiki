We're now using git submodules to manage private packages within our Meteor projects. This introduces some extra complexity around working with the codebase, especially when switching branches. 

This page is an evolving document that aims to loosely capture and document our experience in order to eventually form a complete 'how-to' of working with submodules and sidestepping any gotchas.

- Add new submodules together with a branch rather than as a detached head. See [this](http://git-scm.com/book/en/v2/Git-Tools-Submodules#Working-on-a-Project-with-Submodules). Ensure the branch name is added to `.gitmodules` so it's tracked in the parent repo. This allows us to run `git submodule update --rebase --remote`, which is like doing a `git pull` for the submodules.

## Package lifecycle

The lifecycle of a "percolate" package `X` developed as part of a project `Y` goes something like this.

1. The package is added manually to the project via `meteor create --package X` inside `Y`. 

  The package is directly checked into `Y`'s git repository, work progresses on `X` over time.

2. Some time later after some amount of stabilization -- `X` is needed in project `Z`. percolatestudio/X is created on github, and `X` is added as a submodule to both `Y` and `Z`. Both projects are anchored to `master` at this point.

  The package is public but not on atmosphere. Others can use it at their own risk but it's undocumented, subject to drastic change and in no way polished.

3. Once the API and package stabilizes to the point where we can say it's supported, `percolate:X` is published to atmosphere, and the submodule is removed from `Y` and `Z`.

4. If further development is needed on `X` in `Y`, `X` is re-added as a submodule, anchored to the `devel` branch of `X`. Releases can happen in this state.