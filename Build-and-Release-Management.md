## Releasing

1. Edit the [`appveyor.yml`](https://github.com/machine/machine.specifications/blob/master/appveyor.yml) file and update the version number and GitHub release notes.
2. Create a `vX.Y.Z` Git tag and push it.

This will trigger a build in AppVeyorCI and automatic push to NuGet and the creation of the GitHub release with the release notes from the `appveyor.yml` file.

### Note on CI

Most of the Machine.Specifications ecosystem is using AppVeyor CI.

Some things are still hosted on [bbv Software Services AG TeamCity infrastructure](https://teamcity.bbv.ch/project.html?projectId=MachineSpecifications). They kindly sponsored access to their public CI servers. We profit there from more recent TeamCity versions and faster build agents.
