
# Version Numbers
A version number must be a numeric value in the format `digit.digit[.digit[.digit]]`.  
Digits inside square brackets are optional and conform to the standard:
```
major.minor.patch  
major.minor.build.revision
```
For example:  
```
1.0[.0]
1.0[.0.0]
2016.12[.31]
2016.12[.31.1]
```
There are several ways to configure the task to transform your build version numbers: -

## Build Number
To use the build definition date transforms `$(date:yyyy)` and revision number `$(Rev:r)` your version format must be specified from the `Build number format` on the `General` tab of the build definition.  To achieve this result set the `Build number format` to:  
```
$(Build.DefinitionName)_$(date:yyyy).$(date:MM).$(date:dd)$(Rev:.r)
```
For SemVer support use: `1.0.$(Rev:r)`  
Now click the Tasks tab, select the Assembly Info task and set the Version Number to: `$(Build.BuildNumber)`

## Build Id
If you wish to specify the major and minor numbers from the task the following options are available:
Using the Build Id: 1.0.$(Build.BuildId)

## Wildcard Versioning
The task supports wildcard versioning therefore it's possible to set you version numbers to the following:
Using the Build Id: 1.*.*
Using the Build Id: 1.2.*.*

the build and revision numbers are calculated as follows:

The build number as number of days since 1/1/2000
The release number as number of seconds since midnight divided by 2.