## Overview

Two words: **String Builders**.  
Another two words: **String Formatters**.

What else is there to say?
## Core Elements

### `Strb` – A String Builder

A function block that provides a set of methods for building and modifying string values. It offers methods for appending, prepending, searching, splitting, slicing, and other useful operations. Unlike `Tc2_Standard.LEN()`, `Strb` keeps track of the string length, so it is O(1).

**Example:**

```structured-text
VAR
    sRaw    : Str;
    strb    : Strb;
    strbA   : Strb;
    strbB   : Strb;

    nStart  : INT;
    nEnd    : INT;

    nPos    : INT := 5;
    nLen    : INT := 6;
END_VAR

strb.Set('ipsum') 
    // .Read(): 'ipsum', .Length(): 5

    .Append('dolor sit')
    // .Read(): 'ipsum dolor sit', .Length(): 14

    .Prepend('Lorem ')
    // .Read(): 'Lorem ipsum dolor sit', .Length(): 21

    .Inject(5, ' HELLO')
    // .Read(): 'Lorem HELLO ipsum dolor sit', .Length(): 27

    .Remove(nLen, nPos)
    // .Read(): 'Lorem ipsum dolor sit', .Length(): 21

    .Slice(nLen, nPos, sSlice => strbA)
    // strbA.Read(): ' ipsum', strbA.Length(): 6

    .Split(nPos, sLeft => strbA, sRight => strbB)
    // strbA.Read(): 'Lorem', strbA.Length(): 5
    // strbB.Read(): ' ipsum dolor sit', strbB.Length(): 16

strb.FindFirstAfter('o', nPos (*Default: 1*), nStart => nStart, nEnd => nEnd)
    // nStart: 14, nEnd: 1

    .FirstFindBefore('o', nPos (*Default: 1*), nStart => nStart, nEnd => nEnd)
    // nStart: 2, nEnd: 1

strb.HasAfter('i', nPos (*Default: 1*), nStart => nStart, nEnd => nEnd);
// nStart: 7, nEnd: 1, returns TRUE

strb.HasBefore('i', nPos (*Default: 1*), nStart => nStart, nEnd => nEnd);
// nStart: 0, nEnd: 0, returns FALSE

sRaw := str.Read(); // 'Lorem ipsum dolor sit'
```

> **Warning:** A method chain that is too long may sometimes cause the compiler to crash! If this happens, split the chain into multiple lines.

### `Strf` – A String Formatter

`Strf` is a program that contains multiple methods related to string formatting. The set of available methods will grow over time to accommodate different formatting requirements.

**Example:**

```structured-text
VAR
    sInput  : Str := 'Padding';
    tInput  : TIME := T#5S;

    sOutput : Str;
END_VAR

sOutput := Strf.Padding(sInput, 5, 3, '_');
// sOutput = '_____Padding___'

sOutput := Strf.Padding(sInput, 3);
// sOutput = '___Padding'

sOutput := Strf.SimpleTime(tInput, 'S', 'M');
// sOutput = '00m 05s'
```

# Summary

- `Strb` - String builder.
- `Strf` - A collection of string formatting functions.
- `Str` - Alias for `String(255)` .
- `Ch` - Alias for `String(1)` .

---

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Entities-and-Components">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Strings">Next &gt;</a>
</p>