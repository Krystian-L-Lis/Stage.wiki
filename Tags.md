# Getting Started with the Tags Library

Managing and identifying multiple objects within collections can be challenging. These objects may serve different purposes and have various utilities but still implement the same interface (e.g., `I_ObjectType`), allowing them to be stored in the same collection. When we need to extract or interact with a particular object from this collection, we require an effective identification mechanism.

### Common Identification Methods and Their Limitations

#### Numerical IDs

One approach is to assign numerical IDs to each object:

```structured-text
VAR
    objectList : ARRAY [1..10] OF I_ObjectType;
END_VAR

// Access object with ID 3
selectedObject := objectList[3];
```

While you can use constants to make the IDs more meaningful:

```structured-text
VAR CONSTANT
    MOTOR_ID : INT := 1;
    PUMP_ID  : INT := 2;
END_VAR

// Use constants for clarity
selectedObject := objectList[MOTOR_ID];
```

Numerical IDs, even when using constants, may not convey sufficient context about the object, making the code less understandable. Maintaining a large list of constant values can become cumbersome, especially in extensive systems with many components. Every addition or removal of an object requires updating the constants and ensuring consistency throughout the codebase. Finally, it's easy to use the wrong ID by mistake, leading to bugs that are hard to trace.

#### Unique Names or Strings

Another method is to assign unique names or strings to each object:

```structured-text
VAR
    objectNames : ARRAY [1..10] OF STRING;
END_VAR

// Search for an object by name
FOR i := 1 TO 10 DO
    IF objectNames[i] = 'Motor1' THEN
        selectedObject := objectList[i];
        EXIT;
    END_IF
END_FOR
```

While using unique strings can improve readability, this approach has its own drawbacks, such as string comparisons being slower than numerical comparisons, affecting system performance, and the approach being prone to typos.

### Introducing Tags as an Improved Solution

Tags provide an alternative that overcomes the limitations of numerical IDs and strings. They offer similar capabilities but with several enhancements:

- **Uniqueness:** Each tag is inherently unique due to the way memory addressing works.
- **Meaningful Identification:** Tags carry the object's context through their modified instance paths.
- **Performance Efficiency:** Cached tags enable faster lookups and comparisons.

#### How Tags Work

The core of the `Tag` type is its modified string path provided by the `{attribute 'instance-path'}` compiler attribute. This path represents the location of the tag in the program hierarchy. The `Tag` instance removes from the path the solution and PLC project segments and the tag name itself, so what's left is the parent path. An example path may look like this: `MAIN.tank.pump`, whereas the unmodified version may look like this: `Solution.PlcProj.MAIN.tank.pump._tag`. This approach helps with lookups when we know the name or partial name of an object and want to check if it's present within the collection. It also strips away any unnecessary information.

> **Note:** In the upcoming version of the Tags library (WIP), the path is further modified by removing any `]` and replacing `[` with a dot. The current version of the path looks like this: `MAIN.tank[1].pump`, whereas the new version will look like this: `MAIN.tank.1.pump`. This change has been made to simplify wildcard code.

When we know the name or partial name of an object, tags make it easier to check if it's present within a collection:

```structured-text
VAR
    cmp    : TagCmp;
    tag    : Tag;
END_VAR

cmp.Set(tag)
   .MatchPrtId('Motor');

IF cmp.IsTrue() THEN
    // Tag matches 'Motor'
ELSIF cmp.IsFalse() THEN
    // Tag does not match 'Motor'
ELSE
    // An error occurred during comparison
END_IF
```

> **Note:** In the upcoming version of the Tags library (WIP), the methods `IsOk()`, `Default()`, and `IsErr()` are replaced with `IsTrue()`, `IsFalse()`, and `IsErr()`, and `MatchId()` functionality is replaced with `MatchPrtId()` functionality. This change provides a clearer distinction between a successful comparison (`IsTrue()`), an unsuccessful comparison (`IsFalse()`), and an error condition (`IsErr()`), such as incorrect arguments provided to `TagCmp`.

#### Caching for Performance

Tags have a `Cache` property that allows storing a `UDINT` value, such as an index in an array. When a tag is "owned" by a collection, this cache enables quick access to the associated object.

**Example:**

