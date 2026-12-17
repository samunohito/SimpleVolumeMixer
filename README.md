# SimpleVolumeMixer

Windows 10 (build 19041 or later) or Windows 11 is required.

## Run from source

With the .NET 10 SDK, the solution targets .NET 10 only.

```powershell
dotnet run --project SimpleVolumeMixer
dotnet test SimpleVolumeMixer.sln
```

With the .NET 11 SDK, the solution targets both .NET 10 and .NET 11.
Select a framework when running or publishing. To test both versions,
install both Windows Desktop Runtimes and run the tests without a framework filter.

```powershell
dotnet run --project SimpleVolumeMixer -f net10.0-windows10.0.19041.0
dotnet run --project SimpleVolumeMixer -f net11.0-windows10.0.19041.0
dotnet test SimpleVolumeMixer.sln
```

## Run a release

Extract the archive and open the folder matching your Windows Desktop Runtime
(.NET 10 or .NET 11). Launch `SimpleVolumeMixer.exe` from that folder.
Keep its DLLs, configuration files and subfolders alongside the executable.

To create a local distribution, publish the desired framework and use the entire
`publish` folder. For example, with the .NET 11 SDK, run the following command.

```powershell
dotnet publish SimpleVolumeMixer -c Release -f net11.0-windows10.0.19041.0
```

CSCore 1.2.1.2 uses a .NET Framework assembly and produces NuGet warning NU1701.
