# Task Parameters Example
Below are two examples which demonstrate how the task parameters are configured.

## Net Core
### Visual Designer
![Net Core Task Parameters](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/master/wiki/img/Task_Parameters_Net_Core.png)

### YAML
```
  - task: bleddynrichards.Assembly-Info-Task.Assembly-Info-NetCore.Assembly-Info-NetCore@2
    displayName: 'Set Assembly Manifest Data'
    inputs:
      FileNames: '**/*.csproj'
      InsertAttributes: true
      WriteBOM: true
      GeneratePackageOnBuild: true
      PackageId: 'vsts-assemblyinfo-task'
      Authors: 'Bleddyn Richards'
      Company: '$(Company)'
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
      FileVersionNumber: '1990.03.*.*'
      InformationalVersion: '2.3.4-beta5'
      PackageVersion: '9.8.7-beta65'
```

## Net Framework
### Visual Designer
![Net Core Task Parameters](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/master/wiki/img/Task_Parameters_Net_Framework.png)