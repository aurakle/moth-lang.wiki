### Default types

| Squyrm   | C#     |
|---------|--------|
| bool    | bool   |
| nix     | null   |
| thing   | object |
| str     | string |
| int32   | int    |
| float32 | float  |
| true    | true   |
| false   | false  |

### Creating an instance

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