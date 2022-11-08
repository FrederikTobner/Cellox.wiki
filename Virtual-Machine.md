The virtual machine that is used to execute all cellox programs is stackbased and can host up to 16384 values.
## Instruction set
The virtual machine of cellox currently supports 41 different bytecode instructions.
<table>
<thead>
<tr>
<th>Instruction</th>
<th>Description</th>
</tr>
</thead>

<tr>
<td>ADD</td>
<td>Pops the two most upper values from the stack adds them and pushes the result onto the stack</td>
</tr>

<tr>
<td>CALL</td>
<td>Defines the arguments for the next function invocation</td>
</tr>

<tr>
<td>CLASS</td>
<td>Defines a new class</td>
</tr>

<tr>
<td>CLOSURE</td>
<td>Defines a new closure for a function that is about to be called</td>
</tr>

<tr>
<td>CLOSE_UPVALUE</td>
<td>Closes all upvalus of the closure of the current function</td>
</tr>

<tr>
<td>CONSTANT</td>
<td>Defines a constant</td>
</tr>

<tr>
<td>DEFINE_GLOBAL</td>
<td>Defines a global variable</td>
</tr>

<tr>
<td>DIVIDE</td>
<td>Pops the two most upper values from the stack, divides the first with the second value and pushes the result on the stack</td>
</tr>

<tr>
<td>EQUAL</td>
<td>Determines whether two the values on top of the are equal and  pushes the result on the stack</td>
</tr>

<tr>
<td>EXPONENT</td>
<td>Pops the two most upper values from the stack, raises the first with the second value and pushes the result on the stack</td>
</tr>

<tr>
<td>FALSE</td>
<td>Pushes the boolean value false on the stack</td>
</tr>

<tr>
<td>GET_GLOBAL</td>
<td>Gets the value of a global variable  and stores it on the stack</td>
</tr>

<tr>
<td>GET_INDEX_OF</td>
<td>Gets the value of a single character in a string at the specified index. Pushes the result on the stack</td>
</tr>

<tr>
<td>GET_LOCAL</td>
<td>Gets the value of a local variable and stores it on the stack</td>
</tr>

<tr>
<td>GET_PROPERTY</td>
<td>Gets the value of the property of a Cellox object and stores it on the stack</td>
</tr>

<tr>
<td>GET_SUPER</td>
<td>Gets the parent class of a value and stores it on the stack</td>
</tr>

<tr>
<td>GET_UPVALUE</td>
<td>Gets a upvalue that is captured by the closure of the function that is currently on top of the call stack and stores it on the stack</td>
</tr>

<tr>
<td>GREATER</td>
<td>Pops the two most upper values from the stack, and pushes the value true on the stack if the first number is greater than the second number</td>
</tr>

<tr>
<td>INHERIT</td>
<td>Adds aclass as the parent to a class declaration</td>
</tr>

<tr>
<td>INVOKE</td>
<td>Invokes a function</td>
</tr>

<tr>
<td>JUMP</td>
<td>Jumps from the current position to another position in the code, determined by a certain offset - used at the beginning of a loop, conditional statements</td>
</tr>

<tr>
<td>JUMP_IF_FALSE</td>
<td>Jumps if the value on top of the stack is falsy, determined by a certain offset</td>
</tr>

<tr>
<td>LESS</td>
<td>Pops the two most upper values from the stack, and pushes the value true on the stack if the first number is less than the second number</td>
</tr>

<tr>
<td>LOOP</td>
<td>Jumps from the current position to another position in the code, determined by a certain offset - used at the end of a loop</td>
</tr>

<tr>
<td>METHOD</td>
<td>Calls a Method</td>
</tr>

<tr>
<td>MODULO</td>
<td>Pops the two most upper values from the stack, divides the first with the second value and pushes the remainder of the division onto the stack</td>
</tr>

<tr>
<td>MULTIPLY</td>
<td>Pops the two most upper values from the stack adds them and pushes the result onto the stack</td>
</tr>

<tr>
<td>NEGATE</td>
<td>Negates the value on top of the stack</td>
</tr>

<tr>
<td>NOT</td>
<td>Converts the value on top of the stack from a truthy value to a falsy value and vice versa</td>
</tr>

<tr>
<td>NULL</td>
<td>Pushes a null value on the stack</td>
</tr>

<tr>
<td>PRINT</td>
<td>Pops the value from the top of the stack and writes it to the standard output</td>
</tr>

<tr>
<td>POP</td>
<td>Pops a value from the stack</td>
</tr>

<tr>
<td>RETURN</td>
<td>Returns the value that is stored on the top of the stack</td>
</tr>

<tr>
<td>SET_GLOBAL</td>
<td>Sets the value of a global variable</td>
</tr>

<tr>
<td>SET_INDEX_OF</td>
<td>Copies the value of a string and alters a single character at the specified index. Pushes the result on the stack</td>
</tr>


<tr>
<td>SET_LOCAL</td>
<td>Sets the value of a local variable</td>
</tr>


<tr>
<td>SET_PROPERTY</td>
<td>Sets the value of a property</td>
</tr>

<tr>
<td>SET_UPVALUE</td>
<td>Sets an upvalue that is captured by the current closure</td>
</tr>

<tr>
<td>SUBTRACT</td>
<td>Pops the two most upper values from the stack, subtracts the second value from the first value and pushes the result onto the stack</td>
</tr>

<tr>
<td>SUPER_INVOKE</td>
<td>Invokes a method of the parent class</td>
</tr>

<tr>
<td>TRUE</td>
<td>Pushes the boolean value true on the stack</td>
</tr>


</table>