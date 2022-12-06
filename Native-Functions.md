# I/O
### append_to_file
Appends the content of the second argument to the file located at the path specified with the first argument
```
append_to_file("D:/docs/test.txt", "Hello File!");
```
### read_file<br/>
Reads the content of a file and stores it in a cellox string<br/>
```
var file = read_file("D:/docs/test.txt");
```
###  read_line<br/>
Reads the next line of characters from the standard input stream<br/>
```
var input = read_line();
```
###  print<br/>
Prints the value to the standard output<br/>
```
print(5);
```
###  println<br/>
Prints the value to the standard output and adds a linebreak<br/>
```
println("Hi!");
```
### write_to_file
Writes the content of the second argument to the file located at the path specified with the first argument
```
write_to_file("D:/docs/test.txt", "Hello File!");
```
# Miscellaneous
###  exit <br/>
Terminates the process immidiatly and returns the specified exit code<br/>
```
exit(64);
```
###  random <br/>
Returns a random number<br/>
```
var number = random();
```
### strlen <br/>
Returns the length of a string
```
var length = strlen("Cellox");
```
### system <br/>
Envokes a system call
```
system("pwd");
```
# System Info
###  on_linux<br/>
Returns true if the interpreter is executed under linux<br/>
```
if(on_linux()) // doing something
```
###  on_macOS<br/>
Returns true if the interpreter is executed under macOS<br/>
```
if(on_macOS()) // doing something
```
###  on_windows<br/>
Returns true if the interpreter is executed under windows<br/>
```
if(on_windows()) // doing something
```
# Time
###  clock <br/>
Returns the amount of seconds that have passed since the program execution has started<br/>
```
var expiredTime = clock();
```
# Threads
### wait
Suspends the current thread for the specified number of seconds<br/>
```
wait(5);
```