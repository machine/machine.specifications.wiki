Debugging the ReSharper test runner must be a real treat :)

 1. Launch a new VS instance like this:

      ```bat
      > devenv.exe /rootsuffix mspec
      ```

 1. Load Machine.Specifications.sln.
 1. Set Machine.Specifications.ReSharperRunner.Debug.VS2010 as the startup project.
 1. Set the following in the same project's Debug properties:

    * Start external program: 

        `<vs-install-dir>\Common7\IDE\devenv.exe`

    * Command line arguments:

        `/rootsuffix mspec /ReSharper.Internal /ReSharper.Plugin "<soluton-dir>\Build\Debug\<MSpec runner>.dll"`
   
## Optional
To make debugging JetBrains's external task runner process easier (that is, everything inside `RecursiveMSpecTaskRunner`), enable the following option in the debugged Visual Studio instance: 

> ReSharper | Options | Tools/Unit Testing | Enable Debug (Internal)

Visual Studio will choose the debugger based on the framework version the plugin is compiled against. This why we need a debugger project for each version of Visual Studio ReSharper supports. To debug the plugin for 
 * ReSharper on VS 2010/2012, use Machine.Specifications.ReSharperRunner.Debug.VS2010
 * ReSharper on VS 2008, *transiently* switch the Machine.Specifications.ReSharperRunner.Debug.VS2010 to be compiled against .NET 3.5 (or create a new debugger project for .NET Framework 3.5).