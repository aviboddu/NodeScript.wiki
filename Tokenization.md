Tokenization is performed line-by-line in one pass. Our `Tokenizer` class will take in the source code and produce a jagged array of `Token` objects. Each subarray contains the tokens for a single line.

## The Token Class
The token class contains 3 public fields: the `type`, `Lexeme` and the `literal`. The type is a `TokenType` enum, which simply denotes the type of the token, such as `LEFT_BRACKET` or `STRING`. The Lexeme is a span of characters for the relevant token, whereas the object is an optional field which contains the parsed data relevant for a token. For example, a number token would have the type `TokenType.NUMBER`, with a Lexeme pointing "123" and an integer object with value 123.

## Tokenization
The tokenization procedure is relatively simple. We have two indices, `start` and `current`. `start` will always point to the start of the token we are going to read. `current` will point to the character we're currently processing. To scan each token, we first skip any whitespace (skipping comments as well), and then process characters one-by-one, adding a token once we have enough characters to form one.

We pass these tokens into the [Parser](./Parsing) for the next step.

## Example
Consider the following code.
```
// This is a comment
12, "string"
```

We will create a tokenizer with this code, intializing `start` and `current` to 0. We then start scanning tokens.

First, we skip the comment in the first line. Then, we notice that the next character is a digit, so we keep reading until we run out of digits. This allows us to create a NUMBER token with a Lexeme of "12" and literal of 12. 

We then see that the next character is a comma, so we immediately create a COMMA token with a Lexeme of "," and a null literal. After skipping a space, we notice some double quotes. So, we keep reading until we find more double quotes, creating a STRING token with a Lexeme of "string" and a literal of string. Note that the Lexeme will include the double quotes, but the literal does not.