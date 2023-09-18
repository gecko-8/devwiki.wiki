[Up](https://github.com/gecko-8/devwiki/wiki/Postman)

Add the following to the Tests tab of the request:  
```
var jsonData = JSON.parse(responseBody);
pm.environment.set("<env variable name>", jsonData.<property to save>);
```