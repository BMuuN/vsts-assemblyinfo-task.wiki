# Introduction
With the release of v3 it is now possible to add a tag to a build and update the build name during runtime.

## Task
The following "Tagging" task parameters allow for the configuration of these options:

![Task Tagging](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/3.0.x/wiki/img/Build_Tagging.png)

Both fields accept [date and time formats](https://github.com/BMuuN/vsts-assemblyinfo-task/wiki/Date-&-Time-Format) including any flavour of [versioning](https://github.com/BMuuN/vsts-assemblyinfo-task/wiki/Versioning).

## Task Output
When the task is running you will see the fields displayed in the output (if you have verbose logging enabled):

![Task Output](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/3.0.x/wiki/img/Build_Tagging_Print_Output.png)

The final step of the task will add a tag and update the build name:

![Task Running](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/3.0.x/wiki/img/Build_Tagging_Task_Running.png)

> Please note the build name and tag are only added if a value has been provided.

## Result
Once the build has completed successfully the tag is visible on the build and the name of the build has been updated:

![Build Tagged](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/3.0.x/wiki/img/Build_Tagging_Tagged.png)

Azure DevOps allows you to filter on tags making it easy for you to find a specific build:

![Filtering Builds on Tags](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/3.0.x/wiki/img/Build_Tagging_Filtering.png)

## Tag Source
Given that we can add versioning to our build name this allows us to tag the commit that triggered the build.  From the `Get sources` tab on the build we can specify to tag the branch on every build or every successful build:

![Task Tag Sources](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/3.0.x/wiki/img/Build_Tagging_Tag_Source.png)

The result of this is displayed in GitHub under the branch [tags](https://github.com/BMuuN/vsts-assemblyinfo-task/tags):

![GitHub Tag](https://github.com/BMuuN/vsts-assemblyinfo-task/blob/3.0.x/wiki/img/Build_Tagging_Tag_Source_Tags.png)
