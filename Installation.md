## Automatic installation
The easiest way to install or uninstall FSC is to download the [latest release](https://github.com/RobotsOnDrugs/Moo.FuckScreenConnect-rs/releases) and use the included PowerShell script `install.ps1`. To uninstall, simply add the type parameter: `.\install.ps1 -Type Uninstall`. This script must be run as an administrator from the command line in PowerShell in the directory with the binaries. If you are upgrading from 0.3.1 or earlier, you *must* uninstall it using the installation script from that release before proceeding. The new installation script cannot uninstall it.

You may need to set PowerShell's execution policy to allow the script to run.
```powershell
Set-ExecutionPolicy -ExecutionPolicy Bypass
```
or, for only the script:
```powershell
Unblock-File '.\install.ps1'
```
If updating from version 0.3.x or earlier, it is highly advised to uninstall using the installation script from that release before installing version 0.4.

### install.ps1 Optional Parameters
There are a number of optional parameters for custom installation.
 - `ApplicationPath [custom\path\here]` - Specifies an alternate installation directory. Note: when uninstalling, this parameter must be set to the directory specified during installation. Default: `$env:ProgramFiles\FSC Service`
 - `Type [Install|Uninstall]` - Specifies whether to install or uninstall FSC. Default: `install`
 - `ServiceName [Name]` - Specifies a custom name for the service which will appear in places where services are displayed such as Task Manager or the Services application. When uninstalling, this parameter must be set to the name specified during installation. Default: `FSC Service`
 - `ManualStartup` - By default, the FSC service will start immediately during installation and will run automatically at boot. If set, the service must be started manually.
 - `ShowDebugMessages` - If set, additional information intended for aiding development will be shown. The messages that are displayed are subject to change.


## Manual installation and uninstallation (0.4.0 and later)
From an elevated PowerShell command prompt:
### Installation
If there is an existing installation, uninstall it before proceeding.
- Create the directory you'd like to use: `New-Item -ItemType Directory -Path <the new directory>` or create the directory from Explorer or such
- Copy the binaries: `Copy-Item -Path "fsc_*.exe" -Destination <the new directory>` or copy the files using Explorer or such
- Install the service: ```New-Service -Name "<service name>" -BinaryPathName "`"<path to fsc_service.exe>`" `"<service name>`"" -DisplayName "<service name>" -StartupType [Automatic|Manual|whatever other type you want]```
- Start the service: `Get-Service -DisplayName <service name> | Start-Service`
### Uninstallation
- Stop the service: `Get-Service -Name <service name> | Stop-Service`
- Remove the service: `sc.exe delete <service name>` or, with PowerShell Core: `Get-Service -Name <service name> | Remove-Service`
- Delete the `Remove-Item -Recurse <installation directory>`

## Manual Uninstallation (0.3.1 and earlier)
TODO