How to replicate the development environment for this project.

# SDKs & Tools
* Install .NET SDK Version 8 [.NET v8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-8.0.408-windows-x64-installer)
* Install Git [GIT](https://git-scm.com/)
* C# Libraries used include: Spectre Console, Coverlet

* Spectre Console (See [SpectreConsole.Net](https://spectreconsole.net/quick-start)
    * Run these from the Project folder (ExpenseTrackerApp)
    * `dotnet add package Spectre.Console`
    * `dotnet add package Spectre.Console.Cli`
    * Add `using Spectre.Console;` to the beginning of your code (e.g. in the _ConsoleUI.cs_ file)
* For verbose testing with Coverlet, first obtain Coverlet (if not installed) via:
    * `cd ./ExpenseTrackerApp.Tests`
    * `dotnet add package coverlet.msbuild`

<br>

# Clone the Repository to Local
* Clone via: `git clone https://github.com/gamebr8ker/CS690-FinalProject.git`

<br>

# Running
* Run via the Project Directory:
    * CD into Solution Directory `cd ExpenseTracker`
    * CD into Project Directory `cd ExpenseTrackerApp`
    * Run Project `dotnet run`

<br>

# Testing

* Run (simple) testing from the root folder (that contains the .sln file) via:
    * `dotnet test`

* Run (verbose) testing with test coverage info from the root folder (that contains the .sln file) via:
    * `dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura`

<br>

# Development
* Create a branch
* Conduct changes
* Test locally
* Commit/push your branch
* Create a Pull Request

<br>

# Making a Release
* From Project Directory (.../ExpenseTracker/ExpenseTrackerApp):
    * `dotnet publish`
    * Navigate to /bin/release
    * Copy any relevant / necessary data files to /bin/release as well.
    * Create zip file of the executables (in the /release folder) via `zip -r ExpenseTracker.zip *`
        * On Windows, do this via the GUI, compressing the folder to .zip.
    * Create a new GitHub release, with version number and notes
    * Unzip locally, and run Terminal at the unzipped folder, running `ExpenseTrackerApp.dll`
