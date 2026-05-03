# Error Handling

Cellox uses explicit, value-based error handling.  
There are no exceptions. Instead, fallible operations return values that you handle directly.

## Overview

Use these constructs:

- `throw` to produce an error result
- `catch` to recover with a fallback
- `try` to propagate errors to the caller
- `must` to require success (runtime failure on error)
- `iferror` to branch on success vs error
- `error` declarations to define named error sets

---

## Declaring Error Sets

Define named error variants with `error`.

~~~clx
error FileError { NotFound, PermissionDenied }
error MathError { DivByZero }
~~~

Use variants as `SetName.Variant`:

~~~clx
var e = FileError.NotFound;
printf("{}\n", e); // FileError.NotFound
~~~

---

## Throwing Errors

Use `throw` inside functions when an operation fails.

~~~clx
error MathError { DivByZero }

fun safeDivide(a, b) {
    if (b == 0) {
        throw MathError.DivByZero;
    }
    return a / b;
}
~~~

---

## Recovering with `catch`

Use `catch` to provide a fallback for errors.

~~~clx
var value = safeDivide(10, 0) catch -1;
printf("{}\n", value); // -1
~~~

On success, `catch` is ignored:

~~~clx
var value = safeDivide(10, 2) catch -1;
printf("{}\n", value); // 5
~~~

Chaining is also supported:

~~~clx
var value = read_file("a.txt") catch read_file("b.txt") catch "default";
printf("{}\n", value);
~~~

---

## Propagating with `try`

Use `try` to forward errors from the current function.

~~~clx
fun loadText(path) {
    var text = try read_file(path);
    return text;
}

var result = loadText("missing.txt") catch "fallback";
printf("{}\n", result);
~~~

---

## Requiring Success with `must`

Use `must` when failure should stop execution.

~~~clx
var value = must safeDivide(10, 2);
printf("{}\n", value);
~~~

If an error is produced, `must` reports an unhandled error at runtime.

---

## Branching with `iferror`

Use `iferror` when you need explicit success and error branches.

~~~clx
iferror read_file("missing.txt") |err| {
    printf("error: {}\n", err);
} else |content| {
    printf("content: {}\n", content);
}
~~~

---

## Stdlib Errors

The standard library also returns structured errors.

Built-in error sets include:

- `IoError`
- `StdlibError`

Example:

~~~clx
var text = read_file("missing.txt") catch "missing";
printf("{}\n", text);

iferror string_replace_at("ab", 5, "x") |err| {
    printf("{}\n", err == StdlibError.DomainError);
    printf("{}\n", err == StdlibError.TypeError);
} else |value| {
    printf("ok: {}\n", value);
}
~~~

---

## Practical Patterns

Default value pattern:

~~~clx
var config = read_file("./config.clx") catch "{}";
~~~

Propagate in helpers:

~~~clx
fun loadConfig() {
    var raw = try read_file("./config.clx");
    return raw;
}
~~~

Explicit branch handling:

~~~clx
iferror loadConfig() |err| {
    printf("failed: {}\n", err);
} else |cfg| {
    printf("loaded: {}\n", cfg);
}
~~~