# Overview

The **Entity-Component** architecture in this library differs significantly from the standard **Entity-Component-System (ECS)** setup. Typically, an ECS stores its components as raw data in arrays dedicated to each component type, rather than as pointers. Systems(essentially functions) then operate on these components in a decoupled manner.

The approach eployed in this framework, simplifies things by storing pointers to components within one flat array, with each index corresponding to a specific entity. The primary similarities between this EC and the traditional ECS lie in their naming conventions and the use of the composition pattern. This design also avoids dynamic memory allocation, meaning entities cannot add or remove components once they’ve been initialised. Additionally, many components in our framework assume roles typically handled by systems, performing actions instead of merely holding data. The main objective is to maintain **loose coupling** between entities, freeing developers from architectural complexities and allowing them to focus more on implementing business logic.

> **Warning**: The code examples provided are intended to illustrate typical use cases for this framework. They focus on demonstrating concepts and usage patterns and may not be syntactically correct.
## Purpose and Use cases

The EC is designed to facilitate the following:

- **Entity-driven system organization**: Simplify complex applications by breaking them into entities and their associated components.
- **Data access and management**: Access entity data and associated components without complex hierarchical structures.
- **Component-driven logic**: Build systems where components encapsulate specific logic and behaviour, enhancing code modularity and maintainability.
- **Loose coupling**: Track and modify the state of machines or subsystems with minimal interdependency.

#### Internal Implementation
In PLC programming, **dynamic memory allocation** is generally avoided due to its impact on timing predictability and potential for introducing errors in real-time systems. Instead, this framework uses **pre-allocated resources** to ensure stable and predictable memory usage. Users can adjust the resource parameters to fit their application needs. 

The framework keeps track of **Entity-Component pairings** through a globally managed array, with each entry representing a paired connection between a Entity and its Component(s). The array has a fixed size set by `Param.COMP_CAP`, with a default capacity of 100 pairs. If pairings exceed this limit, the framework will register a `DebugMsg` (see the `Debug` for more on message handling). Additionally, `Param.ENTITY_CAP` limits the maximum number of entities which can be present in the system.

> **Note**: For instructions on modifying library parameters, refer to [Beckhoff Infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_plc_intro/3470837515.html&id=).

> **Warning**: This framework uses **1-based indexing**. Ensure all parameters and queries are set accordingly to avoid errors or unexpected behaviour.
## Core Elements

### `Entity`

The `Entity` function block serves as a **unique identifier** within the EC system, grouping and referencing a collection of components. It offers a flexible structure where the encapsulating function block doesn’t need to implement or extend any specific functionality. Instead, it can act as a **raw container** for one or more `Entity` instances and their components. This allows for very modular design.
#### Key Features:

- **Component Management**: Entities can retrieve specific components using their index.
- **Metadata Access**: Entities expose their unique identifier (`Id`) and the number of components (`Size`) they manage.
### `Comp`

The `Comp` function block registers a component within the system and associates it with a specific entity during initialization, ensuring that the program structure is fully established upon the completion of the `FB_Init` cycle. Alternatively, the `RegComp` function can be used for the registration of nested components.

**Example Usage:**

```structured-text
FUNCTION_BLOCK CustomEntity
VAR
	// Entity declaration
    self		: Entity;

	// Component declaration
    myComp		: CustomComponent;
    // Component registraion
    compMyComp	: Comp(myComp, self);
    
	iComp		: I_Component;
END_VAR

// Retrieve a component associated with an entity
IF IsOk(self.Get(1, iComp => iComp)) THEN
	// Returns Ok
END_IF
```

### `I_Component`

To create new component types they need to extend `I_Component` , which extends `__SYSTEM.IQueryInterface`.  These components can be then casted to various custom interfaces through `__QUERYINTERFACE` function.

**Example Usage:**

```structured-text
INTERFACE I_CustomComponent EXTENDS I_Component

FUNCTION_BLOCK CustomComponent IMPLEMENTS I_CustomComponent

FUNCTION_BLOCK CustomEntity
METHOD GetEntity : I_Entity
	GetEntity := self;
END_METHOD


PROGRAM MAIN
VAR
	customEntity		: CustomEntity;
	iEntity				: I_Entity := customEntity.GetEntity();
	iComp				: I_Component;
	iCustom				: I_CustomComponent;
END_VAR

// Retrieve a component associated with an entity
IF IsOk(iEntity.Get(1, iComp => iComp)) THEN
	// Cast the I_Component to I_CustomComponent
	IF __QUERYINTERFACE(iComp, iCustom) THEN
		// This returns TRUE
	END_IF
END_IF

```

### `GetEntity`

The `GetEntity` function allows you to browse through entities within the system. It accepts an **index** as input and returns an `I_Entity` interface pointer, enabling access to the corresponding entity for further operations or queries.

**Example Usage:**

```
FUNCTION_BLOCK CustomEntity
METHOD Init
	VAR
		i ,j	: Iter(1);
		iEntity	: I_Entity;
		iComp	: I_Component;
	END_VAR
	
	WHILE IsOk(GetEntity(i.Next(), iEntity => iEntity)) DO
		WHILE IsOk(iEntity.Get(j.Next(), iComp => iComp)) DO
			// Operate on entity components
		END_WHILE
	END_WHILE
END_METHOD
```

## Summary

- **`Param.ENTITY_CAP`** - Maximum number of `Entity` instances.
- **`Param.COMP_CAP`** - Maximum number of `Entity`-`Component` pairings.
- **`Entity`** - Registers and manages an `Entity`.
- **`Comp`** - Registers a component within an `Entity`.
- **`I_Component`** - Basic interface defining the structure and behaviour of components.
- **`GetEntity`** - Allows browsing of the `Entity` register.
- `I_Entity` - An interface pointer to `Entity`.

Additionally, this framework provides:
- `CompList` - an managed array of `I_Component`.
- `GetOwner` - an function to find `I_Component`'s owner.
- `RegComp` - Registers a component within an `Entity`.

---

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Entities-and-Components">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Strings">Next &gt;</a>
</p>