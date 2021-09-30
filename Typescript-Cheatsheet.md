[Up](https://github.com/gecko-8/devwiki/wiki/Typescript)

# Casting

## Cast Object as Type
Use the "as" operator. Example:
```
document.getElementById('name') as HTMLInputElement;
```

# Methods

## Flag Return as Non-Nullable
Add an ! after it. Example:
```
document.getElementById('name')!; // Must return an element or fail
```

# Types

## Array

### Single Type
Example:
```
let test: string[];
```

### Multi-type
Example:
```
let test: string|number|boolean[];
