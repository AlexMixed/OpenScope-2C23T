# Legacy capture density and AUTO sync status

This change builds on [Legacy DDS3](legacy-dds3.md). It raises the capture rate on 1 and 2 ms/div for Legacy and keeps the existing LCD renderer, including the minimum and maximum of the captured samples contributing to each pixel column.

| Timebase | Effective rate with 40–50 MHz ADC clocks |
|---|---:|
| 1 ms/div | 115–144 kS/s |
| 2 ms/div | 58–72 kS/s |

The 12-division visible window contains 1382–1727 samples out of 2048 per channel. The firmware labels an accepted AUTO Y–T frame without a confirmed trigger lock as amber `UNSYNC`. A change in sync status refreshes the scale bar along with the waveform.

## Bench verification

The FNIRSI 2C23T Legacy and a Hantek DSO5102P monitored the same 9.990 kHz DDS sawtooth. CH1 on the FNIRSI used 1 V/div with a rising edge in AUTO. The Hantek front panel showed 9.990 kHz. The Hantek numerical traces, exported at 2 ms/div, yielded approximately 10.000 kHz.

| Test | DDS3 | DDS3-SCOPE2 |
|---|---:|---:|
| FNIRSI frequency, 1 ms/div, 0 V | 8862–8973 Hz | 9990 Hz |
| FNIRSI frequency, 2 ms/div, 0 V | 7482 Hz | 9989 Hz |
| FNIRSI frequency, 1 and 2 ms/div, +1.5 V | 6987–9011 Hz across both settings | 9989–9990 Hz |
| Largest phase step at 2 ms/div, +1.5 V | 36% of a period | 15% of a period |

At 2 ms/div and 0 V, the span of the 40-column moving average of the waveform envelope midpoint was 4.85 px in one SCOPE1 screenshot and 0.93–1.12 px in two SCOPE2 screenshots. This metric describes variations across those LCD screenshots. The 300-point CDC trace is separately resampled and carries the phase evidence. At 1 ms/div, residual phase jumps were observed.

The full host suite passed for Legacy and HW4. The Legacy application image was checked against its flash layout, installed, and identified as `v2026.12.6-DDS3-SCOPE2` over CDC. A final spot check at 100 µs/div yielded 48 complete CH1 frames with 9989–9990 Hz reported by FNIRSI and three traces near 10.000 kHz on Hantek.

The reported cold-start [Waiting for trigger](legacy-trigger-wait.md) issue remains open and separate from this patch.
