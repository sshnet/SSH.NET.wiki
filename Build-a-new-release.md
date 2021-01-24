### Prerequisites

Ensure the following software is installed:

- [HTML Help Workshop 1.3](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/htmlhelp/microsoft-html-help-downloads)
- [Sandcastle Help File Builder & Visual Studio Package](https://github.com/EWSoftware/SHFB/releases/)

### Prepare master branch

For **SSH.NET** we're always building our releases from the **master** branch, hence the following steps need to be taken to prepare this branch:

1. Ensure any commits, that are part of the scope of the release, are merged from the **develop** branch to the **master** branch.
2. Switch to the **master** branch.
3. Make sure you have no local changes.
4. Pull any changes from **remote**.
5. Update the following custom attributes in **src/Renci.SshNet/Properties/CommonAssemblyInfo.cs**:
   * AssemblyCopyright
   * AssemblyVersion
   * AssemblyFileVersion
   * AssemblyInformationalVersion
6. Commit and push changes to **master** branch.

### Build modern TFM support

1. Switch to **master** branch on your host machine.
2. Make sure you have no local changes.
3. Pull any changes from **remote**.
4. Start a **Developer Command Prompt for VS2019**.
5. Navigate to the **Build** folder of the **SSH.NET** checkout directory.
6. Execute the following command:

> msbuild /p:ReleaseVersion=\<version\> /t:CleanModern /t:PreparePackageModern

### Build classic TFM support

1. Launch VM containing necessary software for building the assemblies for classic target framework.
2. Switch to **master** branch.
3. Make sure you have no local changes.
4. Pull any changes from **remote**.
5. Start a **Developer Command Prompt for VS2015**.
6. Navigate to the **Build** folder of the **SSH.NET** checkout directory.
7. Execute the following command:

>     msbuild /p:ReleaseVersion=<version> /t:CleanClassic /t:PreparePackageClassic

8. Copy the content of the `<SSH.NET checkout>/Build/target/nuget-<version>` folder to the following directory on your host machine:

>     <SSH.NET checkout directory>\build\target\nuget-<version>

### Package

Execute the following steps on your host machine:

1. Start a **Developer Command Prompt for VS2019**.
2. Navigate to the **Build** folder of the **SSH.NET** checkout directory.
3. Set the **SHFBROOT** environment variable to the **Sandcastle Help File Builder** installation directory.

   For example:
>     set SHFBROOT=C:\Program Files (x86)\EWSoftware\Sandcastle Help File Builder

4. Execute the following command:

> msbuild /p:ReleaseVersion=\<version\> /t:Package

5. Create a tag named after the version you're releasing.

For example:
>     git tag -a "2020.0.0-beta1" -m "Release 2020.0.0 beta 1"

6. Push your changes (including tags).

For example:
>     git push origin "2020.0.0-beta1"

7. Update the release on GitHub with:
* The newly created tag on **master**.
* The binary distribution package.
* The compiled HTML Help file
8. Publish the GitHub release.
9. Publish the NuGet package.