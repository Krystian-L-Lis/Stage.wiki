# Introduction

The goal of this library is to set a **Stage** for a custom logic.

PLC programming is a domain with unique challenges. It’s common to see widely varying code structures, which can create challenges in scaling and maintenance, especially when collaboration between developers is needed. Unlike other software development fields, it often lacks standardised guidelines for program structure and organisation that are available publicly. As a result, it’s easy, especially for new professionals, to develop habits that may not always work as the systems grow. The **Stage** library does not claim to solve every challenge, but rather offers a cohesive framework that encourages modular practices and easier maintenance.

The library is inspired by principles drawn from various domains, including game development. After all, what is a real-time system if not a game? A typical game targeting 60 frames per second operates with an execution window of approximately 16.67 milliseconds per frame to handle all its tasks: logic, rendering, physics simulation, and more. In comparison, PLC programs operating on a similar task length do significantly less within this time. Since rendering and simulation are unnecessary, the execution window is entirely dedicated to logic. This leaves room for framework-related logic, which modern IPCs can easily handle without sacrificing performance.

FAANG (Facebook, Amazon, Apple, Netflix, and Google) and other major companies invest heavily in **open-source projects** like TensorFlow React and Apache Kafka. Open source allows engineers worldwide to contribute to and maintain a shared codebase, reducing development and maintenance costs. It also helps engineers familiarise themselves with these technologies before joining these companies, significantly lowering training overhead.

In the highly fragmented automation field, where numerous manufacturers and organisations follow their own standards even within the same environment, a uniform approach is desperately needed. While achieving standardisation is challenging, it is worth a try.

# Key Principles

## **Components Composition**

Inheritance often leads to rigid hierarchies that are difficult to refactor without introducing widespread changes. It increases the likelihood of encountering fragile base class problems, where modifications to a parent class breaks or alters the behaviour of its child classes. Moreover, in Structured Text, multiple inheritance is disallowed to prevent diamond problems, further restricting flexibility and leading to more rigid hierarchies.

The solution lies in adopting **composition over inheritance**. Instead of relying on vertical inheritance, program structures should be designed horizontally. Function blocks, or even structs, should be composed of modular behaviours and elements rather than inheriting them.

The use of interfaces allows this compositional design to be implemented cleanly. Consider the following example:

**Example:**
```structured-text
FUNCTION_BLOCK composedFb IMPLEMENTS I_Execute, I_Init, I_Callable, I_Custom
    VAR
        _exe      : Execute(THIS^);
        _init     : Init(THIS^);
        _rec      : Receiver(THIS^);
        _custom   : Custom(THIS^);

        _logic        : SomeLogic;
        _otherLogic   : SomeLogic2;
    END_VAR
END_FUNCTION_BLOCK
```

In this example:

- The function block `composedFb` implements multiple behaviours (`I_Execute`, `I_Init`, `I_Receiver`, `I_Custom`) through interfaces and **delegate** their execution to corresponding function blocks.
- The specific behaviours are encapsulated as components (`_exe`, `_init`, `_rec`, `_custom`), allowing each to be customised or replaced independently.

If a similar function block is needed, with slight variations in logic, it can be achieved effortlessly by composing different components:

```structured-text
FUNCTION_BLOCK composedFb2 IMPLEMENTS I_Execute, I_Init, I_Callable, I_Custom
    VAR
        _exe      : Execute(THIS^);
        _init     : Init(THIS^);
        _rec      : Receiver(THIS^);
        _custom   : Custom(THIS^);

        _logic        : SomeLogic;
        _otherLogic   : SomeLogic2;
        _yetAnother   : SomeLogic3;
    END_VAR
END_FUNCTION_BLOCK
```

In this example:

- The `composedFb2` function block retains its core behaviours (`Execute`, `Init`, etc.), but introduces an additional logic component (`_yetAnother`).
- This modular approach makes it easy to extend functionality without altering the base behaviours.

The components like `Execute` and `Init` provide base behaviours akin to using `SUPER^` in inheritance-based designs. However, the methods required by the corresponding interfaces (`I_Execute`, `I_Init`) allow for fully customised implementations.

While composition offers numerous advantages over inheritance, it is not without its drawbacks. Among the most notable are performance overhead and verbosity. Let’s address these:
- **Verbosity**: Composition often requires additional boilerplate code, especially in the context of TwinCAT XAE, where developers may find themselves navigating through multiple files. While some developers appreciate the clarity this brings, others may find it cumbersome. The **Stage** library strives to minimise boilerplate code wherever possible.
- **Performance Overhead**: As mentioned earlier in the Introduction section, the performance impact of composition in most applications is negligible. The **Stage** framework has been designed with performance in mind, ensuring that all operations aim for **O(1)** time complexity. While there may be some overhead in framework-related logic, modern PLC hardware should handle these operations without any noticeable degradation in performance.

By building function blocks from reusable components, the reliance on inheritance is reduced. The **Stage** library facilitates this approach by enabling effortless composition and browsing of components through its EC framework, allowing developers to focus on logic without the overhead of managing complex hierarchies.

## Codebase Cohesion

