## Package lifecycle

Packages typically start their life as functionality required for a specific project. As they evolve and it becomes clear other projects could benefit from the functionality, the package should be published privately (as a git submodule). If the decision is later made that the package might benefit the community at large and we are happy with maintaining it - it then should be published to atmosphere and supported.

In general, there will be a project that is 'driving a package forward'. In other words, the package was probably born as part of this project, and feature development is driven by this project. In this case, it's ok to leave the package in the project as a submodule for convenience, even if new versions are pushed to atmosphere.

1. Create `packages/foo` and begin development.
2. In order to share `foo` with other projects, create a git repo for it (it's ok if this is public) and within the project, make it a submodule (instead of just a directory).
3. When it's time to share `foo` with the world, publish the package to atmosphere (remembering to add an `release/X.Y.Z` tag). Within `foo`'s main parent project, either retain `foo` as a submodule to make development easier, or instead add it as an atmosphere package.

## Do's/Don'ts

- Packages should always use `api.export` to export their namespace. You should hang package API's off exported namespace(s).
- Refrain from modifying other package's namespaces and/or monkey patching their code.
- Packages *may* modify the app's environment just by being included (e.g the `fastclick` package). When writing a package that does this and has no API is the only time it's acceptable not to include any exports.
- Always add a `Readme.md` that describes what the package does along with it's API and configuration. An example to look at/copy is [SyncedCron](https://github.com/percolatestudio/meteor-synced-cron).
- If the package is for internal use or under development, make a note in it's readme.
- *TBD* Code should be documented using jsdoc??

