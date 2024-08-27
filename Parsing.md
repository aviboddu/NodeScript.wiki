Our Parser is responsible for converting our Tokens into an array of Operations. Each Operation represents one line of code.

## General Syntax
When parsing, it is important to understand the general syntax of our langauge. Each line of code should begin with a command, such as `SET` or `PRINT`. Each command is followed by 0 or more expressions which are separated by commas. Finally, the line ends with a semicolon.

We have 7 basic types of expressions.
- Binary Expressions: These are expressions like `a+1`, with one operator and two sub-expressions.
- Unary Expressions: These are expressions like `!b`, with one operator and one sub-expression.
- Call Expressions: These are expressions like `length(c)`, with one function identifier and 0 or more arguments.
- Index Expressions: These are expressions like `d[e]`, with one variable identifier and 1-2 indices.
- Grouping Expressions: These are expressions like `(f)`, with one sub-expression.
- Literal Expressions: These are expressions like `"g"`, with a simple literal value.
- Variable Expressions: These are expressions like `h`, with a simple variable name.

Different operators have different levels of *precedence*. This is an expanded version of BODMAS from school! Consider the following expression: `1+2*3`. We can calculate this to be `1+(2*3) = 1+6 = 7` because multiplication (`*`) has a higher precedence than addition. In other words, operators with the *lowest* precedence are done *last*.

We'll follow a fairly straight-forward precedence scheme. At the highest precedence are primary expressions, which include literals and variables. Grouping expressions are included in this to, since we normally expect expressions inside brackets to be processed first.

One level down are call and index expressions. It feels natural to write something like `-length(s)`, after all.

Next are unary expressions, such as `-` and `!`. This allows us to write things like `-2 + 2` and have it interpreted as `(-2) + 2 = 0` instead of `-(2+2) = -4`.

Moving on are multiplication and division. This is following standard BODMAS convention (remember that multiplication and division technically have the same precedence!).

As expected, we do addition and subtraction next.

Next are comparison operators, like `>` or `<=`. It feels natural to write things like `2+3<4+3` and have it interpreted as `(2+3)<(4+3)` after all.

After this we have equality operators, specifically `==` and `!=`.

All we have left are the `AND` operator, which is higher precedence than the `OR` operator.

## The Operation class
The operation class contains an operation (which, for convenience is a `TokenType` enum) along with a list of 0 or more expressions.

## The Expression class
The expression class(es) form an [*Abstract Syntax Tree*](https://en.wikipedia.org/wiki/Abstract_syntax_tree). This means that each expression is either a leaf (variable or literal), or contains one or more sub-expressions. When evaluating expressions, we typically evaluate the children first, and use those values to evaluate the expression itself. In other words, we perform post-order traversal over the tree. For example, the expression `3*4 + -2` will form the following syntax tree: 

![Example AST](./example-ast.png)

## Parsing
Now we can finally get to the actual parsing. The operation parsing is relatively simple. All we do is check which command is at the beginning of the line. Depending on the command, we attempt to read the expected number of expressions, finally expecting a semicolon at the end.

The expression parsing is where things get interesting. Since we expect to go through expressions using post-order traversal, this means that an expression will be processed after its children. Remember how lowest precedence operators should be processed last? This means that we should start with our lowest precedence operators, each child being higher precedence. This leads to an algorithm where we first try to match OR expressions. Each OR expression tries to match AND expressions as its sub-expressions. Each AND expression tries to match Equality expressions as its sub-expressions. And so on. This recursive method of parsing gives us the correct syntax tree for each line.

Once we're done with this, we move on to [Optimizing](./Optimizing)