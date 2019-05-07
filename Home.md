## Getting Started

- [[Core Concepts]]
- [[Advanced Lifecycle Options]]
- [[Behaviors]]
- [[Fakes]]

## Ecosystem

- [Machine.Specifications on NuGet](https://www.nuget.org/packages/Machine.Specifications)
- [Machine.Specifications.Should on NuGet](https://www.nuget.org/packages/Machine.Specifications.Should) - assertions library
- [Machine.Fakes](https://github.com/machine/machine.fakes) - fantastic faking framework that integrates deeply into MSpec

## Test Runners

- .NET Core
    - [dotnet test](https://github.com/machine/machine.vstestadapter)
    - [dotnet test for old project.json](https://github.com/machine/dotnet-test-mspec) (deprecated) - see [[.NET Core (.NET CLI)]] for migration info.
- .NET Framework
    - Visual Studio IDE plugins
       - [CodeRush](https://www.devexpress.com/Products/CodeRush/)
       - [CodeRush for Roslyn](https://www.devexpress.com/Products/CodeRush/coderush-for-roslyn.xml) 
       - [[ReSharper]]
       - [Visual Studio IDE](https://github.com/machine-visualstudio/machine.vstestadapter)
       - [TestDriven.NET](https://github.com/machine/machine.specifications.runner.tdnet)
       - [NCrunch](https://www.ncrunch.net/) Continuous test runner and code coverage plugin for Visual Studio
    - CI systems and Console runners
       - [dotnet test](https://github.com/machine/dotnet-test-mspec)
       - [Console](https://github.com/machine/machine.specifications.runner.console)
       - [Visual Studio Team Services](https://github.com/machine-visualstudio/machine.vstestadapter)
       - AppVeyor CI
       - TeamCity
       - TeamCity [parallel runner](https://github.com/ivanz/Machine.Specifications.TeamCityParallelRunner) that runs multiple assemblies in parallel


