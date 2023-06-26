### Syntax

- All indents must be 2 spaces. 
- Curly braces are opened on the same line, like so:
```
accessible thing Jeffrey {
  accessible unrelenting rope Name = "Jeffrey";
}
```

### Accessibility modifiers

| Squyrm       | C#      |
|--------------|---------|
| accessible   | public  |
| inaccessible | private |

### Default types

| Squyrm  | C#     |
|---------|--------|
| bool    | bool   |
| thing   | object |
| rope    | string |
| int32   | int    |
| float32 | float  |

### Default values

| Squyrm| C#    |
|-------|-------|
| nix   | null  |
| true  | true  |
| false | false |

### Keywords

Some important keywords and their alternatives from C#. 

| Squyrm       | C#    |
|-------------|-------|
| void        | void  |
| unrelenting | const |
| whether     | if    |
| otherwise   | else  |
|             |       |
|             |       |
|             |       |
|             |       |
|             |       |
|             |       |

### Creating an instance

Use the keyword `fresh`, like so:
```
var dog = fresh Dog();
```

### Creating matrices

```
var newMatrix = fresh matrix[
  12, 14, 16;
  13, 11, 15;
  16, 13, 20];
```