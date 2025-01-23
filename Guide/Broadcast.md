# Overview

This framework implements the **subscriber-publisher design pattern**, enabling one part of a program (the publisher) to notify another part (the subscriber) when an event occurs. The core principle here is a **separation of concerns**: by decoupling components, the publisher can emit events without needing to know specifics about who or what is receiving them. This setup is particularly useful in modular applications where different parts of the program respond to events independently.

> **Warning**: The code examples provided are intended to illustrate typical use cases for this framework. They focus on demonstrating concepts and usage patterns and may not be syntactically correct.

## Purpose and Use Cases

In a typical automation environment, you might need to:
+ **React to sensor data** by notifying a control system when certain thresholds are met.
+ **Trigger actions in response to machine states**, such as alerting a monitoring system when a machine enters a fault state.
+ **Manage distributed communication** where multiple function blocks can subscribe to specific events.

## Internal Implementation

In PLC programming, **dynamic memory allocation** is generally avoided due to its impact on timing predictability and potential for introducing errors in real-time systems. Instead, this framework uses **pre-allocated resources** to ensure stable and predictable memory usage. Users can adjust the resource parameters to fit their application needs.

The framework keeps track of **Signal-Receiver pairings** through a globally managed array, with each entry representing a paired connection between a Signal and its Receiver(s). The array has a fixed size set by `Param.RECEIVER_CAP`, with a default capacity of 100 pairs. If pairings exceed this limit, the framework will register a `DebugMsg` (see the `Debug` for more on message handling). Additionally, `Param.SIGNAL_CAP` limits the maximum number of signals which can be present in the system.

> **Note**: For instructions on modifying library parameters, refer to [Beckhoff Infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_plc_intro/3470837515.html&id=).

> **Warning**: This framework uses **1-based indexing**. Ensure all parameters and queries are set accordingly to avoid errors or unexpected behaviour.
## Core Elements

### `Signal` as the Publisher

The `Signal` function block acts as the publisher, responsible for broadcasting events to any paired `Receiver` instances:

- **Pairing Mechanism**: The `Pair` method establishes a connection between the `Signal` and a `Receiver`. A single `Signal` can pair with multiple `Receiver` instances, creating a one-to-many relationship where each `Receiver` is notified whenever the signal emits an event.
- **Tagging for Contextual Information**: Each `Signal` and `Receiver` have an associated tag, which can be passed along with the event to provide context to receivers. The tag’s `Option` property can be updated dynamically, adding a level of customization to emitted signals.
- **Emission Methods**: Signals support two methods for broadcasting events:
  - **`Emit`**: Sends a notification to all paired receivers, broadcasting an event across the system. By default, `Emit` uses the signal's internal tag, but users can specify an alternative `I_Arg` value as an input parameter if needed.
  - **`EmitTo`**: Targets a specific `Receiver` instance, enabling selective communication without requiring prior pairing. This allows a signal to communicate directly with a specific receiver, bypassing the standard broadcast channel.

**Example**:
```structured-text
StateChangedEvent      : Signal;
OnStateChangedSuccess  : Receiver(fbOnSuccess);
OnStateChangedFailed   : Receiver(fbOnFailed);
customTag              : Tags.Tag;

// Pair receiver with the signal
StateChangedEvent.Pair(OnStateChangedSuccess); 
StateChangedEvent.Pair(OnStateChangedFailed);

// Notify all paired receivers with internal tag
StateChangedEvent.Emit();

// Notify all paired receivers with custom tag
StateChangedEvent.Emit(customTag); 

StateChangedEvent.Unpair(OnStateChangedSuccess);
StateChangedEvent.Unpair(OnStateChangedFailed);

// No receivers are notified
StateChangedEvent.Emit(); 

// EmitTo method doesn't require pairing.
// Notify specific receiver with internal tag
StateChangedEvent.EmitTo(OnStateChangedSuccess); 
// Notify specific receiver with custom tag
StateChangedEvent.EmitTo(OnStateChangedSuccess, customTag);
```

### `Receiver` as the Subscriber

The `Receiver` function block listens for notifications from paired signals, using the **delegate pattern** to manage subscription behaviour through the `I_Callable` interface. This design allows the main function block to focus on business logic without needing to handle subscription details directly.

- **Pairing and Unpairing with Signals**: The `Receiver`'s `Pair` and `Unpair` methods link or disconnect it from a `Signal`.
- **Delegated Receiving**: When a signal emits an event, `Receiver` calls the `I_Callable` interface, which defines the custom response. This keeps subscription logic separate, making the function block flexible and composable.

This approach supports **composition** over inheritance, allowing function blocks to act as receivers, states, or other roles without rigid hierarchy.

**Example**:
```structured-text
implI_Callable			: Callable;
onReceive               : Receiver(implI_Callable);
```

