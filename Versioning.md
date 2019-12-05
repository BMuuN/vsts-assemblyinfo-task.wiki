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

Using the predefined build variable `Build.BuildId` we can set a unique id on our version numbers by setting the `Assembly Info` task version number to: `1.0.$(Build.BuildId)`.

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
To use the build revision number `$(Rev:r)` in the version number we must utalise the `Build number format` on the `General` tab of the build definition.

> The revision number variable `$(Rev:r)` will only work from the `Build number format` field.

To consume the revision number set the `Build number format` to:  

```
$(Build.DefinitionName)_$(date:YYYY).$(date:MM).$(date:DD).$(Rev:r)
```

Now click the `Tasks` tab, select the `Assembly Info` extension and set the `Version Number` to: `$(Build.BuildNumber)`. 

This will result in the build number `BuildDefinitionName_2018.05.17.5` being passed to the extension where it will extract the build number `2018.05.17.5` and apply it to the `AssemblyInfo.*` file.

> Due to the `Assembly File Version` and `Assembly Version` fields only allowing numeric values in the format `digit.digit[.digit][.digit]` the version number is extracted however this is only true for these fields!  
The `Package Version` and `Informational Version` fields allow string values therefore the entire build number format (`BuildDefinitionName_2018.05.17.5`) is used for these fields.