```structured-text
VAR
    signals : Broadcast.SignalList;
    iSignal : Broadcast.I_Signal;
END_VAR

// During initialization
signals.Push(motor.StartSignal);

// Later access using cached index
IF Results.IsOk(signals.GetByTag(motor.StartSignal.Tag, iSignal => iSignal)) THEN
    // Do something with iSignal
END_IF

// Or alternatively, using the cached index directly
IF Results.IsOk(signals.GetByPos(motor.StartSignal.Tag.Cache, iSignal => iSignal)) THEN
    // Do something with iSignal
END_IF
```

By caching the index within the tag, you avoid the need to search through the collection each time, improving performance, especially in large systems.

## Core Concepts

### The `I_Tag` Interface

At the heart of the Tags library is the `I_Tag` interface, which defines the basic structure and behavior of a tag.

**Key Properties and Methods:**

- `GetId()`: Returns the unique identifier of the tag, typically representing the location where the tag is declared, like `MAIN.motor`.
- `Option`: An additional string for storing context or metadata, such as `running` or `error`.
- Other internal properties like `Cache` and `Owner` are used for efficient management but can usually be ignored in everyday use.

### The `Tag` Function Block

The `Tag` function block implements the `I_Tag` interface and is what you'll use to create tags for your components.

**Example:**

```structured-text
VAR
    motorTag : Tags.Tag;
END_VAR

// Set the Option to add context
motorTag.Option := 'running';
```

In this example, `motorTag` could represent `MAIN.motor`, and with the `Option` set to `'running'`, it provides more detailed information.

### Using `A_Tag` for Clean Initialization

The Stage library emphasizes configuring as much as possible within the declaration code block to keep the implementation code focused on business logic. The `A_Tag` function block helps you associate a `Tag` with its `I_Tag` interface directly in the declaration block, keeping your code clean and organized.

**Equivalent Code Without `A_Tag`:**

```structured-text
VAR
    iTag : Tags.I_Tag;
    Tag  : Tags.Tag;
END_VAR

// Associate the Tag with its interface
iTag := Tag;
```

**Using `A_Tag` for Simplification:**

```structured-text
VAR
    Tag     : Tags.Tag;
    A_iTag  : Tags.A_Tag(Tag, iTag);
END_VAR
```

In this example, `A_Tag` takes care of associating the `Tag` with its `I_Tag` interface `iTag` within the declaration block.

### Uniqueness of Tags

Because each tag is unique, you can confidently compare them knowing that only identical instances will match.

**Example:**

```structured-text
FUNCTION_BLOCK Motor IMPLEMENTS Tags.I_Tagged
VAR
    _tag           : Tags.Tag;
    A_tagInterface : Tags.A_Tag(_tag, Tag); // Associates _tag with Tag interface
END_VAR

PROPERTY Tag : Tags.I_Tag
GET
    Tag := _tag;
END_PROPERTY
```

```structured-text
VAR
    motor1 : Motor;
    motor2 : Motor;
    tagCmp : Tags.TagCmp;
END_VAR

IF tagCmp.Set(motor1.Tag).Match(motor2.Tag).IsTrue() THEN
    // This will never be true since motor1 and motor2 have unique tags
END_IF
```

Even though both `motor1` and `motor2` are instances of `Motor`, their tags are unique, so the comparison will not match unless they reference the same instance.

### The `TagCmp` Function Block

`TagCmp` allows you to compare tags using method chaining, making your code more readable and expressive.

**Key Methods:**

- `Set(tag)`: Initializes the comparison with a base tag.
- `Match(otherTag)`: Checks if the base tag matches another tag.
- `MatchId(id)`: Checks if the base tag's ID matches an absolute ID.  
  > **Note:** In the next version replaced by `MatchPrtId()`.
- `MatchPrtId(id)`: Checks if the base tag's ID matches some relative ID.  
  > **Note:** In the next version, this method is removed.
- `MatchWcdId(id)`: Checks if the base tag's ID matches a relative ID with wildcards.  
  > **Note:** Introduced in the next version.
- Logical Operations (Method Chaining):
  - `AndIf(condition)`: Combines conditions with logical AND.
  - `OrIf(condition)`: Combines conditions with logical OR.
  - `XorIf(condition)`: Combines conditions with logical XOR.
