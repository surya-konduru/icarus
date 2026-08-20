# Fault Injection

## Injected Fault

The telemetry ring-buffer cursor is deliberately allowed to increment
past the end of the fixed-size telemetry queue without wraparound.

This restores the original fault condition in
`src/drivers/telemetry_ingest.c`.

## Predicted Crash Tick

**Predicted crash tick: 1026**

The queue contains 1024 telemetry slots indexed from 0 through 1023.
The injected fault allows `telemetry_cursor` to advance beyond the final
valid slot. Continued telemetry processing eventually causes an invalid
memory access.

## Verification

The injected fault was reproduced under GDB. The failure was observed
at tick 1026 as a segmentation fault in the scheduler.
