[Up](https://github.com/gecko-8/devwiki/wiki/Typescript)

## Cast Object as Type
Use the "as" operator. Example:
```
document.getElementById('name') as HTMLInputElement;
```

## Flag Method Return as Non-Nullable
Add an ! after it. Example:
```
document.getElementById('name')!; // Must return an element or fail
```
