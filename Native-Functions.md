# I/O
###  readLine<br/>
Reads the next line of characters from the standard input stream<br/>
```
var input = readLine();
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
###  getUserName <br/>
Returns the userName of the user that is executing the cellox program<br/>
```
var input = getUserName();
```
###  on_windows<br/>
Returns true if the interpreter is executed under windows<br/>
```
if(on_windows()) // doing something
```
###  on_linux<br/>
Returns true if the interpreter is executed under linux<br/>
```
if(on_linux()) // doing something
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