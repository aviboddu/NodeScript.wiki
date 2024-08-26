In theory, we could have stopped in the previous step. Many interpreters will simply walk through expression trees and execute them, without converting them into bytecode. However, in order to maximize performance, we convert our array of operations into a linear array of bytes. We also provide an array of constants for the program to refer to. We first generate the bytecode, then patch the jumps.

## The Bytecode
Our byte code consists of specific OpCodes. Each OpCode may have multiple bytes following it which serve as arguments for the specific operation. Our regular node acts as the interpreter, so given a specific OpCode, it knows exactly how many more bytes to read and what to do with the information.

## The Constants
The constants are simply an array of objects, which can be referenced in the bytecode. In theory, we could have these objects inside the bytecode itself, but this is rather wasteful and complex, so we move them to a different array which the bytecode provides indices to.

## Bytecode generation
When generating bytecode, note that we need to perform post-order traversal again. In order to compute an expression, we must first know the value of the sub-expressions. Therefore, we create another visitor to do so. When generating the bytecode, we have alternate opcodes which allow us to bypass type checking. This is used in cases where we known the types of the subexpressions are correct.

Since we also want to be able to execute line-by-line, we include a LINE_END instruction at the end of each line, allowing us to stop there.

## Jump Patching
When we first create the IF and Else statements, we have to instruct the interpreter to jump to particular offsets based on the boolean expression. However, when generating the bytecode, we don't yet know how long the IF or ELSE instructions will be, so we have to find them afterwards and set the offsets accordingly.

Now that we have generated the bytecode, we can now [execute](./Executing) this whenever required.