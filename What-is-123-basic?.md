123 basic is a basic compiler that compiles GLBasic code into HTML5 + JavaScript code. This output can be executed in every HTML5 ready browser on different devices (tablets, laptops, desktops, smartphones, ...).

The compiler itself is very advanced and is theoretically able to compile ever GLBasic code into valid HTML5 + JavaScript code. For example: 123 basic is self hosting: That means the compiler can compile itself into HTML5 + JavaScript.

# Architecture
The compiler architecture of 123 basic is very simple:
 1. Lexer/Tokenizer: Splits the source code into small "tokens" 
 1. Preprocessor: Parses all the preprocessor commands (with "?" prefix)
 1. Analyser: Searches for all variables/functions and types
 1. Parser: Transforms the tokens into an abstract syntax tree(AST), checks for errors
 1. Generator: Generates the code for the target language out of the AST
 1. Target: Does all the target specific stuff (converting sound, include standard library,... )

Every pass is divided into several (little) sub passes. The compiler itself is a compile on demand parser, which means, it just compiles functions that are really used within the source code.

# Features
123 basic supports every GLBasic language feature:
* Flow control (IF, SELECT, WHILE, FOR, FOREACH, REPEAT, BREAK, CONTINUE, GOTO, ...)
* Exceptions (TRY - CATCH)
* Variables (GLOBAL, LOCAL, STATIC, CONSTANT)
* Multi dimensional data types
* Pointer/References (ALIAS, BYREF)
* Simple OOP (TYPE)
* Functions (FUNCTION, SUB)
* Function pointer (PROTOTYPE)
* Callback function (CALLBACK)
* Data blocks (DATA)


123 basic can be easily extended to support other targets and/or output languages. An experimental C# compiler is already built.
