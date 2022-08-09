The virtual machine that is used to execute all cellox programs is stackbased
# Instruction set
* **ADD** - Pops the two most upper values from the stack adds them and pushes the result onto the stack
* **CALL** - Defines the arguments for the next function invocation
* **CLASS** - Defines a new class
* **CLOSURE** - Defines a new closure for a function that is about to be called
* **CLOSE_UPVALUE** - closes all upvalus of the closure of the current function
* **CONSTANT** - Defines a constant
* **DEFINE_GLOBAL** - Defines a global variable
* **DIVIDE** -  Pops the two most upper values from the stack, divides the first with the second value and pushes the result on the stack
* **EQUAL** - Determines whether two the values on top of the are equal and  pushes the result on the stack
* **EXPONENT** - Pops the two most upper values from the stack, raises the first with the second value and pushes the result on the stack
* **FALSE** - Pushes the boolean value false on the stack
* **GET_GLOBAL** - Gets the value of a global variable  and stores it on the stack
* **GET_LOCAL** - Gets the value of a local variable and stores it on the stack
* **GET_PROPERTY** - Gets the value of the property of a Cellox object and stores it on the stack
* **GET_SUPER** - Gets the parent class of a value and stores it on the stack
* **GET_UPVALUE** - Gets a upvalue that is captured by the closure of the function that is currently on top of the call stack and stores it on the stack
* **GREATER** - Pops the two most upper values from the stack, and pushes the value true on the stack if the first number is greater than the second number
* **INHERIT** - Adds aclass as the parent to a class declaration
* **INVOKE** - Invokes a function
* **JUMP** - Jumps from the current position to another position in the code, determined by a certain offset - used at the beginning of a loop, conditional statements
* **JUMP_IF_FALSE** - Jumps if the value on top of the stack is false, determined by a certain offset
* **LESS** - Pops the two most upper values from the stack, and pushes the value true on the stack if the first number is less than the second number
* **LOOP** - Jumps from the current position to another position in the code, determined by a certain offset - used at the end of a loop
* **METHOD** - Calls a Method
* **MODULO** - Pops the two most upper values from the stack, divides the first with the second value and pushes the remainder of the division onto the stack
* **MULTIPLY** - Pops the two most upper values from the stack adds them and pushes the result onto the stack
* **NEGATE** - Negates the value on top of the stack
* **NOT** - Converts the value on top of the stack from a truthy value to a falsy value and vice versa
* **NULL** - Pushes a null value on the stack
* **PRINT** - Pops the value from the top of the stack and writes it to the standard output
* **POP** - Pops a value from the stack
* **RETURN** - Returns the value that is stored on the top of the stack
* **SET_LOCAL** - Sets the value of a local variable
* **SET_GLOBAL** - Sets the value of a global variable
* **SET_PROPERTY** - Sets the value of a lproperty
* **SET_UPVALUE** - Sets an upvalue that is captured by the current closure
* **SUBTRACT** - Pops the two most upper values from the stack, subtracts the second value from the first value and pushes the result onto the stack
* **SUPER_INVOKE** - Invokes a method of the parent class
* **TRUE** - Pushes the boolean value true on the stack