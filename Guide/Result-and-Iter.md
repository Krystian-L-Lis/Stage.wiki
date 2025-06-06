# Overview

## `Result`

Why? What's the point? Wouldn't it be more efficient to use a simple `BOOL` as a result, or even an `INT`? Why introduce another type—an alias, no less—that has exactly the same functionality as `INT`, doesn't enforce any type safety, and allows any `INT` variable to be assigned to it? Come on, it's not like we're working in Rust, where pattern matching so nice.

```rust
fn main() {
    let input_1: &str = "1";
    let input_2: &str = "1000";
    let input_3: &str = "123";

    if let Ok(val) = input_1.parse::<i8>() {
        println!("Parsed: {}", val);
    }

    if let Err(err) = input_2.parse::<i8>() {
        println!("Error: {:?}", err);
    }

    match input_3.parse::<i8>() {
        Ok(val) => println!("Parsed: {}", val),
        Err(err) => println!("Error: {:?}", err),
    }
}
```

The point of `Result`, although limited, is to provide a lightweight system for communicating what caused a function to fail. It introduces some indirection, but this is limited to a few functions and `INT` values. It also helps visually—or conceptually—distinguish when a method or function fails or succeeds. For example:

```structured-text
// Assuming the function returns Result
IF IsOk(FailableFunction()) THEN
    // Success
END_IF

IF IsErr(FailableFunction()) THEN
    // Failure
END_IF

CASE FailableFunction() THEN
    Ok:
        // Handle success
    None:
        // Handle absence of value
    Error:
        // Handle general error
    Err.Ovf:
        // Handle overflow error
    Err.Itf0:
        // Handle some specific error
    ELSE
        // Handle unexpected case
END_IF
```

This is easier to understand and maintain compared to the following:

```structured-text
// Assuming the function returns BOOL
IF FailableFunction() THEN
    // Success ? Fail ? Neither ?
END_IF
```

The difference should now be clear. Hopefully, this can be built into Structured Text by default in a more advanced Rust-like format.

Another question is: why not use an `Enum`? The answer is straightforward: `Enum`s cannot be extended. The idea here is that the framework provides a few basic error variants, but users can define their own error variants depending on their needs.
## `Iter`

`Iter` is another seemingly pointless construct. Why not use a `UDINT` value directly? The reason is that `Iter` is syntactic sugar. It simplifies the code and makes it easier to understand what's happening during iteration. By using `Iter`, managing iterations requires less mental effort from the programmer. 

For example, declaring `i : Iter(1)` and then using 

```
WHILE IsOk(GetEntity(i.Next())) DO

END_WHILE
``` 

reduces the cognitive load compared to manually incrementing a counter. And let’s be honest, it looks cleaner:

```structured-text
WHILE IsOk(GetEntity(i)) DO
    i := i + 1;
END_WHILE
```

In short, these constructs aim to make code more readable, even if they seem unnecessary at first glance.

# Core Elements

## `Result`

An alias over `INT` value. The idea is that any value larger than `0` means success or partial success, any value smaller than `0` means failure, and `0` itself means neither. This framework provides basic error values: `Ok := 1`, `Error := -1`, and `None := 0`. Slightly more advanced values are provided through the `Err` namespace:

```structured-text
    Itf0            : Result := -2; // Null Interface 
    Str0            : Result := -3; // Empty String
    ItfEq           : Result := -4; // Interfaces are equal
    NoMatch         : Result := -5; // No match
    Ptr0            : Result := -6; // Null Pointer
    InvRef          : Result := -7; // Invalid reference
    Ovf             : Result := -8; // Overflow/Out of bounds
    Udf             : Result := -9; // Undefined
    Idx             : Result := -10; // Index error
    TcLib           : Result := -11; // Error caused by TwinCAT libraries
    InfLoop         : Result := -12; // Potential infinity loop
    IncArg          : Result := -13; // Incorrect input argument
    Init            : Result := -14; // Initialization error
    NotFound	    : Result := -15; // Item not found
    InvItf          : Result := -16; // Invalid interface
    End             : Result := -17; // End of collection
```

## `ResultToStr`

Provides a way to convert `Result` values provided by the framework to `String`.

## Result Functions

Multiple result functions are available. They take a `Result` value and return `BOOL` if the result matches what they check for.

These functions are:

- `IsOk` - Check for success values.
- `IsErr` - Check for failure values.
- `IsFail` - Check for not Ok values.
- `IsNone` - Check for `None` value.
- `IsSome` - Check for either success or failure.
- `IsEnd` - Checks for end of collection errors

The result functions take `Result` as input and optionally output the same result for further processing.

```structured-text
IF IsErr(Failable(), nOut => nResult) THEN
    DebugStr(ResultToStr(nResult));
END_IF
```

> **Note:** `None`  should be used for outcomes that are not covered by the programmer.
## Case statement

To carry the result value into the `CASE` statement, use the following syntax:

```structured-text
CASE (nResult := Failable()) OF
    // Variants
END_CASE
```

# `Iter`

`Iter` is a wrapper around a `UDINT` value used for iterating over collections. It is typically initialized with a starting value, such as `i : Iter(1)`, since all collections in the **Stage** use 1-based indexing.

## Methods

`Iter` provides the following methods:

- **`Next`**: Increments the iterator's value and returns it.
    > **Note**: The first call to `Next` does not increment the value.
- **`Prev`**: Decrements the iterator's value and returns it.
    > **Note**: The first call to `Prev` does not decrement the value.
- **`Peek`**: Retrieves the next value without incrementing the iterator.
- **`PeekBack`**: Retrieves the previous value without decrementing the iterator.
- **`Set`**: Sets the iterator to a specified value and resets the internal "first" flag.
- **`Get`**: Returns the current value of the iterator.

# Summary

- `Result` - Alias for `INT` to indicate success (`>0`), failure (`<0`), or neutral (`0`).
- `ResultToStr` - Converts `Result` values to strings.
- `IsOk` - Checks for success values in `Result`.
- `IsErr` - Checks for failure values in `Result`.
- `IsEnd` -  Checks for not `Err.End` values in `Result`.
- `IsFail` -  Checks for not `Ok` values in `Result`.
- `IsNone` -  Checks for neutral (`None`) values in `Result`.
- `IsSome` - Checks for non-neutral (`Ok` or `Err`) values in `Result`.
- `Iter` - Wrapper over `UDINT` for 1-based iteration with methods (`Next`, `Prev`, `Peek`, etc.).

---

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Debug">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Runtime">Next &gt;</a>
</p>