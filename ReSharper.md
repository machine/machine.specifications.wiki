ReSharper Plugin: https://github.com/machine/machine.specifications.runner.resharper

MSpec a plugin to integrate with the ReSharper test runner, custom naming rules, and code annotations.

More information can be found under [the resharper repo](https://github.com/machine/machine.specifications.runner.resharper). Please provide feedback, feature requests, issues and more in that repository.

## Code Annotations

By default, ReSharper thinks that specification classes (those with the `[Subject]` attribute) and their internals are unused. To change this behavior in Visual Studio:

 1. Open the ReSharper Options (ReSharper -> Options...)
 1. Select "Code Annotations"
 1. Ensure that the namespace "Machine.Specifications.Annotations" is checked
 1. Click "OK"
 1. Make sure your reports are decorated with `[Subject]` attribute

## Templates

The file, live, and surround templates can be imported from `Misc\ReSharper.*.DotSettings`. The single file template creates a basic context. The single surround template wraps a `Catch.Exception` call ([more information how to use them][11]). The live templates cover the major delegates:

 * `mse`, an `Establish` delegate
 * `msb`, a `Because` delegate
 * `msi`, an `It` delegate
 * `msf`, a failing `It` delegate, use in combination with the `Catch` surround template
