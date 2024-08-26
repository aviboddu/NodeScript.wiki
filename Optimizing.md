Right now, the only AST-level optimization technique we use is *Constant Propogation*. This is a technique where with pre-compute constant expressions during compilation so we don't have to keep computing them during runtime. For example, an expression like `x+2*3` will be collapsed into `x*6`. We do this using a Visitor.

## The Visitor pattern
The visitor pattern is essentially a way to 'fake' functional programming in an object oriented context. See [here](https://craftinginterpreters.com/representing-code.html#the-visitor-pattern) for more details. Right now, this visitor pattern allows us to traverse our expression tree in post-order, the same way we expect to execute expressions.

## Constant Propogation
The process is relatively simple. For each expression, we first attempt to collapse all its sub-expressions. Then, if all sub-expressions are literals, that means we can execute this expression during compilation. We then execute this expression and convert it into a literal.

Once this is complete, we move on to [Validation](./Validating).