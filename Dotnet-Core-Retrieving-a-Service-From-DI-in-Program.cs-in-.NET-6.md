[Up](https://github.com/gecko-8/devwiki/wiki/Dotnet-Core)  

1. Register your service with DI normally
2. Retrieve it when needed
```
var myService = app.Services.GetRequiredService<IMyService>();
```