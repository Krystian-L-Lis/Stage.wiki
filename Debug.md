## Getting Started

During the development phase, verifying if function blocks are properly initialized can become a tedious and time-consuming process, especially when dealing with multiple blocks. Manually inspecting initialization through TwinCAT XAE or triggering sequences manually is often inefficient and prone to oversight. While writing simulations or unit tests can help, these approaches are not always practical during rapid development cycles. The `Stage.Debug` library streamlines this process by providing an easy-to-use mechanism to notify developers of initialization failures or programming errors, enabling quicker debugging and error resolution without the need for extensive manual intervention.

> **Note**: It is recommended to reserve the use of this library for the development stage and critical programming errors.

> **Warning**: The examples and use cases provided are for illustrative purposes and may require adaptation to your specific application.

## Overview
### `I_Debug` Interface

The `I_Debug` interface is a central component of the library. It provides a mechanism to trace which object caused an error. Objects implementing `I_Debug` can be passed into debug functions like `DebugMsg`.

**Recommendation**: If possible, all interfaces should extend `I_Debug` to ensure compatibility with the library's debugging tools.

### `Param.nMaxDebugArraySize`
Defines the maximum number of debug message pairings that can be stored. This parameter allows users to adjust the size of the debug array to fit their application’s needs. Upon overflow, the overflow `DebugMsg` will be generated. 

- **Default Value**: 10

### `DebugMsg`

A quick method for logging descriptive messages about errors or unexpected events during program execution. It uses the `I_Debug` interface to identify the source of the error and provide additional context.

### `DebugList`

A function block that exposes a list of debug messages in the IDE for developers to inspect. All fields are private, ensuring the message list cannot be modified.

### `DebugLen`

A function to retrieve the number of debug messages currently stored.