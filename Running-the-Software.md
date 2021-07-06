Follow these steps to build and run the software locally.

# Prepare
1. Install [Visual Studio](https://visualstudio.microsoft.com/vs)
2. Install [.NET 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48)

# Clone
3. Use [the repository's homepage](https://github.com/lancehilliard/BusyLight) to [clone the code to Visual Studio](https://github.com/github/VisualStudio/blob/master/docs/using/cloning-a-repository-to-visual-studio.md)

# Configure
4. Add your [Configuration](https://github.com/lancehilliard/BusyLight/wiki/Configuration) to your local repository's filesystem

# Build
5. Open `src\BusyLight.sln` in Visual Studio
6. [Change Visual Studio to the Release Configuration](https://stackoverflow.com/a/36908530/116895)
7. Build the BusyLight solution
    * From Visual Studio's "Build" menu, choose "Rebuild Solution"

# Register BusyLight.ActivityPublisher
Register this service on any computer(s) whose work should light up your BusyLight.

8. Register the service executable as a Windows Service
    * [PowerShell 7's `New-Service` cmdlet makes it easy](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-service?view=powershell-7.1)
        * **-Name** BusyLight.ActivityPublisher
        * **-BinaryPath** "C:\full\path\to\BusyLight\src\BusyLight.ActivityPublisher\bin\ _Release_ \BusyLight.ActivityPublisher.exe"
9. Edit the service registration Properties to "Log On" as a user having rights to read the Windows Registry
    * Open the Services app (search the Start Menu for "Services")
    * Browse to the `BusyLight.ActivityPublisher` service
    * Right-click on the service and choose `Properties`
    * On the `Log On` tab, specify the appropriate account
    * Save and Close, returning to the list of services
10. Run the service
    * Right-click on the service and choose `Start`

# Register BusyLight.LightSubscriber
Register this service on the computer that the BlinkStick is plugged into.

11. Register the service executable as a Windows Service
    * [PowerShell 7's `New-Service` cmdlet makes it easy](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-service?view=powershell-7.1)
        * -Name BusyLight.LightSubscriber
        * -BinaryPath "C:\full\path\to\BusyLight\src\BusyLight.LightSubscriber\bin\Release\BusyLight.LightSubscriber.exe"
12. Run the service
    * Right-click on the service and choose `Start`

Throughout this entire repository: Please share any documentation improvement opportunities you see.