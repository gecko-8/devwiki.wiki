[Up](https://github.com/gecko-8/devwiki/wiki/XUnit)

```
//Act
var exception = await Record.ExceptionAsync(() => callYourMethod());

//Assert
Assert.Null(exception);
```