# Introduction
With the release of version 2 the extension has been re-written from the ground up using Node JS and includes a number of breaking changes.

## Task Split
Version 1 consisted of a single task which set the assembly data for Net Core, Net Standard and Net Framework projects.  This approach proved difficult to maintain as the .Net Framework consists of different attributes compared with Net Core and Net Standard.  For this reason the extension was split into 2 separate tasks: `.Net Framework` and `.Net Core & .Net Standard`, this allows each tasks to perform a specific purpose and allows us to target specific values much easier.

## Upgrade Path
To ensure a smooth upgrade we recommend 
1) Disabling the current task in your pipeline
1) Adding a new assembly info task which targets v2 of the extension, ensuring the chosen task for your desired project (Net Core/Standard or Net Framework).
1) Copy the parameter values from task v1 to task v2.

## Date and Time Formatting
A new implementation of the date & time formatting has been implemented for the `Copyright` field.  Please see the dedicated [wiki page](https://github.com/BMuuN/vsts-assemblyinfo-task/wiki/Copyright) for further explanation.