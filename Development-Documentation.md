The NodeScript folder contains all required code for the library. NodeScript is compiled in the following steps:

1. [Tokenization](./Tokenization): This converts the raw texts into a series of tokens, like `LEFT_PAREN` or `COMMA`. While more tokens are a single character, this section is also responsible for tokenizing literals and identifiers as well as skipping past comments and whitespace.
2. [Parsing](./Parsing): This parses the stream of symbols into Operations, which represent the various operations one can do, such as printing or setting. The operations take on a tree structure, containing the relevant expressions which may themselves contain more expressions.
3. [Optimization](./Optimizing): This performs some basic optimizations to simplify the AST, such as constant propogation and type inference
4. [Validation](./Validating): This step validates a few basic things about the program, to help catch bugs earlier. Specifically, it validates the IF/ENDIF statements (making sure they match) as well as ensuring any native functions which are called actually exist. Finally, it uses the type inference from the Optimization step to ensure no illegal operations are called (such as multiplying two strings). This next step ONLY errors if it is known *for sure* that the operation is illegal.
5. [Compiling](./Compiling): This step converts the stream of operations into raw bytecode, for rapid execution. This step is also responsible for setting up the jump statements as well as creating the constants table. Finally, it uses the type information from the optimization step to elimate unnecessary type checks during runtime.
6. [Execution](./Executing): The node actually executes the code, using a stack and hash table for storage during the execution.

## Native Functions
Native Functions are all defined with a particular delegate in [NativeFuncs.cs](https://github.com/aviboddu/NodeScript/blob/master/NodeScript/NativeFuncs/NativeFunc.cs). So long as the function signature is correct, all one has to do is create a new static method in the NativeFuncs class and it will be added to the language.

Additionally, Type Inferred Native Functions are defined in [NativeFuncsKnownType.cs](https://github.com/aviboddu/NodeScript/blob/master/NodeScript/NativeFuncs/NativeFuncsKnownType.cs). These must be prefixed with the types of the parameters, separated by underscores. These functions can assume the types entering them.

## Error Handling
Compilation errors and runtime errors separated into different handlers. One can pass delegates of the appropriate type in order to handle the errors. All errors halt the program/compilation.

## References
Many of the techniques used in the code base were learnt from the textbook [Crafting Interpreters](https://craftinginterpreters.com/)