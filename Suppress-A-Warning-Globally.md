[Up](https://github.com/gecko-8/devwiki/wiki/Dotnet-Core)

# Visual Studio

1. Right-click on the project and select Properties
1. Open the Build tab
1. Select Errors and Warnings
1. In Suppress Specific Warnings add the warning id to the list (semi-colon separated)

# Any Other Editor

1. Open the .csproj file for the project
1. In the PropertyGroup for your configuration find the NoWarn property (add it if necessary)
1. Added the warning id to the list (semi-colon separated). For example:
    ```
    <NoWarn>1701;1702;1591</NoWarn>
    ```
