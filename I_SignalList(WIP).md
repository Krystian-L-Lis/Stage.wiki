# Description

The `I_SignalList` interface provides essential functionalities for managing a list of signal instances. It allows querying list properties, retrieving signals by position or unique tags, and includes methods for list management and debugging.

# Methods

## Cap
Returns the maximum capacity of the signal list.

**Definition**
```pascal
Cap : UDINT
```

**Example**
```pascal
// Declarations
signalList  : SignalList<5>;
iSignalList : I_SignalList;  // Signal list instance
maxCapacity : UDINT;        // Variable to store capacity

// Get the maximum list capacity
maxCapacity := signalList.Cap(); // Result is 5(excluding 0 index)
```

## Length
Returns the current number of signals in the list.

**Definition**
```pascal
Length : UDINT
```

**Example**
```pascal
// Declarations
iSignalList : I_SignalList; // Signal list instance
listLength : UDINT;         // Variable to store list length

// Get the number of items in the list
listLength := signalList.Length();
```

## GetByPos
Retrieves a signal by its position within the list.

**Definition**
```pascal
GetByPos : Results.Result
VAR_INPUT
    nPos : UDINT;             // Position of the signal in the list
    iSignal : I_Signal;       // Signal to retrieve at the specified position
END_VAR
```

**Example**
```pascal
// Declarations
signalList : I_SignalList;    // Signal list instance
signal : I_Signal;            // Signal instance to store the result
position : UDINT := 1;        // Position to retrieve from

// Retrieve signal by position
signalList.GetByPos(position, signal);
```

> **Note:** Returns `None` if `iSignal = 0`.

## GetByTag
Retrieves a signal by its unique `Tag` if owned by the collection. 

**Definition**
```pascal
GetByTag : Results.Result
VAR_INPUT
    iTag : Tags.I_Tag;        // Tag to search within the collection
    iSignal : I_Signal;       // Signal retrieved by Tag
    nPos : UDINT;             // Position of the signal in the list
END_VAR
```

**Example**
```pascal
// Declarations
signalList : I_SignalList;    // Signal list instance
signalTag : Tags.I_Tag;       // Tag to search
signal : I_Signal;            // Signal instance to store the result
position : UDINT;             // Variable to store position

// Retrieve signal by Tag
signalList.GetByTag(signalTag, signal, position);
```

> **Note:** This method has O(1) complexity when searching by Tag. If the collection does not own the specified `Tag`, it returns `None`.

## GetExtender
Provides an extender for the signal list, offering additional functionalities.

**Definition**
```pascal
GetExtender : SignalListExtender
```

**Example**
```pascal
// Declarations
signalList : I_SignalList;        // Signal list instance
extender : SignalListExtender;    // Extender instance

// Get extender for additional functionalities
extender := signalList.GetExtender();
```

## IsReleased
Checks if the signal list has been released.

**Definition**
```pascal
IsReleased : BOOL
```

**Example**
```pascal
// Declarations
signalList : I_SignalList;  // Signal list instance
isReleased : BOOL;          // Variable to store release status

// Check if list is released
isReleased := signalList.IsReleased();
```

## Release
Releases the signal list, making it available for an extender.

**Definition**
```pascal
Release : SignalListExtender
```

**Example**
```pascal
// Declarations
signalList : I_SignalList;    // Signal list instance
extender : SignalListExtender;  // Extender to handle the released list

// Release the signal list
extender := signalList.Release();
```