# Primitives and Basic Types

To align with existing Beckhoff conventions, this library continues to use Hungarian notation for primitive types. The conventions are as follows:

|**Type**|**Prefix**|
|---|---|
|Any integer or binary value|`n`|
|Any real|`r`|
|Any time|`t`|
|Any date|`d`|
|Any datetime|`dt`|
|Any pointer|`p`|
|Any interface|`i`|
|Any reference|`ref`|
|Any|`p`|
|Any string|`s`|

**Exceptions**:  
Loop iterators (`i`, `j`, `k`, `l`) do not follow Hungarian notation.

---

# Compound Types

### Declaration and Definition

- **Function Blocks (FBs)**, **Structures**, **Unions**, **Enums**, **Functions**, **Programs**, and **Type Aliases**:  
    Use camelCase in **declarations** and PascalCase in **definitions**.
    
- **Interface Definitions**:  
    Prefix interface names in **declarations** with `i` and use `I_` as a prefix in **definitions**.
    

### Methods and Properties

- Use PascalCase for all method and property names.
- For **private**, **internal**, and **protected** Program Organisation Units (POUs), prefix the name with `_`. For **public** POUs, do not use any prefix.

### Arrays

- Arrays follow the same prefix convention as their underlying type.

---
# Library-Specific Conventions

- Use the prefix `prox` for "proxy".
- Use the prefix `comp` for "component".
- Use the prefix `on` for receivers (event handlers).
- Use the suffix `Event` for signals.
