## Getting Started

- [[Core Concepts]]
- [[Advanced Lifecycle Options]]
- [[Behaviors]]
- [[Fakes]]

## Installation

The following Nuget packages are required:

- [Machine.Specifications](https://www.nuget.org/packages/Machine.Specifications)

Install using the following command:

```
Install-Package Machine.Specifications
```

For .NET Core projects, the following are also required:

- [Microsoft.NET.Test.SDK](https://www.nuget.org/packages/Microsoft.NET.Test.Sdk)
- [Machine.Specifications.Runner.VisualStudio](https://www.nuget.org/packages/Machine.Specifications.Runner.VisualStudio)

We also recommend using:

| Package | Comments |
|--|--|
| [Machine.Specifications.Should](https://www.nuget.org/packages/Machine.Specifications.Should) | Fluent assertions for MSpec |
| [Machine.Fakes](https://github.com/machine/machine.fakes) | Fantastic faking framework that integrates deeply into MSpec. <br>Comes with `Moq`, `NSubstitute`, `FakeItEasy` and `RhinoMocks` flavors. |
| [Machine.Specifications.TeamCityParallelRunner](https://www.nuget.org/packages/Machine.Specifications.TeamCityParallelRunner) | Parallel runner for TeamCity |
| [Machine.Specifications.Reporting](https://www.nuget.org/packages/Machine.Specifications.Reporting) | Reporting library for test results |

## Test Runners

- .NET Core
    - [dotnet test](https://www.nuget.org/packages/Machine.Specifications.Runner.VisualStudio)
- .NET Framework
    - Visual Studio and plugins
       - [CodeRush](https://www.devexpress.com/Products/CodeRush)
       - [[ReSharper / Rider]]
       - [Visual Studio IDE](https://www.nuget.org/packages/Machine.Specifications.Runner.VisualStudio)
       - [TestDriven.NET](https://www.nuget.org/packages/Machine.Specifications.Runner.TDNet/)
       - [NCrunch](https://www.ncrunch.net/)
    - CI systems and Console runners
       - [dotnet test](https://www.nuget.org/packages/Machine.Specifications.Runner.VisualStudio)
       - [Console](https://www.nuget.org/packages/Machine.Specifications.Runner.Console)
       - [TeamCity parallel runner](https://www.nuget.org/packages/Machine.Specifications.TeamCityParallelRunner) 


