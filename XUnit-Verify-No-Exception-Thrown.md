[Up](https://github.com/gecko-8/devwiki/wiki/XUnit)

```
//Act
var exception = Record.Exception(() => callYourMethod());

//Assert
Assert.Null(exception);
```