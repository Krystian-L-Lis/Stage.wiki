# Getting Started

This library implements the **subscriber-publisher design pattern**, enabling one part of a program (the publisher) to notify another part (the subscriber) when an event occurs. The core principle here is a **separation of concerns**: by decoupling components, the publisher can emit events without needing to know specifics about who or what is receiving them. This setup is particularly useful in modular applications where different parts of the program respond to events independently.

> **Note**: For information on `I_Tag` refer to _Stage's_ [Tags](https://github.com/Krystian-L-Lis/Stage/wiki/Tags) library.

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

### 1. `Signal` as the Publisher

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

StateChanged.EmitTo(OnStateChangedSuccess);             // Notify specific receiver with internal tag
StateChanged.EmitTo(OnStateChangedSuccess, customTag);  // Notify specific receiver with custom tag
```

### 2. `Receiver` as the Subscriber

The `Receiver` function block listens for notifications from paired signals, using the **delegate pattern** to manage subscription behavior through the `I_Call` interface. This design allows the main function block to focus on business logic without needing to handle subscription details directly.

- **Pairing and Unpairing with Signals**: The `Receiver`'s `Pair` and `Unpair` methods link or disconnect it from a `Signal`.
- **Delegated Receiving**: When a signal emits an event, `Receiver` calls the `I_Call` interface, which defines the custom response. This keeps subscription logic separate, making the function block flexible and composable.

This approach supports **composition** over inheritance, allowing function blocks to act as receivers, states, or other roles without rigid hierarchy.

**Example**:
```structured-text
someFbImplementingICall : Fb_ICall;
OnReceive               : Receiver(someFbImplementingICall);
```

### 3. `I_Call` Interface for Event Handling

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