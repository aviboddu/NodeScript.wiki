# Native Functions
The following native functions are available.
- `length(obj)`: returns the length of a string or string array.
- `split(str, delim)`: splits `str` by `delim`, returning a string array.
- `join(str[], delim)`: joins the elements of `str[]` using `delim`, returning a string
- `index_of(stra, strb)`: returns the first index of `strb` in `stra`. Returns `-1` if not found.
- `slice(obj, inta, intb)`: returns the elements between `inta` (inclusive) to `intb` (exclusive). If `obj` is a string, returns a string. If `obj` is a string array, returns a string array.
- `element_at(obj, int)`: returns the element at index `int`. Returns a string.
- `to_string(obj)`: returns object converted into a sttring.
- `parse_int(str)`: attempts to parse `str` into an int. Returns the integer. Errors if unable to parse.
- `can_parse(str)`: returns a boolean indicating whether you can parse the string into an integer.
- `remove_at(str[], int)`: returns the string array without the element at index `int`.
- `trim(str)`: returns the string with whitespace trimmed