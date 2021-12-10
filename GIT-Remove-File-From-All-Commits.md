[Up](https://github.com/gecko-8/devwiki/wiki/GIT)

```git filter-branch -f --index-filter 'git rm --cached --ignore-unmatch <path to file to remove>' HEAD```

NOTE: An example of a file path would be "./.aws/credentials"