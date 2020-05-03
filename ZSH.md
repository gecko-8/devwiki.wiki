# Troubleshooting
## "Ignore insecure directories and continue" Error on MacOS
Just add the following line to your .zshrc file:
```
ZSH_DISABLE_COMPFIX="true"
```
_Source: https://github.com/zsh-users/zsh-completions/issues/680_