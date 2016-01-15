## Install the .NET Version Manager (DNVM) and the .NET Execution Environment (DNX)

To install DNVM, Run the following curl command:

    curl -sSL https://raw.githubusercontent.com/aspnet/Home/dev/dnvminstall.sh | DNX_BRANCH=dev sh && source ~/.dnx/dnvm/dnvm.sh

Use DNVM to install DNX for .NET Core:

    dnvm upgrade -r coreclr

Or, Use DNVM to install DNX for [Mono](http://www.mono-project.com/docs/getting-started/install/mac/):

    dnvm upgrade -r mono

In this case, DNVM doesn't install Mono automatically. You may need to install [Mono](http://www.mono-project.com/download/) for OS X. Alternatively, you can install Mono via [Homebrew](http://brew.sh/).

Please see [Install ASP.NET 5 from the command-line](https://docs.asp.net/en/latest/getting-started/installing-on-mac.html#install-the-net-version-manager-dnvm) for more detail.

## Clone Scissorhands.NET and restore

Download the app via `git clone`:

    git clone https://github.com/aliencube/Scissorhands.NET.git scissorhands

Move into the src directory, and then install the dependencies with `dnu restore`. ASP.NET 5 is still in progress; that means you may require [additional feeds](https://www.myget.org/gallery/aspnet-contrib) for certain dependencies. CLI supports fallback source with `-f` flag.

    cd scissorhands/src
    dnu restore -f https://www.myget.org/F/aspnet-contrib/api/v3/index.json

We are ready to go! Let's run the app.

Go to the `Scissorhands.WebApp` directory

    cd Scissorhands.WebApp
    dnx web

Navigate to `localhost:5000`. To stop the web server, press `Ctrl + C`.