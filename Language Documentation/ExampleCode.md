# Example Code
For all provided examples, assume the code is in a RegularNode which is connected in the following form: `InputNode -> RegularNode -> OutputNode`. Additional examples can be found in NodeScript's tests.

## Minimal Example
This example is the simplest functional node, simply sending any input directly to the output.
```
PRINT 0, input;
```

## Double Int
This example doubles the given integer and sends it to the output.
```
SET val, parse_int(input);
PRINT 0, to_string(2 * val);
```

## Longest String
This example takes in a comma-delimited list of two strings and sends the longest of them to the output.

```
SET arr, split(",", input);
IF length(arr[0]) > length(arr[1]);
    SET output, arr[0];
ELSE
    SET output, arr[1];
ENDIF;
PRINT 0, output;
```