# Math

## `PROGRAM Math`

```iecst
// Numeric helper namespace.
PROGRAM Math
```

Methods:

- `LinearScale` - scales `rX`; returns `0` when input span is `0`.
- `LowPassFilter` - first-order filter output.
- `ExptDecay` - time-compensated smoothing coefficient clamped to `0..1`.
- `FreqCutoffCoef` - low-pass coefficient from cutoff frequency, clamped to `0..1`.
- `Random` - returns pseudo-random `LREAL`.
- `Round` - rounds `rValue` at decimal position `nPosition`.

Example:

```iecst
rCoeff := Math.FreqCutoffCoef(rCutoffHz := 10.0, rDeltaTime := GetTaskCycleTime(_TaskInfo));
rFiltered := Math.LowPassFilter(rX := rInput, rPrvY := rFiltered, rCoefficient := rCoeff);
```

