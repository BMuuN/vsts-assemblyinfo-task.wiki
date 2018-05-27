
# Version Numbers
A version number must be a numeric value in the format `digit.digit[.digit][.digit]`.  
Digits inside square brackets are optional and conform to the standard:
```
major.minor.patch  
major.minor.build.revision
```
For example:  
```
1.0.31
1.0.31.1
1.0.8723
1.0.8723.2317
```
There are several ways to configure the extension to transform your build version numbers: -

## Build Number
To use the build definition date transforms `$(date:yyyy)` and revision number `$(Rev:r)` your version format must be specified from the `Build number format` on the `General` tab of the build definition.  To achieve this result set the `Build number format` to:  
```
$(Build.DefinitionName)_$(date:yyyy).$(date:MM).$(date:dd)$(Rev:.r)
```
For SemVer support use: `1.0.$(Rev:r)`

Now click the `Tasks` tab, select the `Assembly Info` extension and set the Version Number to: `$(Build.BuildNumber)`  
This will result in the `$(Build.BuildNumber)` being set to `BuildDefinitionName_2018.05.17.5`.

The Assembly Info extension will extract the build number `2018.05.17.5` from the `$(Build.BuildNumber)` and apply it to the `AssemblyInfo.*` file.

## Build Id
An alternative to specifying the version number within the `Build number format` is to specify the version number directly within the extension.  You can utilise [Team Services build variables](https://docs.microsoft.com/en-us/vsts/build-release/concepts/definitions/build/variables), such as the build id to generate a unique version number.

This method allows you to specify the `major.minor` version directly on the task itself.  To achieve this result, from the `Assembly Info` task set the version number to: `1.0.$(Build.BuildId)`

The `$(Build.BuildId)` will generate a unique number on each build and ensures a unique patch/revision number is used on each build.

## Wildcard Versioning
The extension supports wildcard versioning therefore it's possible to set you version numbers to the following:
```
1.*.*
1.2.*.*
```

The build and revision numbers will be generated for each build and are calculated using the same algorithm as `msbuild` when it encounters a wildcard version number:

The build number is calculated as the number of days since 1/1/2000.  
The release number is calculated as the number of seconds since midnight divided by 2.

> For additional explanation on versioning please see the following [Microsoft Doc](https://docs.microsoft.com/en-us/dotnet/framework/app-domains/assembly-versioning).