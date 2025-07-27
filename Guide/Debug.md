# Overview

The `TwinCAT` environment lacks a proper console. [`ADSLOGSTR`](https://infosys.beckhoff.com/english.php?content=../content/1033/tcplclib_tc2_system/31033611.html&id=) and other similar functions are supposed to act like one, but the messages may arrive unordered and cannot carry additional information apart from what ADS allows. [`DebugMsg`](API-DebugMsg) is a tool that provides this functionality. The concept is very simple. Any function block that implements [`I_Debug`](API-I_Debug) interface, or other interfaces that extend it, can be sent to the debug buffer together with accompanying message. This can then be viewed through the IDE, just as you view any PLC variable, to what exactly send a debug message and in what order. This interface does not provide any additional functionality. This is far cheaper than storing a name reflection for each function block that require debug capabilities.

- `DebugMsg` - a function that allows sending messages to the buffer.
- `DebugStr` - a function that allows sending messages to the buffer without `I_Debug` context.
- `DebugInfo` - a function block that allows viewing the content of the debug buffers.
    - `DebugInfo._msg` - `DebugMsg` buffer.
    - `DebugInfo._str` - `DebugStr` buffer.
    - `DebugInfo._lastMsgIdx` - the last entry in `DebugInfo._msg`.
    - `DebugInfo._lastStrIdx` - the last entry in `DebugInfo._str`.

Both buffers are ring buffers, meaning that when they are full, they will wrap to the first position.

**Example:**

```
PROGRAM Main
VAR
	signal: Signal;
	entity: EntityStart;
	tag: Tag;
	boolArg: BoolArg;
	
	bInit: BOOL := TRUE;

	dbgInfo: DebugInfo;
END_VAR

IF bInit THEN
	DebugMsg(signal, 'Any FB...');
	DebugMsg(tag, '...that implements "I_Debug"...');
	DebugMsg(boolArg, '...can be sent...');
	DebugMsg(entity, '...to debug buffer.');

	// Check IDE.
	// Now "dbgInfo" should contain 4 entries
	// with a message and corresponding contexts.

	bInit := FALSE;
END_IF
```

> **Note:** Use `Param.DEBUGMSG_CAP` and `Param.DEBUGSTR_CAP` to set how many messages can be stored in the corresponding ring buffers. For instructions on modifying library parameters, refer to [Beckhoff Infosys](https://infosys.beckhoff.com/english.php?content=../content/1033/tc3_plc_intro/3470837515.html&id=).

> **Warning:** The examples and use cases provided are for illustrative purposes and may require adaptation to your specific application.

# Summary

- `Param.DEBUGSTR_CAP` - maximum number of debug string messages.
- `Param.DEBUGMSG_CAP` - maximum number of debug contextual messages.
- [`DebugMsg`](API-DebugMsg) - register debug message and its context.
- [`DebugStr`](API-DebugStr) - register raw debug message.
- [`DebugInfo`](API-DebugInfo) - view debug messages.

---

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Conventions">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Result-and-Iter">Next &gt;</a>
</p>