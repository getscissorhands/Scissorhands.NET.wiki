Currently, Visual Studio Code is the best option to develop ASP.NET 5 Applications on Mac OS X.

## Install Scissorhands.NET

Check out [this page](https://github.com/GetScissorhands/Scissorhands.NET/wiki/Installing-Scissorhands.NET-on-Mac-OS-X)

## Choose .NET version you like to use

    dnvm list

This will show you all .NET versions on your machine like below:

```
Active Version              Runtime Architecture OperatingSystem Alias
------ -------              ------- ------------ --------------- -----
  *    1.0.0-rc1-update1    coreclr x64          darwin          default
       1.0.0-rc1-update1    mono                 linux/osx
```

And choose a specific .NET version as follows:

    $ dnvm use 1.0.0-rc1-update1 -r mono    # to use Mono
    $ dnvm use 1.0.0-rc1-update1 -r coreclr # to use .NET Core

**We want Scissorhands.NET to work on .NET Core(CoreCLR) and Mono. Please test your code enough on the both before you send a PR.**

## Open Project on Visual Studio Code

1. Open the project directory on Visual Studio.
2. Open any .cs file in the project (e.g. src/Scissorshands.WebApp/Startup.cs)
3. Click a text "5 Projects" at the bottom right corner of the VS Code window
4. It will show you a list of sub-project's project.json files
5. Choose `project.json /src/Scissorhands.WebApp`
6. Now it is ready to go!
7. Hit `Cmd + L, Shift + R, Return` to run `dnx web`