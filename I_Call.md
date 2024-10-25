## Definition
_Extends `Debug.I_Debug`_

Basic interface describing a callable object.

### Call(IN Tags.I_Tag iTag)

Method describing an object behaviour upon call.

## Examples

+ I_Call used as callback:

```
    FUNCTION_BLOCK FB_Callback IMPLEMENTS I_Call
        VAR
            bState : BOOL;
            bArg   : BOOL;
        END_VAR
        METHOD Call
            bState := bArg;
        END_METHOD
        METHOD Arg : I_Call
            VAR_INPUT
                bArg   : BOOL;
            END_VAR
                THIS^.bArg := bArg;
                Arg := THIS^;
            END_METHOD
    END_FUNCTION_BLOCK

    FUNCTION F_CallIfTrue
        VAR_INPUT
            bCondition : BOOL;
            iCallable  : I_Call;
        END_VAR
        IF bCondition THEN
            iCallable.Call(0);
        END_IF
    END_FUNCTION_BLOCK

    PROGRAM MAIN
        VAR
            fbCallback : FB_Callback;
        END_VAR
        F_CallIfTrue(TRUE, fbCallback.Arg(TRUE));
    END_PROGRAM
```