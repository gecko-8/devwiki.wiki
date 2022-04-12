[Up](https://github.com/gecko-8/devwiki/wiki/Dotnet-Core)

# Error
```Unable to configure HTTPS endpoint. No server certificate was specified, and the default developer certificate could not be found```

# Solution

1. Open a terminal
1. Enter the command:  
    ```dotnet dev-certs https --clean```
1. Enter the command:  
    ```dotnet dev-certs https -t```
1. Restart Visual Studio