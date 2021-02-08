# Task Parameters Example
Below are two examples which demonstrate how the task parameters are configured.

## Net Core
### Visual Designer
![Net Core Task Parameters](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/master/wiki/img/Task_Parameters_Net_Core.png)

### YAML
```
steps:
- task: bleddynrichards.Assembly-Info-Task.Assembly-Info-NetCore.Assembly-Info-NetCore@2
  displayName: 'Set Assembly Manifest Data v2'
  inputs:
    FileNames: |
     **/NetCoreLib.csproj
     **/NetCoreConsoleApp.csproj
     **/NetCoreWebApp.csproj
    InsertAttributes: true
    WriteBOM: true
    GeneratePackageOnBuild: true
    PackageId: 'vsts-assemblyinfo-task'
    Authors: 'Bleddyn Richards'
    Company: 'Example Ltd'
    Product: 'Azure DevOps Assembly Info'
    Description: 'Assembly Info is an extension for Team Services that sets assembly information from a build.'
    Copyright: 'Copyright © $(date:YYYY) $(date:DD.MM.YYYY DD MMMM YYYY HH:mm a) Example Ltd'
    PackageLicenseUrl: 'https://github.com/BMuuN/vsts-assemblyinfo-task/License.md'
    PackageProjectUrl: 'https://github.com/BMuuN/vsts-assemblyinfo-task/release'
    PackageIconUrl: 'https://github.com/BMuuN/vsts-assemblyinfo-task/favicon.png'
    RepositoryUrl: 'https://github.com/BMuuN/vsts-assemblyinfo-task'
    RepositoryType: 'OSS for Azure Dev Ops'
    PackageTags: 'Tags, Build, Release, VSTS'
    PackageReleaseNotes: 'The extension will recursively search the specified Source Folder for all files listed in the Source Files field and set the assembly data. This will result in assembly files containing common company or product information.'
    Culture: 'en-GB'
    VersionNumber: '$(Build.BuildNumber)'
    FileVersionNumber: '3.4.*.*'
    InformationalVersion: '2.3.$(Build.BuildId)-beta5'
    PackageVersion: '9.8.7-beta65'
```

## Net Framework
### Visual Designer
![Net Core Task Parameters](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/master/wiki/img/Task_Parameters_Net_Framework.png)

### YAML
```
steps:
- task: bleddynrichards.Assembly-Info-Task.Assembly-Info-Task.Assembly-Info-NetFramework@2
  displayName: 'Set Assembly Manifest Data v2'
  inputs:
    FileNames: |
     **\AssemblyInfo.cs,**\AssemblyInfo.vb
     **\GlobalInfo.vb
     **\GlobalInfo.cs
    InsertAttributes: true
    WriteBOM: true
    Title: 'POS'
    Product: 'Azure DevOps Assembly Info'
    Description: 'Assembly Info is an extension for Team Services that sets assembly information from a build.'
    Company: 'Example Ltd'
    Copyright: 'Copyright © $(date:YYYY) $(date:DD.MM.YYYY DD MMMM YYYY HH:mm a) Example Ltd'
    Trademark: 'Trademark of Example Ltd'
    Culture: 'en-GB'
    VersionNumber: '$(Build.BuildNumber)'
    FileVersionNumber: '3.4.*.*'
    InformationalVersion: '2.3.$(Build.BuildId)-beta5'
```