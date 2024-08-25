# Usage Guide
The NodeScript package's API is accessed through the `Script` object. Each `Script` instance represents a single program.

## Construction
The Script object is initialized with an empty list of nodes. Different types of nodes can be added using the `Add` methods. These methods return ids which can be used to reference the relevant node.

Regular Nodes require a string containing all the code. Input nodes require a string containing all the input data. This data can be changed after creation using `UpdateData` method.

Nodes can be connected using the `ConnectNodes` method.

## Compilation
The entire script is compiled using the CompileNodes method, which returns a boolean indicating success. This compilation is not done automatically and should be called approrpiately before execution.

## Execution
The entire script can be executed in its entirety using the `Run` method. The script can also be executed line-by-line using the `StepLine` method. After execution, the nodes can be reset using the `Reset` method.

## Error Handling and Debugging
Any errors with the Script itself will throw an exception. For errors in the code, two error handler delegates are provided for both compilation errors and runtime errors. All errors will halt execution/compilation.

The current line of a given node can be seen using the `GetLine` method. The current output can be seen using the `GetOutput` method.