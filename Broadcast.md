# Getting Started

This library implements the **subscriber-publisher design pattern**, enabling one part of a program (the publisher) to notify another part (the subscriber) when an event occurs. The core principle here is a **separation of concerns**: by decoupling components, the publisher can emit events without needing to know specifics about who or what is receiving them. This setup is particularly useful in modular applications where different parts of the program respond to events independently.

> **Note**: For more on auxiliary libraries such as `Tags`, `Utils`, and `Results`, refer to the [Stage documentation](https://github.com/Krystian-L-Lis/Stage/wiki).

> **Warning**: The code examples provided are intended to illustrate typical use cases for this library. They focus on demonstrating concepts and usage patterns and may not be syntactically perfect or complete.

## Purpose and Use Cases

In a typical automation environment, you might need to:
+ **React to sensor data** by notifying a control system when certain thresholds are met.
+ **Trigger actions in response to machine states**, such as alerting a monitoring system when a machine enters a fault state.
+ **Manage distributed communication** where multiple function blocks can subscribe to specific events, enhancing scalability and modularity.

## Internal Implementation

In PLC programming, **dynamic memory allocation** is generally avoided due to its impact on timing predictability and potential for introducing errors in real-time systems. Instead, this library uses **pre-allocated resources** to ensure stable and predictable memory usage. Users can adjust the library’s resource parameters to fit their application needs.

The library keeps track of **Signal-Receiver pairings** through a globally managed array, with each entry representing a paired connection between a Signal and its Receiver(s). The array has a fixed size set by `Param.nChannelSize`, with a default capacity of 100 pairs. If pairings exceed this limit, the library will register a `DebugMsg` (see the `Debug` library for more on message handling).

> **Note**: For instructions on modifying library parameters, refer to [Beckhoff Infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_plc_intro/3470837515.html&id=).

## Core Elements

The Broadcast Library is built around three core elements: `Signal`, `Receiver`, and the `I_Call` interface.

### `Signal` as the Publisher

The `Signal` function block acts as the publisher, responsible for broadcasting events to any paired `Receiver` instances:

- **Pairing Mechanism**: The `Pair` method establishes a connection between the `Signal` and a `Receiver`. A single signal can pair with multiple receivers, creating a one-to-many relationship where each receiver is notified whenever the signal emits an event.
- **Tagging for Contextual Information**: Each `Signal` has an associated tag, which can be passed along with the event to provide context to receivers. The tag’s `Option` property can be updated dynamically, adding a level of customization to emitted signals.
- **Emission Methods**: Signals support two methods for broadcasting events:
  - **`Emit`**: Sends a notification to all paired receivers, broadcasting an event across the system. By default, `Emit` uses the signal's internal tag, but users can specify an alternative tag as an input parameter if needed.
  - **`EmitTo`**: Targets a specific receiver, enabling selective communication without requiring prior pairing. This allows a signal to communicate directly with a specific receiver, bypassing the standard broadcast channel.

**Example**:
```structured-text
StateChanged           : Signal;
OnStateChangedSuccess  : Receiver(fbOnSuccess);
OnStateChangedFailed   : Receiver(fbOnFailed);
customTag              : Tags.Tag;

StateChanged.Pair(OnStateChangedSuccess);               // Pair receiver with the signal
StateChanged.Pair(OnStateChangedFailed);

StateChanged.Emit();                                    // Notify all paired receivers with internal tag
StateChanged.Emit(customTag);                           // Notify all paired receivers with custom tag

StateChanged.Unpair(OnStateChangedSuccess);
StateChanged.Unpair(OnStateChangedFailed);

StateChanged.Emit();                                    // No receivers are notified

// EmitTo method doesn't require pairing.
StateChanged.EmitTo(OnStateChangedSuccess);             // Notify specific receiver with internal tag
StateChanged.EmitTo(OnStateChangedSuccess, customTag);  // Notify specific receiver with custom tag
```

### `Receiver` as the Subscriber

The `Receiver` function block listens for notifications from paired signals, using the **delegate pattern** to manage subscription behavior through the `I_Call` interface. This design allows the main function block to focus on business logic without needing to handle subscription details directly.

- **Pairing and Unpairing with Signals**: The `Receiver`'s `Pair` and `Unpair` methods link or disconnect it from a `Signal`.
- **Delegated Receiving**: When a signal emits an event, `Receiver` calls the `I_Call` interface, which defines the custom response. This keeps subscription logic separate, making the function block flexible and composable.

This approach supports **composition** over inheritance, allowing function blocks to act as receivers, states, or other roles without rigid hierarchy.

**Example**:
```structured-text
someFbImplementingICall : Fb_ICall;
OnReceive               : Receiver(someFbImplementingICall);
```

### `I_Call` Interface for Event Handling

The `I_Call` interface allows users to define custom behaviours upon receiving a signal in function blocks that implement `I_Call`.

**Example**:
```structured-text
FUNCTION_BLOCK Fb_ICall IMPLEMENTS I_Call
METHOD Call
VAR_INPUT
    iTag : Tags.I_Tag;
END_VAR
    // Custom behaviour upon receive.
END_METHOD
```

## Collections

### Controlling Scope and Access
`I_Signal` and `I_Receiver` interfaces allow for pairing, unpairing, and identification of signals and receivers. However, in the case of `I_Signal`, they do not allow external scope to emit signals directly. By aggregating signals in `SignalList`, we can share the list outside the function block without exposing the `Emit` method to external code, effectively keeping emit functionality within the parent scope.

Additionally, instead of creating individual properties or methods to share each signal or receiver interface, `SignalList` and `ReceiverList` allow us to group them. By adding signals to a `SignalList` and receivers to a `ReceiverList`, we can share the entire list with other function blocks or components. This makes sharing easier and avoids the need to create separate sharing methods for each individual signal or receiver.

***Example:***

```
FUNCTION_BLOCK SafetyStateController
VAR
    stateChangeSignals : SignalList<3>; // Aggregated list of state signals
    StateStart         : Signal;
    StateStop          : Signal;
    nState             : USINT;
    bChangeState       : BOOL;
END_VAR
CASE nState OF
    0: // Init
        stateChangeSignals.Push(StateStart);
        stateChangeSignals.Push(StateStop);
        StateStop.Emit();
        nState := 1;
    1: // Stop
       IF bChangeState THEN
           nState := 2;
       END_IF

    2: // Stop falling edge
       IF NOT bChangeState THEN
           nState := 3;
           StateStart.Emit();
       END_IF
    3: // Start
       IF bChangeState THEN
           nState := 4;
       END_IF

    4: // Start falling edge
       IF NOT bChangeState THEN
           nState := 0;
           StateStart.Emit();
       END_IF
END_CASE
METHOD ShareSignals    : I_SignalList
    ShareSignals := stateChangeSignals;
END_METHOD

PROGRAM MAIN
VAR
    safety            : SafetyStateController;
    changeCall        : OnStateChangeCall; // Implementation of I_Call
    OnStateChange     : Receiver(changeCall);
    bInit             : BOOL := TRUE;
    i                 : Utils.GenIter(0); // From Utils library
    iSignal           : I_Signal;
END_VAR

IF bInit THEN
    WHILE IsOk(safety.ShareSignals().GetByPos(i.Next(), iSignal => iSignal)) DO
        iSignal.Pair(OnStateChange);
    END_WHILE
    bInit := FALSE;
END_IF
```

### A_ function blocks
To streamline it even further, A_Signal and A_Receiver function blocks provide a way to add signals and receivers to lists within the declaration code block. This allows for cleaner organization, keeping the implementation code block focused solely on business logic.

***Example: ***
```
FUNCTION_BLOCK SafetyStateController
VAR
    stateChangeSignals : SignalList<3>; // Aggregated list of state signals
    StateStart         : Signal;
    A_StateStart       : A_Signal(stateChangeSignals, StateStart);

    StateStop          : Signal;
    A_StateStop        : A_Signal(stateChangeSignals, StateStop);

    nState             : USINT;
    bChangeState       : BOOL;
END_VAR
```
  
### Enhanced Browsing and Array Support 
These lists also make it easier to organize and browse through signals or receivers across multiple function blocks. For example, by creating an array of `SignalList` instances, you can efficiently manage and access signals from various sources within the program.

***Example: ***
```
FUNCTION_BLOCK MachineStateController IMPLEMENTS I_Call
VAR
    OnSafetyChange     : Receiver(THIS^);
    bSafetyOk          : BOOL;
END_VAR

METHOD Call
VAR_INPUT
    iTag : Tags.I_Tag;
END_VAR
VAR
    cmp  : Tags.TagCmp;
END_VAR

cmp.Set(iTag);
IF cmp.MatchPrtId('StateStart').IsOk() THEN
    bSafetyOk := TRUE;
ELSIF cmp.MatchPrtId('StateStop').IsOk() THEN
    bSafetyOk := FALSE;
END_IF

METHOD GetOnSafetyChange : I_Receiver
GetOnSafetyChange := OnSafetyChange;
END_METHOD

PROGRAM MAIN
VAR
    safety             : SafetyStateController; // Single safety controller instance
    machine            : ARRAY[1..10] OF MachineStateController; // Array of machine instances

    bInit              : BOOL := TRUE;
    i                  : Utils.GenIter(0);
    j                  : USINT;
    iSignal            : I_Signal;
END_VAR

IF bInit THEN
    // Retrieve each signal from safety controller and pair it with each machine's OnSafetyChange receiver
    WHILE IsOk(safety.ShareSignals().GetByPos(i.Next(), iSignal => iSignal)) DO
        FOR j := 1 TO 10 DO
            iSignal.Pair(machine[j].GetOnSafetyChange()); // Pair signal with each machine's OnSafetyChange receiver
        END_FOR
    END_WHILE

    bInit := FALSE;
END_IF
```

### Signal/Receiver Lookup

To locate a specific signal within a list, use the `GetByPos` method combined with `TagCmp`. This approach allows you to iterate over the list, check each signal’s tag, and pair the desired signal with a receiver. Here’s an example:

```
WHILE IsOk(safety.ShareSignals().GetByPos(i.Next(), iSignal => iSignal)) DO
    cmp.Set(iSignal.Tag);
    IF cmp.MatchPrtId('StateStart').IsOk() THEN
        iSignal.Pair(machine.GetOnSafetyChange());
        EXIT;
    END_IF
END_WHILE
```

For a more streamlined approach, the `FindSignal` and `FindRec` functions handle the lookup directly:

```
IF IsOk(FindSignal(safety.ShareSignals(), 'StateStart', iSignal => iSignal)) THEN
    iSignal.Pair(machine.GetOnSafetyChange());
END_IF
```

This simplified version locates the signal by tag and pairs it in a single step, making the code cleaner and easier to read.

This can be simplified using already defined `FindSignal` and `FindRec` functions.

For cases where you need to locate multiple signals or receivers, `FindManySignals` and `FindManyRecs` provide a more optimized solution, reducing the number of lookups needed. These functions can retrieve multiple items in a single search operation, which may improve performance when working with larger lists. However, note that these functions are still experimental and have not been fully tested.

### Nested Collections

In more complex setups, a function block might contain nested lists, where a parent block has a `SignalList` or `ReceiverList` that aggregates signals or receivers from child blocks. This structure can simplify access to nested lists, especially when working with external components that need to pair signals with child receivers.

Consider a scenario where:
- The parent function block has a SignalList and a ReceiverList.
- Each child function block also maintains its own SignalList or ReceiverList.
- An external object needs to pair its signals with the receivers in one of the child blocks.

Without nested aggregation, you would need to expose each child’s list separately from the parent. However, by adding each child’s signals directly into the parent’s `SignalList`, you can achieve the same effect with less complexity. This way, you only need to expose the parent’s list, making the pairing process more straightforward.

***Example: ***

```
FUNCTION_BLOCK ProductionLineSafety
VAR
    signalList           : SignalList<50>;
    estops               : ARRAY[1..10] OF SafetyStateController;
END_VAR

METHOD OnInit
VAR
    i : USINT;
END_VAR
    FOR i := 1 TO 10 DO
        signalList.Extend(estops[i].ShareSignals().Release());
    END_FOR
END_METHOD

METHOD ShareSignals : I_SignalList
    ShareSignals := signalList;
END_METHOD
```

It’s a good place to mention the **ownership system**, which enhances lookup efficiency in `SignalList` and `ReceiverList`. Each tag within a `Signal` or `Receiver` can **cache its index** when owned by a list, allowing O(1) lookup times.

- **Ownership**: By default, lists own the tags of their signals or receivers, storing each tag’s position in the list for fast access.
- **Release**: When `Release` is called, the list gives up ownership of its tags but retains the items, only clearing their cached indexes.
- **Tag Constraints**: Lists with ownership can only contain tags they own, while lists without ownership can contain any tag—owned or unowned.

> **Note:** An In-depth explanation of the ownership model can be found in the Tags library.