[Up](https://github.com/gecko-8/devwiki/wiki/Jira)

# Cloud

The Cloud version of Jira doesn't have an explicit Archive feature. The following steps simulate it by "hiding" the "archived" projects.

## Create an Archive Permission Scheme (only need to do for first project)

1. Click Settings (gear) in top right
1. Click Issues
1. Click Permission Schemes
1. Click Add Permission Scheme
1. Enter Archive for the name
1. Click Add
1. Click Permissions next to the scheme
1. Click Edit next to the Browse Projects permission
1. Select the Group option
1. Select the jira-administrators group (or whatever group you want to be able to see projects that have been archived)
1. Click Grant

## Change Archived Project Permission Scheme

1. Navigate to the project you wish to archive
1. Click Project Settings
1. Click Permissions in the left nav
1. Click Actions/Use a Different Scheme
1. Select the Archive scheme
1. Click Associate

Now only the members of the group you selected in the scheme will be able to see the project