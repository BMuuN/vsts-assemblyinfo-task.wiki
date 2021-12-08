There are several ways to configure the extension to transform your build version numbers however before we dive in let's take a look at the tasks version parameters and their limitations:

- Assembly Version
- Assembly File Version
- Informational Version
- Package Version

The `Assembly File Version` and `Assembly Version` only allow numeric values in the format `digit.digit[.digit][.digit]`.  
Digits inside square brackets are optional and conform to the standard:

```
major.minor.patch  
major.minor.build.revision
```

The `Package Version` and `Informational Version` attributes are string values that represent additional version information included for informational purposes only for example `1.8847.7745-beta65`.

You can read more about the fields here:
- https://docs.microsoft.com/en-us/dotnet/framework/app-domains/assembly-versioning
- https://docs.microsoft.com/en-us/dotnet/standard/assembly/set-attributes

For additional content on versioning please see the following [Microsoft Doc](https://docs.microsoft.com/en-us/dotnet/framework/app-domains/assembly-versioning).

## Build Id
It is possible to utilise [Azure DevOps predefined build variables](https://docs.microsoft.com/en-us/azure/devops/pipelines/build/variables) to generate a unique version number.

Using the predefined build variable `$(Build.BuildId)` we can set a unique id on our version numbers by setting any the task version number fields to: `1.0.$(Build.BuildId)`.

This method allows us to control the `major.minor` version numbers with the revision/patch number being uniquely generated in our pipeline.

## Wildcard Versioning
The extension supports wildcard versioning therefore it's possible to set you version numbers to the following:
```
1.*.*
1.2.*.*
```

The build and revision numbers are calculated using the same algorithm as `msbuild` when it encounters a wildcard version number:

The build number is calculated as the number of days since 1/1/2000.  
The revision number is calculated as the number of seconds since midnight divided by 2.

## Build Revision
To use the build revision number `$(Rev:r)` in the version number we must edit the build pipeline and set the `Build number format` on the `Options` tab.

> The revision number variable `$(Rev:r)` will only work from the `Build number format` field.

To use the revision number set the `Build number format` to:  

```
$(Build.DefinitionName)_$(date:YYYY).$(date:MM).$(date:DD).$(Rev:r)
```

Now click the `Tasks` tab, select the `Assembly Info` extension and set the `Version Number` to: `$(Build.BuildNumber)`. 

This will result in the build number `BuildName_2018.05.17.5` being passed to the extension where it will extract the build number `2018.05.17.5` and apply it to the `AssemblyInfo.*` file.

> Due to the `Assembly File Version` and `Assembly Version` fields only allowing numeric values in the format `digit.digit[.digit][.digit]` the version number is extracted however this is only true for these fields!  
The `Package Version` and `Informational Version` fields allow string values therefore the entire build number format (`BuildName_2018.05.17.5`) is used for these fields.

## Keep Parts of Original Version
Added in v3 was the ability to keep parts of the original version number.  The original version number is the version number set in your source code, for example let's say you have the following version numbers defined in either your .Net Core or .Net Framework projects:

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <Version>4.17.0.0-beta5</Version>
  </PropertyGroup>

  ...

[assembly: AssemblyVersion("4.17.0.0")]
```

If you wanted to keep the major & minor segments and only replace the build & revision segments we can use a hash `#` in the version numbering on the task:  `#.#.2.$(Build.BuildId)`.  Using a hash `#` will skip a segment and in our example will ensure only the build & revision segments are replaced.  Assuming the `$(Build.BuildId)` is 2859 this will result in the version number: `4.17.2.2859`.

You can mix & match this approach with the wildcard versioning described above: `#.#.*.$(Build.BuildId)`.

## Additional Options
Don't forget all version numbers are available as [output variables](https://github.com/BMuuN/vsts-assemblyinfo-task/wiki/Output-Variables) to use in subsequent tasks on your pipelines.

You can also use [date transformations](https://github.com/BMuuN/vsts-assemblyinfo-task/wiki/Date-&-Time-Format#version-2) to use any part of a date within your versioning.

If you want to extract any part of a version number you could add a PowerShell task to extract the values from the output variables:

```
[string[]]$versionNumbers = "1990.03.7346.28299".Split('.',[System.StringSplitOptions]::RemoveEmptyEntries)

Write-Host "Major: $($versionNumbers[0])"
Write-Host "Minor: $($versionNumbers[1])"
Write-Host "Patch: $($versionNumbers[2])"
Write-Host "Revision: $($versionNumbers[3])" 
```

If you wish to store any of these version segments as variables on the pipeline to use in subsequent tasks you can use the following:

```
Write-Host "##vso[task.setvariable variable=MajorVersionNumber]$($versionNumbers[0])"
Write-Host "##vso[task.setvariable variable=MinorVersionNumber]$($versionNumbers[1])"
Write-Host "##vso[task.setvariable variable=PatchVersionNumber]$($versionNumbers[2])"
Write-Host "##vso[task.setvariable variable=RevisionVersionNumber]$($versionNumbers[3])"
```
