### Syntax

- All indents must be 4 spaces. 
- References to classes must begin with a hashtag (`#`). 
- Names of definitions come before their type. 
- Casing is camelCase for privates and PascalCase for publics. Reserved names and foreign definitions are the only exception. 
- Function definitions are written as `func doSomething(paramName #paramType) #returnType`. 
- Curly braces are opened on the same line. 
- An asterix (`*`) at the end of a type reference marks it as a pointer to a value of that type. This is also used for unsafe arrays and strings. 

An example: 
```
public class Cat {
    private name #char*;

    public func GetName() #char* {
        return name;
    }
}
```

### Accessibility modifiers

| Moth         | C#              |
|--------------|-----------------|
| public       | public          |
| private      | private         |


### Default Types

| Moth    | C#           |
|---------|--------------|
| bool    | bool         |
| char    | char         |
| str\*1  | string       |
| u16/i16 | ushort/short |
| u32/i32 | uint/int     |
| u64/i64 | ulong/long   |
| f16     | half         |
| f32     | float        |
| f64     | double       |

\*1 is not supported yet. 

### Default Values

| Moth  | C#    |
|-------|-------|
| null  | null  |
| true  | true  |
| false | false |

### Keywords

Some important keywords and their closest alternatives from C#. 

| Moth        | C#    |
|-------------|-------|
| static      | static|
| if          | if    |
| else        | else  |
| return      | return|
| with        | using |
| N\A\*2      | new   |
| class       | class |
| every       | for   |
| while       | while |
| local\*3    | var   |

\*2 uses a reserved static method, `init`, instead. 
\*3 must be placed before all local variable declarations, regardless of whether the type is inferred or not. 

### Operators

| Moth  | C#  |
|-------|-----|
| ==    | ==  |
| !=    | !=  |
| >=    | >=  |
| <=    | <=  |
| >     | >   |
| <     | <   |
| =     | =   |
| ?=    | N\A |
| +     | +   |
| -     | -   |
| *     | *   |
| /     | /   |
| %     | %   |
| ^     | N\A |
| +=    | +=  |
| -=    | -=  |
| \*=   | N\A |
| /=    | N\A |
| %=    | N\A |
| ^=    | N\A |
| ++    | ++  |
| --    | --  |
| and   | &   |
| or    | \|  |

It should be noted that increment (`++`) and decrement (`--`) markers must be placed before the variable reference in Moth, whereas in C# they are placed after. 

### Creating an instance

Use the reserved static `init`, like so:
```
local dog #Dog = #Dog.init();
```
It should be noted that by default `init` doesn't exist on a class. It must first be defined, like so:
```
public class Dog {

    public static func init() #Dog {
        return self;
    }
}
```
In `init` methods, `self` is declared invisibly at the start of the method. The most basic constructor is shown above, simply returning `self`. The following is an example of assigning a field in the constructor:
```
private func main() #i32 {
    local dog #Dog = #Dog.init("Jeffrey");
    WriteLine(dog.Name);
    return 0;
}

public class Dog {
    public Name #char*;

    public static init(name #char*) #Dog {
        self.Name = name;
        return self;
    }
}
```
If you ran this, the output would be `Jeffrey`. 

### Getting User Input

The standard libs come with a very handy `Input` method, just like in Python. You can use it like so:
```
local input #char* = Input("What is for dinner today? ");
```
The `Input` method will print the string you give it and then read the user's input until they press `ENTER`. A string representing the user's input is then returned. 

### Array Access

Simply do `array[index]` where `index` is an integer. 

### Inline `if`s

Inline `if`s are done like so: `if condition then trueValue else falseValue`. An example:
```
local str #char* = Input("Enter a number: ");
local value #char = if str[0] != '\n' then str[0] else null;
```