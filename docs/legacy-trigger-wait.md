# Separate issue: Legacy scope can remain on “Waiting for trigger” at power-on

## Report

On the first physical power-on, a FNIRSI 2C23T Legacy reportedly stayed on **Waiting for trigger** and displayed no acquisition. The trigger settings and presence of an input signal at the time were not captured. The cold-start symptom has not been reproduced. Its relationship to the DDS fixes remains unconfirmed.

## Code path to investigate

The message means the UI has no valid displayed frame while the FPGA is initialized. In NORMAL or SINGLE, waiting can be expected until an input crosses the configured level in the selected direction. In Legacy AUTO block acquisition, the timeout switches to a single forced acquisition. If that acquisition never asserts FPGA READY, the AUTO state remains in the forced phase and the code does not schedule a second attempt in that path.

The next reproduction should record the trigger mode, source, level, timebase, presence of an input, and whether acquisition STOP → RUN restores the trace. READY and SPI activity would distinguish a failed arm or acquisition from a ready buffer that the MCU cannot read.

## What was exercised on DDS3

With AUTO, CH1, rising edge, +0.0 V, 1 ms/div and 1 V/div, three warm entries into scope mode produced:

| Condition | First matching CH1 USB frame after command acknowledgment |
|---|---:|
| 5 kHz present when entering SCOPE | 173–263 ms |
| DDS output disabled when entering SCOPE | 791–792 ms, steady level |
| DDS output enabled again while in SCOPE | 672–685 ms, periodic signal |

These results describe warm mode transitions. Cold-start reproduction remains open.
