Note: Uses this package - [DotNetEnv](https://github.com/tonerdo/dotnet-env)

1. Add the DotNetEnv package from Nuget.
1. Open your Program.cs file.
1. Add a ConfigureAppConfiguration call to your WebHost.CreateDefaultBuilder(args) call in CreateWebHostBuilder.
    ```
    ConfigureAppConfiguration((hostingContext, config) =>
    {
        DotNetEnv.Env.Load("../../.env");
    }).
    ```
    Note: The file path should be relative to the location of your Program.cs file.  
    Note: It's important to do it this way say that Code-First Migrations work.