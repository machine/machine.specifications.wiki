As long as you want to install latest unstable the process is pretty straight forward. 

* Goto Resharper > Extension Manager
* Select Include Prerelase
* Search for Machine.Specifications.Runner.\[Resharper|dotCover\]
* Install

If you want to install a version previous to the latest unstable you have to manually do that with the following approach:

* Follow the installation steps above
* Open %APPDATA%\JetBrains\ReSharper\vAny\packages.config with your favorite editor
* Edit the config with the appropriate version

```
    <?xml version="1.0" encoding="utf-8"?>
      <packages>
         <package id="Machine.Specifications.Runner.Resharper" version="CHANGE HERE, i.ex. 0.8.3-Beta0000-0011" />
         ...
    </packages>
```
* Save and restart Visual Studio
* Goto Resharper > Extension Manager and hit restore