- Result Methods:
  - `IsOk()`: Returns `TRUE` if the comparison is successful.
  - `Default()`: Returns `TRUE` if the comparison is not successful.
  - `IsErr()`: Returns `TRUE` if there was an error during comparison (e.g., incorrect arguments).
  - `IsTrue()`: Returns `TRUE` if the comparison is successful.  
    > **Note:** Introduced in the next version. Replaces `IsOk()`.
  - `IsFalse()`: Returns `TRUE` if the comparison is not successful.  
    > **Note:** Introduced in the next version. Replaces `Default()`.

**Behavior of `TagCmp`:**

- Once you call `IsTrue()`, `IsFalse()`, or `IsErr()`, the result is fixed until you call `Set()` again to start a new comparison. This function block is intended to work as a more advanced `CASE` statement.

**Example:**

```structured-text
VAR
    cmp     : Tags.TagCmp;
    tag1    : Tags.Tag; // Declared in MAIN.motor
    A_tag1  : Tags.A_Tag(tag1, iTag1); // Associates tag1 with its interface

    tag2    : Tags.Tag; // Declared in MAIN.pump
    A_tag2  : Tags.A_Tag(tag2, iTag2); // Associates tag2 with its interface
END_VAR

// Initialize tags with options
tag1.Option := 'running';
tag2.Option := 'stopped';

// Compare tags
IF cmp.Set(iTag1)
      .MatchId('MAIN.motor')
      .AndIf(tag1.Option = 'running')
      .IsTrue() THEN
    // Do something if tag1 represents a running motor
END_IF

// Reset cmp for a new comparison
IF cmp.Set(iTag2)
      .MatchId('MAIN.pump')
      .OrIf(tag2.Option = 'running')
      .IsTrue() THEN
    // Do something if tag2 is a pump or is running
END_IF

IF cmp.IsFalse() THEN
    // No match found
END_IF
```

***Example:***

This example showcases how Stage.Results, Tags, and Stage.Broadcast functionalities come nicely together.

```
WHILE IsOk(safety.ShareSignals().GetByPos(i.Next(), iSignal => iSignal)) DO
    cmp.Set(iSignal.Tag);
    IF cmp.MatchPrtId('StateStart').IsOk() THEN
        iSignal.Pair(machine.GetOnSafetyChange());
        EXIT;
    END_IF
END_WHILE
```

## Advanced Example: Managing Service States with Tags

Let's explore a practical example that demonstrates how tags can simplify managing service states.

### Scenario

You have a service that can be in one of several states:

- **IsAvailable**
- **IsConnecting**
- **IsConnected**
- **IsDisconnected**

### Defining a State Structure with Tags

First, create a structure that holds all possible state tags. With this, we can add more states later if we want, without introducing additional interfaces or properties.

```structured-text
TYPE State :
STRUCT
    iIsAvailable    : Tags.I_Tag;
    iIsConnecting   : Tags.I_Tag;
    iIsConnected    : Tags.I_Tag;
    iIsDisconnected : Tags.I_Tag;
END_STRUCT
END_TYPE
```

### Inside the Service Scope

Within your service function block:

```structured-text
FUNCTION_BLOCK Service
VAR
    _state : State;

    // Define tags for each state
    IsAvailable      : Tags.Tag;
    A_IsAvailable    : Tags.A_Tag(IsAvailable, _state.iIsAvailable);

    IsConnecting     : Tags.Tag;
    A_IsConnecting   : Tags.A_Tag(IsConnecting, _state.iIsConnecting);

    IsConnected      : Tags.Tag;
    A_IsConnected    : Tags.A_Tag(IsConnected, _state.iIsConnected);

    IsDisconnected   : Tags.Tag;
    A_IsDisconnected : Tags.A_Tag(IsDisconnected, _state.iIsDisconnected);

    iCurrentState    : Tags.I_Tag;
END_VAR

// Property to access the state structure
PROPERTY State : REFERENCE TO State
GET
    State REF= _state;
END_PROPERTY

// Method to change the state
METHOD ChangeState
VAR_INPUT
    newState : Tags.I_Tag;
END_VAR
    iCurrentState := newState;
END_METHOD
```

### Outside the Service Scope

In your main program or another function block:

```structured-text
VAR
    service : Service;
    cmp     : Tags.TagCmp;
END_VAR

// Check the current state and change to a new state
IF cmp.Set(service.iCurrentState).Match(service.State.iIsAvailable).IsTrue() THEN
    service.ChangeState(service.State.iIsConnecting);
END_IF
```