There are 4 things we do when validating. First, we validate IF statements. Then we validate expressions. Then, we infer types. Finally, we validate those types.

## If Validation
This validation is quite simple. All we do is check to make sure every IF statement has a corresponding ENDIF statement. This is done in a single pass by going through the operations with a single integer `ifEndif`. This integer is the number of If statements minus the number of end if statements. If this number, while going through the operations, ever becomes negative, that means we've tried to end more if statments than exist! If at the end, the number is greater than 0, that means we have an IF statement without a corresponding ENDIF statement. This validation helps us compile if statements with more confidence later on.

## Expression Validation
Currently, all expression validation does is check function names. We simply ensure that every function being called actually exists.

## Type Inference
Since our language is relatively simple, lacking user-defined functions or loops, type inference can be quite strong. The inferred types of each expression is specifically the most specific type we *know* that expression to be. So, if an expression might be a string or an integer, we give that expression a type of object.

### Variables
We maintain a dictionary of all variables and their current types. Any time we encounter a SET expression, we update this dictionary with the new variable and the type of the expression. Without control flow, this is all we have to do. However, we might encounter a program like this:
```
IF length(input) > 1
    SET variable, 0
ELSE
    SET variable, "s"
ENDIF
```

In this case, our variable might be a different type depending on which branch we went down. In situations like this, we can't infer the type and simply say that the variable is of type object. In order to achieve this, whenever we reach an ENDIF statement, we merge the dictionary for the IF branch and the dictionary for the ELSE branch. Note that we need to do this merge even if there is no else branch. Consider this example.
```
SET variable, "s"
IF length(input) > 1
    SET variable, 0
ENDIF
```
In this case we still need to merge appropriately even though there is no ELSE branch.

### Expression Inference
We use another visitor for the expression inference system. This visitor will first infer the types of the expression's subexpression, and then attempt to infer the type of the expression. Sometimes, the expression's type is independant of the sub-expressions. For example, we know that a multiply expression will produce an integer value without having to check the sub-expressions. However, an addition expression might produce a string, int or string[] depending on its sub-expressions.

## Type Validation
Our type validation system will specifically check for cases where is knows the types of an expression or operation are wrong. If a sub-expression is of type object for example, then the type validation system wouldn't know for sure that an expression is wrong, meaning we need runtime checks. It's important to allow these types of expressions because our type inference system isn't perfect - it's possible that the user is sure that the expression is correct for reasons our type inference system cannot identify. Consider this example:
```
SET variable, "str"
IF length(variable) == 3
    SET variable, 3
ENDIF
SET must_be_int, variable * 4
```
Our type inference system won't catch that this IF statement will always be true, so it doesn't realize that the multiplication operation is actually always valid.

Therefore, we only return an error if we know that a variable is of an incorrect type. For example, a multiplication expression with a subexpression that we know is a string.

Once we've validated our AST, we can move on to [Compiling](./Compiling).