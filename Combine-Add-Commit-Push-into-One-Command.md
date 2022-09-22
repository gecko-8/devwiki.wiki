[Up](https://github.com/gecko-8/devwiki/wiki/GIT)  

# Windows

1. Enter the following command in your console to create a "git acp '<comment>'" command.
```
git config --global alias.acp '!f() { git add . && git commit -m \"$@\" && git push origin HEAD; }; f'
```

# Linux/Mac

1. Enter the following command in your console to create a "git acp '<comment>'" command.
```
git config --global alias.acp '!f() { git add . && git commit -m "$@" && git push origin HEAD; }; f'
```