PLC software typically controls machinery or groups of machines, and the structure of the program should reflect this reality. A well-structured PLC program allows engineers and technicians to quickly infer which function block is responsible for what behaviour. **Domain-Driven Design (DDD)** is an approach that organises program structures around the physical or logical systems they represent.

In the context of PLC programming, each machine (or domain) corresponds to a physical system of minimal size, such as a conveyor belt, heating unit, or mixing tank. Similar behaviours should be grouped together, and unrelated components should be clearly separated. This ensures that the program mirrors the physical world, making it intuitive to navigate and modify. 

Let's consider following folder structure:

**Example:**
```
-- Heating
   |-- Heating_Ctx (STRUCT)
   |-- Heating (FB)
   |-- Receivers
	   |-- Heating_OnRequest (STRUCT)
   |-- Ctx
	   |-- Heating_Ctx_Io (STRUCT)
	   |-- Heating_Ctx_Hmi (STRUCT)
	   |-- Heating_Ctx_Private (STRUCT)
	   |-- Heating_Ctx_States (STRUCT)
   |-- States
	   |-- Heating_State_Safety (FB)
	   |-- Heating_State_Disabled (FB)
	   |-- Heating_State_Idle (FB)
	   |-- Heating_State_Running (FB)

-- Room
   |-- Room_Ctx (STRUCT)
   |-- Room (FB)
   |-- Ctx
	   |-- Room_Ctx_Io (STRUCT)
	   |-- Room_Ctx_Hmi (STRUCT)
	   |-- Room_Ctx_Private (STRUCT)
	   |-- Room_Ctx_States (STRUCT)
   |-- Shared Interface
	   |-- I_Room (INTERFACE)
   |-- States
	   |-- Room_State_Disabled (FB)
	   |-- Room_State_Idle (FB)
	   |-- Room_State_Heating (FB)
```

At first glance, it is clear which function blocks and structures are responsible for which domain. Each domain encapsulates its own logic and data, ensuring that unrelated components are not mixed together. For example:

- `Room_State_Disabled` clearly belongs to the **Room** domain and is encapsulated entirely within it.
- `Heating_State_Safety` resides in the **Heating** domain, with its logic and context also encapsulated within that domain.

This structure is not just about file organisation but it also directly supports important software design goals:

1. **Separation of Concerns** - Each domain encapsulates its own logic, data, and behaviour. POUs such as states and context structures are confined to their respective domains and are not used outside their intended scope. Additionally, each POU manages its internal logic and data independently, reducing the need for the domain to handle unnecessary details.
2. **High Cohesion** - Related POUs and data structures are grouped together within their domain, improving code clarity and maintainability. All components and function blocks within a domain are directly tied to its behaviour and responsibilities, creating tightly focused and cohesive structures.
3. **Self-Documenting Code** - A domain-oriented structure makes it easy to understand the purpose and use of each POU or structure. Developers can immediately identify which components belong to a specific machine or system, reducing the reliance on external documentation and making the program easier to navigate.
4. **Testing** - This design streamlines both testing and partial deployment, as each component, or even an entire domain, can be developed and validated in isolation. By working within a self-contained context, developers can create, test, and debug individual function blocks or domains independently.

The **Stage library** provides tools and frameworks that align naturally with this kind of domain-driven design:

1. **Entity-Component system** - Each machine or subsystem can be represented as an entity, while components encapsulate domain-specific behaviours.
2. The **Broadcast** system enables communication between domains without tight coupling.
3. The **State** management system provides a structured approach to handling in-domain logic.

Apart from mentioned earlier scalability and maintainability of the codebase, this also allows for different teams to work on different domains, and thus reducing the developing time.
## Memory Management

One of the core principles of the **Stage library** is its reliance on **static memory allocation**. This by itself mitigates the whole range of bugs related to dynamic memory allocation such as memory leaks, unpredictable execution times and invalid pointers.

The **Stage library** encourages the use of the **type system** to manage memory safely and predictably. It discourages operations on raw memory and pointers, as such practices can be error-prone and undermine system reliability.

Static allocation does not mean inflexibility. Developers are expected to determine the memory requirements of their programs during the design phase. To support this, each of the **Stage** sub-systems is associated with configurable parameters that define their memory usage. For instance:

- `Param.SIGNAL_CAP` specifies the maximum number of signals.
- `Param.RECEIVER_CAP` defines the maximum number of signal-receiver pairings.

> **Note**: For instructions on modifying library parameters, refer to [Beckhoff Infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_plc_intro/3470837515.html&id=).

If these limits are exceeded during execution, the system will return an error value, informing the developer that the corresponding parameter needs to be increased. This allow developers to fine-tune the system while maintaining the principles of static allocation.

The algorithms governing memory assignments within the **Stage library** are designed to greedily save space. Unlike traditional allocators that might double the size of allocations to accommodate growth, **Stage** increases the reserved space for an entity or signal by a single element when needed. This approach minimises memory overhead and reduces the time required to check for free space.

This design decision assumes that, especially in systems like the **Entity subsystem**, the internal memory layout will not change significantly after initial setup. Perhaps there may be a time when this will change, but for now it is a valid approach. By focusing on a **static and stable layout**, the system avoids the need for constant optimisation of its internal structure.
