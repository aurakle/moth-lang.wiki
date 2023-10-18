### Syntax

- All indents must be 4 spaces. 
- Curly braces are opened on the same line, like so:
```
public class Cat {
    public Name #str;
}
```

### Accessibility modifiers

| Moth         | C#              |
|--------------|-----------------|
| static       | public + static |
| public       | public          |
| private      | private         |


### Default types

| Moth    | C#     |
|---------|--------|
| bool    | bool   |
| str     | string |
| i32     | int    |
| f32     | float  |
| matrix  | N/A    |

### Default values

| Moth  | C#    |
|-------|-------|
| null  | null  |
| true  | true  |
| false | false |

### Keywords

Some important keywords and their alternatives from C#. 

| Moth        | C#    |
|-------------|-------|
| void        | void  |
| if          | if    |
| else        | else  |
| return      | return|
| use         | using |
| N\A         | new   |
| class       | class |
| every       | for   |
| while       | while |
| local       | var   |

### Creating an instance

Use the reserved static `init`, like so:
```
local newDog #Dog = #Dog.init();
```

### Creating matrices

```
local matrix #matrix = [
  12, 14, 16;
  13, 11, 15;
  16, 13, 20];
```