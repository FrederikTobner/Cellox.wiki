# Modules

Cellox modules let you split programs into files and share code with `export` and `import`.

## Exporting

Use `export` on top-level declarations.

~~~clx
// shared_math.clx
export var answer = 42;

export fun add(a, b) {
    return a + b;
}
~~~

---

## Importing for Side Effects / Globals

Import a module path directly:

~~~clx
import "./shared_math.clx";
printf("{}\n", answer); // 42
~~~

---

## Named Imports

Import only selected exports:

~~~clx
import { add } from "./shared_math.clx";
printf("{}\n", add(1, 2)); // 3
~~~

---

## Import-Once Behavior

A module is evaluated once per run, even if imported multiple times.

~~~clx
import "./shared_side_effect.clx";
import "./shared_side_effect.clx";
~~~

---

## Module Diagnostics

The module system reports clear diagnostics for common issues.

### Missing module

~~~clx
import "./does_not_exist.clx";
~~~

Typical message contains:
- `Could not resolve module`

### Unknown named export

~~~clx
import { missing } from "./shared_math.clx";
~~~

Typical message contains:
- `Unknown export`

### Duplicate export name

~~~clx
export var value = 1;
export var value = 2;
~~~

Typical message contains:
- `Invalid import or export declaration`

### Cyclic imports

~~~clx
// cycle_a.clx
import "./cycle_b.clx";

// cycle_b.clx
import "./cycle_a.clx";
~~~

Typical message contains:
- `Cyclic module import detected`

---

## Suggested Layout

~~~text
src/
  main.clx
  math/
    shared_math.clx
  io/
    file_utils.clx
~~~

---

## Modules + Error Handling Example

~~~clx
// io/file_utils.clx
export fun loadText(path) {
    var text = try read_file(path);
    return text;
}
~~~

~~~clx
// main.clx
import { loadText } from "./io/file_utils.clx";

iferror loadText("./missing.txt") |err| {
    printf("failed: {}\n", err);
} else |text| {
    printf("loaded: {}\n", text);
}
~~~