# Task Parameters Example
Below are two examples which demonstrate how task parameters are configured.

## Net Core
### YAML
```yaml
variables:
  appVersion: '1.0.*-beta5'

steps:
- task: Assembly-Info-NetCore@3
  name: 'AI'
  displayName: 'Set Assembly Metadata'
  inputs:
    Path: '$(Build.SourcesDirectory)'
    FileNames: '**/*.csproj'
    InsertAttributes: true
    FileEncoding: 'utf-8' # 'auto' | 'ascii' | 'utf-7' | 'utf-8' | 'utf-16le' | 'utf-16be'
    WriteBOM: true
    GeneratePackageOnBuild: true
    PackageRequireLicenseAcceptance: false
    PackageId: 'vsts-assemblyinfo-task'
    Authors: 'Bleddyn Richards'
    Company: 'Example Ltd'
    Product: 'Azure DevOps Assembly Info'
    Description: 'Assembly Info is an extension for Azure DevOps.'
    Copyright: 'Copyright © $(date:YYYY) Example Ltd'
    PackageLicenseUrl: 'License.txt'
    PackageLicenseExpression: 'MIT'
    PackageProjectUrl: 'https://github.com/BMuuN/vsts-assemblyinfo-task/release'
    PackageIconUrl: 'favicon.png'
    RepositoryUrl: 'https://github.com/BMuuN/vsts-assemblyinfo-task'
    RepositoryType: 'OSS for Azure Dev Ops'
    PackageTags: 'Build,Release'
    PackageReleaseNotes: 'The extension will recursively search the specified Source Folder for all files listed in the Source Files field and set the assembly data. This will result in assembly files containing common company or product information.'
    Culture: 'en-GB'
    VersionNumber: '$(appVersion)'
    FileVersionNumber: '$(appVersion)'
    InformationalVersion: '$(appVersion)'
    PackageVersion: '$(appVersion)'
    LogLevel: 'verbose' # 'normal' | 'verbose' | 'off'
    FailOnWarning: false
    DisableTelemetry: false
    IgnoreNetFrameworkProjects: false
    UpdateBuildNumber: '$(Build.DefinitionName)_$(appVersion)'
    AddBuildTag: 'v$(appVersion)'
```

### Visual Designer
![Net Core Task Parameters](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/master/wiki/img/Task_Parameters_Net_Core.png)

## Net Framework
### YAML
```yaml
variables:
  appVersion: '1.0.*-beta5'

steps:
- task: Assembly-Info-NetFramework@3
  name: 'AI'
  displayName: 'Set Assembly Metadata'
  inputs:
    Path: '$(Build.SourcesDirectory)'
    FileNames: '**\AssemblyInfo.cs'
    InsertAttributes: true
    FileEncoding: 'utf-8'  # 'auto' | 'ascii' | 'utf-7' | 'utf-8' | 'utf-16le' | 'utf-16be'
    WriteBOM: true
    Title: 'POS'
    Product: 'Azure DevOps Assembly Info'
    Description: 'Assembly Info is an extension for Team Services that sets assembly information from a build.'
    Company: 'Example Ltd'
    Copyright: 'Copyright © $(date:YYYY) Example Ltd'
    Trademark: 'Trademark of Example Ltd'
    Culture: 'en-GB'
    Configuration: 'Release'
    VersionNumber: '$(appVersion)'
    FileVersionNumber: '$(appVersion)'
    InformationalVersion: '$(appVersion)'
    LogLevel: 'verbose' # 'normal' | 'verbose' | 'off'
    FailOnWarning: false
    DisableTelemetry: false
    UpdateBuildNumber: '$(Build.DefinitionName)_$(appVersion)'
    AddBuildTag: 'v$(appVersion)'
```

### Visual Designer
![Net Core Task Parameters](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/master/wiki/img/Task_Parameters_Net_Framework.png)