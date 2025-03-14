# Overview

The **Entity-Component** architecture in this library differs significantly from the standard **Entity-Component-System (ECS)** setup. Typically, an ECS stores its components as raw data in arrays dedicated to each component type, rather than as pointers. Systems(essentially functions) then operate on these components in a decoupled manner.

The approach employed in this framework, simplifies things by storing pointers to components within one flat array, with each index corresponding to a specific entity. The primary similarities between this EC and the traditional ECS lie in their naming conventions and the use of the composition pattern. This design also avoids dynamic memory allocation, meaning entities cannot add or remove components once they’ve been initialised. Additionally, many components in this framework assume roles typically handled by systems, performing actions instead of merely holding data. The main objective is to maintain **loose coupling** between entities, freeing developers from architectural complexities and allowing them to focus more on implementing business logic.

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

## Entity scopes

### Overview

Entity scopes define where and when components can be registered within an entity. In this framework, components must always be registered inside an active entity scope. This allows for automatic component registration with minimal boilerplate.

An entity scope is a bounded region in which components are associated with an entity. The scope starts with `EntityStart` and ends with `EntityEnd`. Any components declared within this region are automatically registered to the enclosing entity.
- FB **`EntityStart`**: Marks the beginning of an entity scope.
- FB **`EntityEnd`**: Marks the closure of the entity scope.
- FB **`EntityExtend`**: Reopens a previously declared entity for modifications(e.g. due to inheritance).
### Basic scope

An entity scope starts with `EntityStart` and ends with `EntityEnd`. Any components declared in between are automatically registered.

```
_entityStart: EntityStart;
	_componentA: SomeComponentA;
	_componentB: SomeComponentB;
_entityEnd: EntityEnd;
```

- `_entityStart` declares a new entity.
- `_componentA` and `_componentB` are automatically registered to `_entityStart`.
- `_entityEnd` closes the entity scope, preventing further modifications.

### **Extending an Entity Scope**

In some cases, you may need to add more components to an existing entity. Instead of redeclaring the entity, use `EntityExtend` to reopen its scope. This is especially useful when a Function Block containing given entity needs to be extended and with it, its entity.

```
_entityExtend: EntityExtend(_entityStart);
	_newComponentA: SomeComponentA;
	_newComponentB: SomeComponentB;
_entityEnd: EntityEnd;
```

- `EntityExtend` reopens the `_entityStart` scope, allowing additional components to be registered.
- `_newComponentA` and `_newComponentB` are now part of `_entityStart`.

### Nested scopes
If one `EntityStart` is declared inside another entity’s scope, both entities remain separate and equal, even though they appear nested in the code structure.

```
_entityA: EntityStart;
    _componentA: SomeComponentA;

    _entityB: EntityStart;
        _componentB: SomeComponentB;
    _entityBEnd: EntityEnd;

_entityAEnd: EntityEnd;

```

- `_entityA` and `_entityB` are completely **independent** entities.
- `_componentA` belongs to `_entityA`, and `_componentB` belongs to `_entityB`.
- The fact that `_entityB` is declared inside `_entityA` does **not** mean `_entityB` is a child of `_entityA`.
- `EntityEnd` closes the scope of the most recently opened entity.
## Core Elements

### `EntityStart`

The `EntityStart` function block serves as a **unique identifier** within the EC system, grouping and referencing a collection of components. It offers a flexible structure where the encapsulating function block doesn’t need to implement or extend any specific functionality. Instead, it can act as a **raw container** for one or more entity instances and their components. This allows for very modular design.
#### Key Features:

- **Component Management**: Entities can retrieve specific components using their index.
- **Metadata Access**: Entities expose their unique identifier (`Id`) and the number of components (`Size`) they manage.
### `Component`

The `Component` function block registers a component within the system and associates it with a specific entity during initialization, ensuring that the program structure is fully established upon the completion of the `FB_Init` cycle.  It implements `I_FatComponent` that allows its functionality and also stores some metadata regarding underlying raw `I_Component`.

**Example Usage:**
```structured-text
FUNCTION_BLOCK CustomComponent IMPLEMENTS I_Component
VAR
	_component: Component(THIS^);
END_VAR

FUNCTION_BLOCK CustomEntity
VAR
	_entityStart: EntityStart;
		_myComponent: CustomComponent;
	_entityEnd: EntityEnd;
END_VAR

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
	iComp				: I_FatComponent;
	iCustom				: I_CustomComponent;
END_VAR

// Retrieve a component associated with an entity
IF IsOk(iEntity.Get(1, iComp)) THEN
	// Cast the I_Component to I_CustomComponent
	IF __QUERYINTERFACE(iComp.Raw, iCustom) THEN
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
		iComp	: I_FatComponent;
	END_VAR
	
	WHILE IsOk(GetEntity(i.Next(), iEntity)) DO
		WHILE IsOk(iEntity.Get(j.Next(), iComp)) DO
			// Operate on entity components
		END_WHILE
	END_WHILE
END_METHOD
```

## Summary

- **`Param.ENTITY_CAP`** - Maximum number of `Entity` instances.
- **`Param.COMP_CAP`** - Maximum number of `Entity`-`Component` pairings.
- **`EntityStart`** - Registers entity and opens its scope.
- **`EntityEnd`** - Closes the scope of the most recently opened entity.
- **`EntityExtend`** - Re-opens entity scope for further extension.
- **`Component`** - Registers a component within an entity.
- **`I_Component`** - Basic interface defining components.
- **`I_FatComponent`** - Interface defining structure that manages raw component.
- **`GetEntity`** - Allows browsing of the `Entity` register.
- **`I_Entity`** - An interface pointer to `Entity`.

Additionally, this framework provides:
- `CompList` - an managed array of `I_Component`.
- `GetOwnerFromRaw` - an function to find `I_Component`'s owner.
- `RegComp` - Registers a component within an `Entity`.

---

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Runtime">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Strings">Next &gt;</a>
</p>