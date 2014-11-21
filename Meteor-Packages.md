## Package lifecycle

Packages typically start their life as functionality required for a specific project. As they evolve and it becomes clear other projects could benefit from the functionality, the package should be published privately (as a git submodule). If the decision is later made that the package might benefit the community at large and we are happy with maintaining it - it then should be published to atmosphere and supported.

In general, there will be a project that is 'driving a package forward'. In other words, the package was probably born as part of this project, and feature development is driven by this project. In this case, it's ok to leave the package in the project as a submodule for convenience, even if new versions are pushed to atmosphere.

To summarize, the lifecycle of a "percolate" package `X` developed as part of a project `Y` goes something like this.

1. The package is added manually to the project via `meteor create --package X` inside `Y`. 

  The package is directly checked into `Y`'s git repository, work progresses on `X` over time.

2. Some time later after some amount of stabilization -- `X` is needed in project `Z`. percolatestudio/X is created on github, and `X` is added as a submodule to both `Y` and `Z`. Both projects are anchored to `master` at this point.

  The package is public but not on atmosphere. Others can use it at their own risk but it's undocumented, subject to drastic change and in no way polished.

3. Once the API and package stabilizes to the point where we can say it's supported, `percolate:X` is published to atmosphere, and the submodule is removed from `Y` and `Z`.

4. If further development is needed on `X` in `Y`, `X` is re-added as a submodule, anchored to the `devel` branch of `X`. Releases can happen in this state.

## Do's/Don'ts

- Packages should always use `api.export` to export their namespace. You should hang package API's off exported namespace(s).
- Refrain from modifying other package's namespaces and/or monkey patching their code.
- Packages *may* modify the app's environment just by being included (e.g the `fastclick` package). When writing a package that does this and has no API is the only time it's acceptable not to include any exports.
- Always add a `Readme.md` that describes what the package does along with it's API and configuration. An example to look at/copy is [SyncedCron](https://github.com/percolatestudio/meteor-synced-cron).
- If the package is for internal use or under development, make a note in it's readme.
- *TBD* Code should be documented using jsdoc??

