## Nodes
- Input nodes will continuously attempt to send the next line. It has only one output.
- Regular nodes can take in one string at a time, process it and send it to a set number of outputs. Each node can store a single string in `mem`. `mem` is the only variable which will persist between executions.
- Combiner nodes can merge multiple inputs into one output. It offers no options to choose which string goes through first, picking whatever comes first.
- Output nodes will consume the lines sent to it, storing it in a string.

## Syntax
Every line contains a single statement. All statements will start with a relevant command for the operation and end with a semicolon. Each line will be of the form `COMMAND <0 or more expressions separated by commas>;` Comments start with `//` and continue until the end of the line.

### Commands
The following commands are available.
- SET: Sets a variable to a certain value. Variables do not need to be declared. Syntax: `SET <variable_name>, <expression>`
- PRINT: Sends a string to a specific output node, denoted by an index. Syntax: `PRINT <output_idx>, <expression>`
- RETURN: Ends the current execution. Syntax: `RETURN`
- IF: Executes the following code if the given expression is true. Syntax `IF <expression>`
- ELSE: Executes the following code if the previous if statement was false. Syntax `ELSE`
- ENDIF: Marks the end of the IF clause. Either ends the IF code section or the ELSE code section. Only one is needed per IF/ELSE statement. Syntax `ENDIF`
- NOP: Does nothing. Helpful for synchronizing the timing of multiple nodes. Syntax `NOP`

Notably, there are no loop commands. Looping can only be achieved using multiple nodes.

## Variables and Types
All variables are global in scope. `input` will contain the string which is sent to the the node. `mem` can store a string which persists between executions. All other variables do not persist. Variables are set using the `SET` command. They do not need to be declared.

There are 4 types of data in NodeScript: strings, integers, booleans and string arrays. All variables are dynamically typed, with the exception of `input` and `mem`, which can only be strings. Notably, there is no `null` type.

## Arithmetic and Boolean Operators
The following arithmetic operators are available: `+`,`-`,`*`,`/`. These are all binary operators which operate on integers. `-` can also act as a unary negation operator.

The following boolean operators are available: `and`, `or`. These are binary operators which operate on booleans. Not that they do not short-circuit. `!` is a unary not operator.

The following string operators are available: `+`. This is the concatenation operator. `[<idx>]` is the index operator. `[<start>, <end>]` is the slice operator.

The following string[] operators are available: `+`. This is the concatenation operator. `[<idx>]` is the index operator. `[<start>, <end>]` is the slice operator.

The following comparison operators are available: `==`, `!=`, `>`, `>=`, `<`, `<=`.

String values are denoted using double quotes `"<string_content>"`. Integer values are denoted with `(-)<digits>`. Boolean values are denoted using `true` or `false`.

## Native Functions
Several native functions are available for things like string manipulation, data conversion and parsing. All functions are [pure](https://en.wikipedia.org/wiki/Pure_function), meaning they have no side effects. A full list can be found [here](./NativeFunctions.md).