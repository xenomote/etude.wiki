# Arbitrary Byte Width Numbers

- there are two numeric types families `int` for integers and `num` for floating point numbers
- suffixed with a 8-multiple bit width, i.e. `int8`, `num32` etc
- optionally prefixed with a `u` to specify unsigned
- alternatively specified with min-max value range i.e `int[6:10]` which enforces range constraints (no `u` prefix permitted)
- backed by the most appropriate hardware type, software arithmetic used where necessary
- language keywords to obtain the max and min value of a type as a constant
- overflows, underflows, truncation, etc are all statically checked or require explicit error handling otherwise
- `bit` is the type for boolean operations, backed by the most appropriate hardware type, may be coalesced with other `bit`s

# Structs, Arrays and Sets

- structs are an inhomogeneous type collection of values, with no implied ordering, accessible by name
- arrays are a homogeneous type collection of values, with implied ordering, accessible by index
- sets are a homogeneous type collection of values, with no implied ordering, accessible only through membership checks
- language keywords to obtain the length of an array or the number of elements in a set
- language keywords to apply a sort function based on element values, to turn a set into an array, or to reorder an array
- operators for concatenation, union, intersection, difference, merge, etc where appropriate 

# No Global State

- only functions and constants are accessible at global scope
- standard library designed so that kernel functionality is accessed statelessly
- copy on write paging used where necessary to provide immutable resource access

# Separate Files

- error handling, logging and documentation concerns are handled in separate files to source code
- shares some common aspects of the language, but uses specific syntax where necessary
- compiler/editor support which cross-references these as appropriate

# Error Handling

# Logging

# Documentation

# Structural Typing

# Automatic Type Inference

# Automatic Concurrency and Asynchronicity

# Statement Grouping

# Automatic Code Rearrangement

# Mini Executables