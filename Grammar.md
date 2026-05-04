program -> declaration* EOF ;

declaration -> importDecl | exportDecl | classDecl | errorDecl | funDecl | varDecl | statement ;

classDecl -> "class" IDENTIFIER ( ":" IDENTIFIER )? "{" function* "}" ;

errorDecl -> "error" IDENTIFIER "{" ( IDENTIFIER ( "," IDENTIFIER )* )? "}" ;

funDecl -> "fun" function ;

varDecl -> "var" IDENTIFIER ( "=" expression )? ";" ;

statement -> exprStmt | forStmt | ifStmt | printStmt | returnStmt | whileStmt | doWhileStmt | breakStmt | continueStmt | iferrorStmt | throwStmt | block ;

exprStmt -> expression ";" ;

forStmt -> "for" "(" ( varDecl | exprStmt | ";" ) expression? ";" expression? ")" statement ;

ifStmt -> "if" "(" expression ")" statement ( "else" statement )? ;

printStmt -> "print" expression ";" ;

returnStmt -> "return" expression? ";" ;

whileStmt -> "while" "(" expression ")" statement ;

doWhileStmt -> "do" statement "while" "(" expression ")" ";" ;

breakStmt -> "break" ";" ;

continueStmt -> "continue" ";" ;

iferrorStmt -> "iferror" expression "|" IDENTIFIER "|" block "else" "|" IDENTIFIER "|" block ;

throwStmt -> "throw" expression ";" ;

block -> "{" declaration* "}" ;

expression -> assignment ;

assignment -> ( call "." )? IDENTIFIER ("=" | "+=" | "-=" | "*=" | "/=" | "%=" | "**=") assignment | logic_or ;

logic_or -> logic_and ( "or" logic_and )* ;

logic_and -> error_catch ( "and" error_catch )* ;

error_catch -> equality ( "catch" equality )* ;

equality -> comparison ( ( "!=" | "==" ) comparison )* ;

comparison -> term ( ( ">" | ">=" | "<" | "<=" ) term )* ;

term -> factor ( ( "-" | "+" ) factor )* ;

factor -> unary ( ( "/" | "*" | "%" | "**" ) unary )* ;

unary -> ( "!" | "-" | "try" | "must" ) unary | call ;

call -> primary ( "(" arguments? ")" | "." IDENTIFIER | "[" expression ( ".." expression )? "]" )* ;

primary -> "true" | "false" | "null" | "this" | NUMBER | STRING | IDENTIFIER | "(" expression ")" | "super" "." IDENTIFIER | "{" ( expression ( "," expression )* )? "}" ;

function -> IDENTIFIER "(" parameters? ")" block ;

parameters -> IDENTIFIER ( "," IDENTIFIER )* ;

arguments -> expression ( "," expression )* ;

importDecl -> "import" STRING ";" | "import" "{" importList "}" "from" STRING ";" ;

importList -> IDENTIFIER ( "," IDENTIFIER )* ;

exportDecl -> "export" "var" IDENTIFIER ( "=" expression )? ";" | "export" "fun" function | "export" "class" IDENTIFIER ( ":" IDENTIFIER )? "{" function* "}" ;

NUMBER -> DIGIT+ ( "." DIGIT+ )? ;

STRING -> "\"" <any char except "\"">* "\"" ;

IDENTIFIER -> ALPHA ( ALPHA | DIGIT )* ;

ALPHA -> "a" ... "z" | "A" ... "Z" | "_" ;

DIGIT -> "0" ... "9" ;
