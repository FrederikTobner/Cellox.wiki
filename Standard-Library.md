# Standard Library

This page documents the Cellox standard library modules available under `stdlib/`.

Each module can be imported with `import { ... } from "stdlib/<module>.clx"`.

## Array

`stdlib/array.clx`

Exports:

- `arr_contains(a, v)`
- `arr_index_of(a, v)`
- `arr_sum(a)`
- `arr_min(a)`
- `arr_max(a)`
- `arr_avg(a)`
- `arr_count(a, v)`

Example:

```clx
import { arr_sum, arr_min, arr_max, arr_contains } from "stdlib/array.clx";

var values = {1, 2, 3, 4};
println(arr_sum(values));         // 10
println(arr_min(values));         // 1
println(arr_max(values));         // 4
println(arr_contains(values, 3)); // true
println(arr_contains(values, 5)); // false
```

## Collections

`stdlib/collections.clx`

Exports:

- `stack()`
- `queue()`
- `linked_list()`
- `set_like()`

Example:

```clx
import { stack, queue, linked_list, set_like } from "stdlib/collections.clx";

var s = stack().push(1).push(2);
println(s.peek()); // 2

var q = queue().enqueue("a").enqueue("b");
println(q.dequeue()); // a

var list = linked_list().push_back(5).push_back(6);
println(list.front()); // 5

var set = set_like().add(1).add(1).add(2);
println(set.has(2)); // true
```

## I/O

`stdlib/io.clx`

Exports:

- `println(text)`
- `print_separator(n)`
- `file_copy(src, dst)`
- `prompt(msg)`
- `read_number(msg)`

Example:

```clx
import { println, print_separator, file_copy, read_number } from "stdlib/io.clx";

println("Hello, Cellox!");
print_separator(5);

var ok = file_copy("input.txt", "output.txt");
println(ok ? "copied" : "copy failed");

var n = read_number("Enter number: ");
println(n);
```

## Math

`stdlib/math.clx`

Exports:

- `pi`
- `abs(x)`
- `min(a, b)`
- `max(a, b)`
- `clamp(x, lo, hi)`
- `floor(x)`
- `ceil(x)`
- `pow(x, n)`
- `hypot(a, b)`
- `deg_to_rad(deg)`
- `rad_to_deg(rad)`

Example:

```clx
import { abs, clamp, pow, pi, deg_to_rad } from "stdlib/math.clx";

println(abs(-3));         // 3
println(clamp(10, 0, 5)); // 5
println(pow(2, 4));       // 16
println(deg_to_rad(180)); // 3.14159...
println(pi);              // 3.14159...
```

## OS

`stdlib/os.clx`

Exports:

- `os_name()`
- `os_run_checked(cmd)`
- `os_benchmark(fn)`
- `sleep_ms(ms)`

Example:

```clx
import { os_name, os_benchmark, sleep_ms } from "stdlib/os.clx";

println(os_name());

var elapsed = os_benchmark(fun() {
    sleep_ms(100);
});
println(elapsed);
```

## String

`stdlib/string.clx`

Exports:

- `str_starts_with(s, p)`
- `str_ends_with(s, suf)`
- `str_repeat(s, n)`
- `str_pad_left(s, width, ch)`
- `str_pad_right(s, width, ch)`
- `str_reverse(s)`
- `str_contains(s, sub)`

Example:

```clx
import { str_repeat, str_reverse, str_contains } from "stdlib/string.clx";

println(str_repeat("ab", 3));      // ababab
println(str_reverse("hello"));     // olleh
println(str_contains("hello", "ll")); // true
```

## Views

`stdlib/view.clx`

Exports:

- `array_view(data)`

`ArrayView` methods:

- `size()`
- `map(fn)`
- `filter(predicate)`
- `reduce(fn, initial)`
- `take(count)`
- `drop(count)`
- `for_each(fn)`
- `to_array()`

Example:

```clx
import { array_view } from "stdlib/view.clx";

var view = array_view({1, 2, 3, 4})
    .filter(fun(x) { return x % 2 == 0; })
    .map(fun(x) { return x * x; });

println(view.to_array()); // {4, 16}
```


