# Legacy DDS3 fixes and bench verification

DDS3 was tested on a FNIRSI 2C23T PCB V0.3 (<HW4.0), using the v2026.12.6 release as its base.

## SPI byte completion

The Legacy SPI write waited for the bus to become idle after writing the data register. If the byte was still queued, the busy flag could already be clear and the firmware could release chip select before the byte was sent. The write now waits for the transmit data register to become empty (TDBE), then for the busy flag (BF) to clear. This matches the byte-write sequence in the stock 2.0.1 binary. The regression test holds the mock byte in the transmit register before starting the shift and checks that chip select stays asserted until completion.

With DDS1, the stress sequence produced four frequency mismatches in 72 points. For example, a 9 kHz request left the output near 8 kHz on both instruments. The software timing race is reproducible in the register model. The bench test measured the analog output and did not probe the physical SPI lines.

## Frequency retention after waveform-table updates

On Legacy, an update that reloads only the waveform table now reapplies the current DDS tuning word. With DDS2, changing the square-wave amplitude from 2.0 V to 0.2 V changed the measured frequency from 5 kHz to about 4.583 kHz. Forcing a frequency write recovered the output without stopping the generator. With DDS3, the same amplitude change measured 5000.00 Hz. The regression test models a table write disturbing the tuning word and checks that the firmware restores it. Neither change affects the HW4 FPGA transport.

## Verification

Hantek CH1 and FNIRSI CH1 independently observed DDS OUT. The FNIRSI scope was in RUN during the sweeps. Frequency points below use a 0.5% tolerance against the commanded value.

| Check | DDS3 result |
|---|---|
| 1–10 kHz in 1 kHz steps, sine, square and triangle | 30/30 points, five Hantek traces per point |
| Repeated transitions with 30, 180 and 370 ms dwells | 72/72 points, two Hantek traces per point |
| Square-wave amplitude change, 2.0 V → 0.2 V, target 5 kHz | 5000.00 Hz median across five traces |
| RUN → STOP → RUN at 5 kHz and 0.2 V | 5000.12 Hz → no stable periodic output (24 mVpp residual) → 5000.16 Hz |
| OpenScope host tests | Full suite passed with Clang 19.1.7 and address/undefined-behavior sanitizers |

The Legacy image built for app base `0x08008000`. The instrument reported `$VER,v2026.12.6-DDS3,<HW4.0` after installation.

The cold-start **Waiting for trigger** report is tracked separately. [Scope startup investigation](legacy-trigger-wait.md)
