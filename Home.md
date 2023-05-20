# NVC Scheduler
The NVC scheduler was created to give the club a way to create beach schedules from schedule templates developed over the years from various volunteers. It allows league admins to create schedules quickly and efficiently without having to manually create them online (tedious) or subscribe to a third-party schedule creation software (costly). 

## About the Software
The scheduler is written in JavaScript with the `React` and `Electron` frameworks to create an application. It is packaged as a portable web application that is self-contained and independent of third-party software. If your computer can run a web-browser, it can run the scheduler. It is installed & uninstalled like any other software you would download from the internet.

## Installation on Windows

An installer is attached to each software [Release](https://github.com/magalhaesjr/NVC-Scheduler/releases). Running the installer will install the scheduler on your computer

- Download an installer from the appropriate release
- Run the installer
  > **NOTE: Windows may not trust the application by default (You'll see a "Windows Protected Your PC" message. You can override the smartscreen to proceed with the install. See [Security](https://github.com/magalhaesjr/NVC-Scheduler/wiki/home##Security)**
- Choose an installation directory

## Uninstalling

Once installed, the application is like any other application on your computer. You can uninstall it using the build-in Windows functions

- Click on the Windows icon to launch the `Start Menu`
- Choose `Settings` (the gear icon)
- Select `Apps`
- Select `NVC-Scheduler`
- Choose `Uninstall`

## Security

The installer is signed with a self-signed certificate to verify its integrity. The certificate is not registered in Windows trust authority, and as such will not be trusted by Windows by default. For the privilege of being trusted, Microsoft charges ~$500 per year... Not money well spent for such a specialized application. To override the smartscreen filter

- Click on `More Info`
- Click on `Run Anyway`

### Verify the Installer

If you wish to verify the integrity of the executable you downloaded, you can verify the file integrity by checking the file size and hashes vs the published attributes in the [Release Notes](https://www.github.com/magalhaesjr/NVC-Scheduler/releases) page

- Press <kbd>Windows</kbd> + <kbd>r</kbd>
- Type `cmd` and click `Ok`
- cd into the directory with the file

```shell
cd C:/Users/{your user name}/Downloads
```

- Use the `dir` command to get the file size in bytes

```shell
# Replace the x.x.x with release number
dir "NVC-Scheduler.Setup.x.x.x.exe"
```

- Show the MD5 hash of the installer using the `certutil` command

```shell
# Replace the x.x.x with release number
certutil -hashfile "NVC-Scheduler.Setup.x.x.x.exe" MD5
```

- Show the SHA256 hash of the installer using the `certutil` command

```shell
# Replace the x.x.x with release number
certutil -hashfile "NVC-Scheduler.Setup.x.x.x.exe" SHA256
```

## Installation on Mac or Linux
The scheduler is only packaged on windows (native development OS). You can create your own installer by cloning the repository on the target OS, installing the dependencies using `npm install` and then packing the installer by running `npm run package`. The detailed steps of performing this operation are beyond the scope of this instruction
