# Math

## Copy-Paste Comments

Full snippet set: [Comment Snippets - Math](../comment-snippets.md#math).

```iecst
// Numeric helper namespace.
PROGRAM Math

// Scales rX from input range to output range; returns 0 when input span is 0.
METHOD LinearScale : LREAL
VAR_INPUT
    rX: LREAL; // Input value.
    rMinX: LREAL; // Input range minimum.
    rMaxX: LREAL; // Input range maximum.
    rMinY: LREAL := 0; // Output range minimum.
    rMaxY: LREAL := 1; // Output range maximum.
END_VAR

// Low-pass coefficient from cutoff frequency; clamped to 0..1.
METHOD FreqCutoffCoef : LREAL
VAR_INPUT
    rCutoffHz: LREAL; // Cutoff frequency in Hz.
    rDeltaTime: LREAL; // Sample time in seconds.
END_VAR
```

## `PROGRAM Math`

```iecst
PROGRAM Math
```

```iecst
(*
Provides common numeric helpers for scaling, filtering, smoothing, random values, and decimal-place rounding.
*)
```

## Methods

```iecst
METHOD LinearScale : LREAL
VAR_INPUT
    rX     : LREAL;
    rMinX  : LREAL;
    rMaxX  : LREAL;
    rMinY  : LREAL := 0;
    rMaxY  : LREAL := 1;
END_VAR
```

Scales `rX` from one numeric range into another. Returns `0` when `rMaxX - rMinX = 0`.

```iecst
METHOD LowPassFilter : LREAL
VAR_INPUT
    rX           : LREAL;
    rPrvY        : LREAL;
    rCoefficient : LREAL;
END_VAR
```

Applies a first-order low-pass filter: `Yt = Xt * Coeff + Y(t-1) * (1 - Coeff)`.

```iecst
METHOD ExptDecay : LREAL
VAR_INPUT
    rBlendFactor : LREAL;
    rDeltaTime   : LREAL := 0.01;
END_VAR
```

Returns a time-compensated smoothing coefficient using `Alpha = 1 - (1 - B)^dt`.

```iecst
METHOD FreqCutoffCoef : LREAL
VAR_INPUT
    rCutoffHz  : LREAL;
    rDeltaTime : LREAL;
END_VAR
```

Returns a first-order low-pass coefficient from cutoff frequency and sample time using `Alpha = 1 - exp(-2 * pi * Fc * dt)`.

```iecst
METHOD Random : LREAL
```

Returns a pseudo-random `LREAL` value using `Tc2_System.DRAND` and an internal incrementing seed.

```iecst
METHOD Round : LREAL
VAR_INPUT
    rValue: LREAL;
    nPosition: SINT;
END_VAR
```

Rounds a value at the requested decimal position.

## Example

```iecst
rCoeff := Math.FreqCutoffCoef(rCutoffHz := 10.0, rDeltaTime := GetTaskCycleTime(_TaskInfo));
rFiltered := Math.LowPassFilter(rX := rInput, rPrvY := rFiltered, rCoefficient := rCoeff);
```
