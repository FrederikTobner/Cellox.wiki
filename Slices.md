A slice is a subset of an already existing array or string.
Slices are created by using the range operator.
```
var array = {1, 2, 3, 4, 5};
printf("{}\n", array[1 .. 3]);
```
The values stored in slice can be altered without affecting the original array.