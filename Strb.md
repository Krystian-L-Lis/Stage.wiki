## Definition
_Implements I_Strb_

Here should be a definition of this function block.

### Append(IN Str sToAdd): I_Strb
Appends the input string to the internal string.
```
strb : Strb;
uInt : UINT := 5;
sLit : Str := 'Number';
sResult : Str;

sResult := strb.Append(sLit)
 .Append(' ')
 .Append(TO_STRING(5))
 .Read();

// sResult = 'Number 5'
```
### FindFirstAfter(IN Str sToFind, IN INT nPosition := 1, OUT INT nStart, OUT INT nEnd): I_Strb
Finds the first occurrence of `sToFind` within the internal string after a given position. Outputs the first and last position of the string within the internal string.

FindLastBefore(IN Str sToFind, IN INT nPosition := 256, OUT INT nStart, OUT INT nEnd): I_Strb
Finds the last occurrence of `sToFind` within the internal string before a given position. Outputs the first and last position of the string within the internal string.

HasAfter(IN Str sToFind, IN INT nPosition := 0): BOOL
Check if `sToFind` occurs at least once after a given position.

HasBefore(IN Str sToFind, IN INT nPosition := 256): BOOL
Checks if `sToFind` occurs at least once before a given position.

Inject(IN INT nPosition, IN Str sToInject): I_Strb
Insert `sToInject` into the internal string at a given position.

IsEmpty(): BOOL
Check if internal string equals `''`. Returns `TRUE` if yes.

Length(): INT
Return the length of the internal string.

Prepend(IN Str sToAdd): I_Strb
Prepends the input string to the internal string.

Read(): Str
Return the internal string as a literal value.

Remove(IN INT nLength, IN INT nPosition): I_Strb
Removes a number of position from the internal string starting at `nPosition`.

Set(IN Str sLiteral): I_Strb
Sets the internal string to `sLiteral`.

Slice(IN INT nPosition, IN INT nLength, OUT Strb sSlice): I_Strb
Slices internal string into two separate `Strb` instances at position

Split(IN INT nPosition, OUT Strb sLeft, OUT Strb sRight): I_Strb