### `I_Callable` Interface for Event Handling

The `I_Callable` interface allows users to define custom behaviours upon receiving a signal in function blocks that implement `I_Callable`.

**Example**:
```structured-text
FUNCTION_BLOCK Callable IMPLEMENTS I_Callable
METHOD Call
VAR_INPUT
    iArg : I_Arg;
END_VAR
    // Custom behaviour upon receive.
END_METHOD
```

## `I_Arg` Interface for Context

The `I_Arg` interface, on its own, provides no inherent functionality. It extends the `I_Debug` and `__System.IQueryInterface` interfaces, enabling its use in the `Debug` system and allowing it to be cast to any other interface that extends the latter. This design facilitates the addition of context to events emitted by signals.

By default, **Stage** provides four argument types: `BoolArg`, `DwordArg`, `RealArg`, and `I_Tag`.

The first three argument types serve as wrappers for their respective primitive types and share a common design:
- The actual instance is mutable via the `OpSet(newVal) : I_Arg` method.
- The interface allows conditional mutability through the `Set(newVal) : Result` method.
- Mutability can be toggled using the `AllowMut` and `BlockMut` methods.
- Mutability status can be checked through `IsMut : BOOL` property.
- The value can be accessed through the `Get` method.

**Example**:
```
bBool                 : BoolArg;
iBool                : I_BoolArg := bBool;
StateChangedEvent    : Signal;
bPrimitive           : BOOL := FALSE;

StateChangeEvent.Emit(bBool.OpSet(TRUE));

IF IsErr(iBool.Set(FALSE)) THEN
    // iBool.Set(TRUE) returns an error.
END_IF

bBool.AllowMut(); // Mutability can only be enabled through the original instance.
IF IsOk(iBool.Set(TRUE)) THEN
    // iBool.Set(TRUE) now succeeds.
END_IF

bBool.BlockMut();

// Set bPrimitive to TRUE.
bPrimitive := iBool.Get;
```

### `SignalProxy` for Private Sharing
 `SignalProxy` ensures that signals are assigned to their corresponding interface representation directly within the declaration block during initialization, guaranteeing proper setup and reducing the risk of errors while simplifying code verification.

***Example:***
```
TYPE System_Ctx :
STRUCT
	// Other variables
	// This interface can be used to share full Signal functionality across different 		// function blocks.
	iStateChangeEvent	: I_SignalEmit;
	// Other variables
END_STRUCT
END_TYPE

VAR
	ctx						: System_Ctx;
	systemUser1				: SystemUser1(ctx);
	systemUser2				: SystemUser2(ctx);

	stateChangeEvent		: Signal;
	// The proxy is declared below the signal declaration, so it's easy to remember.
	proxStateChangeEvent	: SignalProxy(stateChangeEvent, ctx.iStateChangeEvent);
END_VAR
```

# Summary

- `Param.SIGNAL_CAP` - maximum number of `Signal` instances.
- `Param.RECEIVER_CAP` - maximum number of `Signal`-`Receiver` pairings.
- `Signal` - Publishes events to paired receivers. Through `Pair`, `Unpair`, `Emit`, `EmitTo`.
- `Receiver` - Subscribes to signals and handles events via the `I_Callable` interface.
- `I_Arg` - Provides contextual information for events.
- `SignalProxy` - Simplifies signal-to-interface assignment during initialization.

Additionally, this framework provides:
- `GetSignal` - Retrieves specific `I_Signal` from `I_Entity` on its `Id`. Supports wildcards.
- `GetReceiver` - Retrieves specific `I_Receiver` from `I_Entity` on its `Id`. Supports wildcards.
- `ICompToISignal` - Converts `I_Component` to `I_Signal`.
- `ICompToIRec` - Converts `I_Component` to `I_Receiver`.
- **`ArgList`** - Manages `I_Arg` instances in a list with bounded capacity.
- **`ArgQueueProxy`** - Assigns `I_MutArgQueue` upon initialization.
- **`ArgToIRealtArg`** - Casts `I_Arg` to `I_RealArg`.
- **`ArgToIDwordArg`** - Casts `I_Arg` to `I_DwordArg`.
- **`ArgToIBoolArg`** - Casts `I_Arg` to `I_BoolArg`.
- **`I_RealArg`** - Wrapper for `REAL` values with mutability control.
- **`I_DwordArg`** - Wrapper for `DWORD` values with mutability control.
- **`I_BoolArg`** - Wrapper for `BOOL` values with mutability control.
- **`BoolArg`** - Wrapper for `REAL` values with mutability control.
- **`DwordArg`** - Wrapper for `DWORD` values with mutability control.
- **`BoolArg`** - Wrapper for `BOOL` values with mutability control.

---

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Tags">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/States">Next &gt;</a>
</p>