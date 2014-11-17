We're now using git submodules to manage private packages within our Meteor projects. This introduces some extra complexity around working with the codebase, especially when switching branches. 

This page is an evolving document that aims to loosely capture and document our experience in order to eventually form a complete 'how-to' of working with submodules and sidestepping any gotchas.

- Add new submodules together with a branch rather than as a detached head. See [this](http://git-scm.com/book/en/v2/Git-Tools-Submodules#Working-on-a-Project-with-Submodules). Ensure the branch name is added to `.gitmodules` so it's tracked in the parent repo. This allows us to run `git submodule update --rebase --remote`, which is like doing a `git pull` for the submodules.