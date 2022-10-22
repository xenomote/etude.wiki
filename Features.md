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
- arrays may optionally have a fixed size, which is a feature of its type
- sets are a homogeneous type collection of values, with no implied ordering, accessible only through membership checks
- language keywords to obtain the length of an array or the number of elements in a set
- language keywords to apply a sort function based on element values, to turn a set into an array, or to reorder an array
- operators for concatenation, union, intersection, difference, merge, etc where appropriate 

# No Global State

- only functions and constants are accessible at global scope
- standard library designed so that kernel functionality is accessed statelessly
- copy on write paging used where necessary to provide immutable access to hardware resources

# Separate Files

- error handling, logging and documentation concerns are handled in separate files to source code
- shares some common aspects of the language, but uses specific syntax where necessary
- compiler/editor support which cross-references these as appropriate
- compiler has a method of checking for dependencies on the source file and requires an update

# Error Handling

- checked and enforced statically by the compiler, errors cannot be ignored
- keywords for different error handling strategies
- termination policy is permitted but only from the main function
- retry policies can specify number of attempts, timeouts, conditions
- adjustment policy can modify a value in scope at the point of error
- different strategies may annotate the signature of the function
- error handling gets access to the values in scope at the point of execution

# Logging

- arbitrary log messages at specific points of execution

# Documentation

- checked and enforced by the compiler
- can be placed as inline references on any language structure or grouping
- can call arbitrary tools to retrieve specific text
- generates warnings when documentation is updated, shows diff, requires review
- can be used to splice text into the source file

# Structural Typing

- types have "simplification" rules which allow a more complex or specific type to simplify into a less specific one
- a value of type A can be used anywhere a value of type B is expected as long as A simplifies to B
- an `int` type simplifies to any `int` or `num` type whose range is entirely contained within its own
- a `num` type simplifies to any `num` type whose range is entirely contained within its own
- an array of type A simplifies to any set of type A, or to any set or array of type B where A simplifies to B
- a struct type simplifies to any other struct type containing the same or fewer fields where there is no ambiguity, regardless of name
- a struct type containing any number of A values simplifies to a set of A containing those values

# Automatic Type Inference

# Automatic Concurrency and Asynchronicity

# Statement Grouping

- a sequence of adjacent statements is a group structure
- group structures are separated from other group structures by blank lines
- may consist of a linear sequence of data dependent statements (array)
- may consist of a group of data independent statements which reference a cohesive set of variables (set)
- groups may also be nested in larger groups based on cohesion, although this is implied through variable usage
- full grouping structure can be displayed by the compiler to show semantic interpretation
- used to guide concurrency and asynchronicity, although may also be restructured to serve it

# Automatic Code Rearrangement

- static analysis to optimise cohesion within functions, files and packages
- reorganisation of function flows in order to create sensible groupings and orderings
- aggressive detection and automatic replacement of repeated structure
- aggressive decomposition of complex functionality into subfunctions

# Mini Executables

- unified system for directly calling functions from the command line
- automatic generation of usage, help, etc
- automatic conversion from common command line formats, e.x. pipe, file, string literal
- file for defining default arguments, config options, argument for overriding configs