# Introduction
The tables below lists all attributes each tasks is configured to replace.

## Net Core
| Attribute | Description |
|-----------|----------|
| GeneratePackageOnBuild | |
| PackageRequireLicenseAcceptance | A Boolean value that specifies whether the client must prompt the consumer to accept the package license before installing the package. |
| PackageId | Specifies the name for the resulting package. |
| Version | Specifies the version that the resulting package will have. |
| Authors | A semicolon-separated list of packages authors, matching the profile names on nuget.org. |
| Company | Provides the company name for the assembly. |
| Product | Provides the product information for the assembly. |
| Description | Provides a short description that summarizes the nature and purpose of the assembly. |
| Copyright | Provide the assembly or product copyright information. |
| PackageLicenseUrl | An URL to the license that is applicable to the package. |
| PackageProjectUrl | A URL for the package's home page, often shown in UI displays as well as nuget.org. |
| PackageIconUrl | A URL for a 64x64 image with transparent background to use as the icon for the package in UI display. |
| RepositoryUrl | Specifies the URL for the repository where the source code for the package resides and/or from which it's being built. |
| RepositoryType | Specifies the type of the repository. |
| PackageTags | A semicolon-delimited list of tags that designates the package. |
| PackageReleaseNotes | Release notes for the package. |
| NeutralLanguage | Informs the resource manager of an app's default culture. |
| AssemblyVersion | Provides a assembly version for the application. |
| FileVersion | Provides a file version for the application. |
| InformationalVersion | Provides a text version for the application. |

> For more information regarding Net Core assembly attributes please see the following [Microsoft Doc](https://docs.microsoft.com/en-us/dotnet/core/tools/csproj#nuget-metadata-properties)

## Net Framework
| Attribute | Description |
|-----------|----------|
| AssemblyTitle | Provides a friendly name for the assembly. |
| AssemblyProduct | Provides the product information for the assembly. |
| AssemblyDescription | Provides a short description that summarizes the nature and purpose of the assembly. |
| AssemblyCompany | Provides the company name for the assembly. |
| AssemblyCopyright | Provide the assembly or product copyright information. |
| AssemblyTrademark | Provides the assembly or product trademark information. |
| AssemblyCulture | Provides information on what culture the assembly supports. |
| AssemblyConfiguration | Provides the build configuration for the assembly, such as debug or release. |
| AssemblyVersion | Provides a assembly version for the application. |
| AssemblyFileVersion | Provides a file version for the application. |
| AssemblyInformationalVersion | Provides a text version for the application. |

> For more information regarding Net Framework assembly attributes please see the following [Microsoft Doc](https://docs.microsoft.com/en-us/dotnet/framework/app-domains/set-assembly-attributes)