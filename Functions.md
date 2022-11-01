A function call expression looks in cellox the same as it does in C.

```
foo(1);
```

Function definitions in cellox use the fun keyword and can return different types by the same function. A practical example wourld be a function that returns a number, or a boolean.

```
fun foo(number)
{
    if(a >= 0) return false;
    return number ** 0.5; // Returns the square root the number
}
```

Function declerations are statements, which gives you the ability to declare a local function inside another function.