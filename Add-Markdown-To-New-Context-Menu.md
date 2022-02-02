[Up](https://github.com/gecko-8/devwiki/wiki/Windows)

1. Save the following as "markdown.reg" file
```
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\.md]
@="markdown"

[HKEY_CLASSES_ROOT\.md\ShellNew]
"NullFile"=""

[HKEY_CLASSES_ROOT\markdown]
@="Blank Markdown File"
```
1. Execute the file

[Source](https://gist.github.com/alexdevero/a079e3fc24adf759a26b4b5318921dc4)