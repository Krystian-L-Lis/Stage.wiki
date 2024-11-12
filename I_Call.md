# Definition
_Extends `Debug.I_Debug`_

Specifies a `Call` method, which describes the object’s behaviour upon invocation. This interface may be implemented as a callback mechanism.

# Methods

## Call
Defines the behavior of the object when it is called. This method accepts a `Tags.I_Tag` input, which may represent any tagging associated with the call.

**Definition**
```pascal
Call : VOID
VAR_INPUT
    iTag : Tags.I_Tag; // Tag associated with the call, providing context or additional data
END_VAR
```

## ToDebug
_Implements `Debug.I_Debug.ToDebug`_

Provides a debug interface pointer for the signal instance.

**Definition**
```
ToDebug : Debug.I_Debug
```

# Example Usage

## Implementing `I_Call` as a Callback

In this example, the `FB_Callback` function block implements the `I_Call` interface. It updates its `bState` variable based on `bArg` when `Call` is invoked. A separate function `F_CallIfTrue` demonstrates conditional invocation of the callback.

```pascal
// Function block implementing I_Call
FUNCTION_BLOCK FB_Callback IMPLEMENTS I_Call
    VAR
        bState : BOOL; // State updated upon call
        bArg   : BOOL; // Argument to set the state
    END_VAR
    
    METHOD Call
        // Sets the state to match the argument
        bState := bArg;
    END_METHOD

    METHOD Arg : I_Call
    VAR_INPUT
        bArg : BOOL; // Boolean argument used to set state
    END_VAR
        THIS^.bArg := bArg;
        Arg := THIS^;
    END_METHOD
END_FUNCTION_BLOCK

// Function that conditionally invokes a callable object
FUNCTION F_CallIfTrue
VAR_INPUT
    bCondition : BOOL; // Condition to check before calling
    iCallable  : I_Call; // Callable object to invoke
END_VAR
    IF bCondition THEN
        iCallable.Call(0); // Calls the object if the condition is true
    END_IF
END_FUNCTION

// Main program to demonstrate callback usage
PROGRAM MAIN
VAR
    fbCallback : FB_Callback; // Callback instance
END_VAR
    // Calls the callback with bArg set to TRUE if the condition is met
    F_CallIfTrue(TRUE, fbCallback.Arg(TRUE));
END_PROGRAM
```