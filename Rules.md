### Syntax

- All indents must be 2 spaces. 
- Curly braces are opened on the same line, like so:
```
accessible thing Jeffrey {
  accessible unrelenting rope Name = "Jeffrey";
}
```

### Accessibility modifiers

| Moth         | C#      |
|--------------|---------|
| accessible   | public  |
| inaccessible | private |

### Default types

| Moth    | C#     |
|---------|--------|
| bool    | bool   |
| rope    | string |
| int32   | int    |
| float32 | float  |
| grid    | N/A    |

### Default values

| Moth  | C#    |
|-------|-------|
| nix   | null  |
| true  | true  |
| false | false |

### Keywords

Some important keywords and their alternatives from C#. 

| Moth        | C#    |
|-------------|-------|
| void        | void  |
| unrelenting | const |
| whether     | if    |
| otherwise   | else  |
| relinquish  | return|
| wield       | import|
| fresh       | new   |
| attempt     | try   |
| thing       | class |
| every       | for   |
| whilst      | while |

### Creating an instance

Use the keyword `fresh`, like so:
```
var dog = fresh Dog();
```

### Creating matrices

```
accessible grid newMatrix = [
  12, 14, 16;
  13, 11, 15;
  16, 13, 20];
```