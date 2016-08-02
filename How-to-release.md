1. Edit the [`appveyor.yml`](https://github.com/machine/machine.specifications/blob/master/appveyor.yml) file and update the version number and GitHub release notes.
2. Create a `vX.Y.Z` Git tag and push it.

This will trigger a build in AppVeyor and automatic push to NuGet and the creation of the GitHub release with the release notes from the `appveyor.yml` file.