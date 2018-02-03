# Installation

MMALSharp has support for Mono 4.x, and experimental support for .NET Standard 2.0.

## Mono

### ARM6 (A models, B/+ models, Zero)

The easiest method for older Pi devices is to install Raspbian Stretch which has Mono 4.6.2 in the repositories allowing you to do a `sudo apt-get install mono-complete` straight out of the box.

If you're still running Raspbian Jessie, please follow the steps below:

1) `sudo apt-get update && sudo apt-get upgrade`
2) `sudo apt-get install mono-complete`
3) `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF`
4) `echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list`
5) `sudo apt-get update`
6) `sudo apt-get dist-upgrade`


### ARM7/8 (Pi 2 & 3)

Please visit the mono [website](http://www.mono-project.com/download/#download-lin-raspbian) for instructions on how to install the latest version on your Raspberry Pi. 

### Continued

Once Mono is installed, you can either build the source code yourself (see the Building from Source section below), or grab the latest pre-release build from [Myget](https://www.myget.org/gallery/mmalsharp).

## .NET Core

.NET Core is currently available on the Raspberry Pi 2 & 3 boards.

**Please note: The install instructions for .NET Core have changed since support was added and are subject to change in the future. The instructions below are up to date as of 11/07/2017. If you're having any issues running MMALSharp on .NET Core, please raise an issue and I'll look into it for you.**

### Installation
 
1. Follow the instructions [here](https://github.com/dotnet/core/blob/master/samples/RaspberryPiInstructions.md) on how to create a self-contained application for use on your Raspberry Pi.

2. In the root of your newly created application, create a `NuGet.config` file as seen below:

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <solution>
    <add key="disableSourceControlIntegration" value="true" />
  </solution>
  <packageSources>
    <!--To inherit the global NuGet package sources remove the <clear/> line below -->
    <clear />

    <add key="api.nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="mmalsharp" value="https://www.myget.org/F/mmalsharp/api/v3/index.json" />
  </packageSources>
</configuration>
```

3. Open your application's `.csproj` file and add the following (add another reference for `MMALSharp.FFmpeg` if you require this functionality). Change the version numbers to the latest found in the [MyGet gallery](https://www.myget.org/gallery/mmalsharp) for MMALSharp:

```
<ItemGroup>    
    <PackageReference Include="Nito.AsyncEx" Version="5.0.0-pre-02" />    	
    <PackageReference Include="MMALSharp" Version="0.3.0.87" />	
</ItemGroup> 
```

4. In CMD run `dotnet restore` at the application root to import the MMALSharp NuGet package
5. Apply one of the examples to your `Program.cs` file in your new .NET Core app, adding any namespaces as required.
6. In CMD run `dotnet build` to build the application
7. Run `dotnet publish -r linux-arm` - this will create a new directory called `publish` within the debug directory of your new application.
8. Copy the contents of that folder over to your Raspberry Pi
9. You should now have a self-contained application that can be ran on your Raspberry Pi. You will probably need to run `sudo chmod +x ./APPLICATIONNAME` to make it an executable file.


## Building from Source

If you wish to build from source, follow the below steps:

1. Clone the repository by running `git clone https://github.com/techyian/MMALSharp.git`
2. Open the solution in Visual Studio
3. Restore NuGet packages & build the solution. If you have the .NET Core SDK installed you can also make use of the `dotnet restore` and `dotnet build` commands to build the solution.