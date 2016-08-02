## Getting Started

- [[Core Concepts]]
- [[Behaviors]]
- [[Advanced Lifecycle Options]]

## Ecosystem

- [Machine.Specifications on NuGet](https://www.nuget.org/packages/Machine.Specifications)
- [Machine.Specifications.Should on NuGet](https://www.nuget.org/packages/Machine.Specifications.Should) - assertions library
- [Machine.Fakes](https://github.com/machine/machine.fakes) - fantastic faking framework that integrates deeply into MSpec

## Test Runner Compatibility

- .NET Core
    - [dotnet test](https://github.com/machine/dotnet-test-mspec)
- .NET Framework
    - Visual Studio IDE plugins
       - [CodeRush](https://www.devexpress.com/Products/CodeRush/)
       - [CodeRush for Roslyn](https://www.devexpress.com/Products/CodeRush/coderush-for-roslyn.xml) 
       - [ReSharper](https://github.com/machine/machine.specifications.runner.resharper)
       - [Visual Studio IDE](https://github.com/machine-visualstudio/machine.vstestadapter)
       - [TestDriven.NET](https://github.com/machine/machine.specifications.runner.tdnet)
    - CI systems
       - [Console](https://github.com/machine/machine.specifications.runner.console)
       - AppVeyor supports MSpec out of the box
       - TeamCity supports MSpec out of the box, but there is also a [parallel](https://github.com/ivanz/Machine.Specifications.TeamCityParallelRunner) that runs multiple assemblies in parallel


