[Up](https://github.com/gecko-8/devwiki/wiki/GIT)  

The following combines "git add .", "git commit -m", and "git push" commands into a single "git acp" command.

# Windows

1. Enter the following command in your console:
```
git config --global alias.acp '!f() { git add . && git commit -m \"$@\" && git push origin HEAD; }; f'
```

# Linux/Mac

1. Enter the following command in your console:
```
git config --global alias.acp '!f() { git add . && git commit -m "$@" && git push origin HEAD; }; f'
```

# Usage

```git acp "<comment>"```

