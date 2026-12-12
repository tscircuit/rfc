# Measurements for PCB transient channel simulation, and DDR3 timing helpers

## Summary

`<simulation.measurement>` computes one number from the waveforms of a
`<simulation.pcbtransientchannelsimulation>`, with a TypeScript function. It
is the measurement element of the
[analog simulation RFC](./2026-07-20-analog-simulation-analyses-and-parameter-sweeps.md)
(`<analog.measurement>`), applied to channel waveforms.

DDR3 timing (eye margin, setup, hold and strobe crossing) is computed by a
separate package of plain functions, called from `measureFn`. JEDEC tables
stay out of props, core, Circuit JSON and the pipeline.

```tsx
import { simulation } from "@tscircuit/core"
import { ddr3WriteSetupMarginPs } from "@tscircuit/ddr3-timing"

<simulation.pcbtransientchannelsimulation name="WRITE" bitRate="1066Mbps">
  <simulation.pcbchannel name="DQS" driverRef={...} receiverRef={...} pattern="clock" offset="0.5UI" />
  <simulation.pcbchannel name="DQ0" driverRef={...} receiverRef={...} />
  <simulation.measurement
    name="DQ0_SETUP_MARGIN"
    unit="ps"
    measureFn={({ getReceiverWaveform }) =>
      ddr3WriteSetupMarginPs({
        data: getReceiverWaveform({ channelName: "DQ0" }),
        strobe: getReceiverWaveform({ channelName: "DQS" }),
        bitRateBps: 1066e6,
      })}
  />
</simulation.pcbtransientchannelsimulation>
```

## Motivation

The PCB transient channel simulation RFC returns waveforms only. Its
alternatives section rejects built-in eye, crosstalk and timing
measurements, because they can be derived from waveforms and the simulation
stays small. It lists DDR/JEDEC validation as outside its scope.

That leaves every user to write the same post-processing. To sign off a DDR3
byte lane, a user has to:

- find the strobe's differential crossings;
- sample each data waveform at those crossings against the AC and DC
  thresholds around VREF;
- measure setup and hold from the threshold crossings to the strobe crossing;
- compare them with the JEDEC limits for the speed bin;
- check where the strobe crosses relative to VDDQ/2.

Each step has choices that change the answer: which crossings to skip at
startup, which threshold applies at which speed, and how to subtract the
DRAM's own output timing on reads. On an eight-layer DDR3-1066 board this was
done with a local script, outside tscircuit, and its results could not be
saved with the board or reviewed.

This RFC keeps the simulation waveform-only and adds two things beside it:

- a generic measurement element, so results are computed and stored with the
  board;
- a small DDR3 package that does the JEDEC arithmetic once, with tests.

## `<simulation.measurement>`

`<simulation.measurement>` is nested directly in
`<simulation.pcbtransientchannelsimulation>`. Its function runs once, after
the block's waveforms exist, and returns one finite number in `unit`.

| Prop | Type | Default | Meaning |
| --- | --- | --- | --- |
| `name` | `string` | required | Unique within its block. |
| `unit` | `string` | required | Unit of the returned number, for display. |
| `measureFn` | `(context) => number` | required | Computes the value from the block's waveforms. |

The callback interface is:

```ts
interface ChannelWaveform {
  timestampsMs: readonly number[]
  /** Volts, at each timestamp. */
  values: readonly number[]
}

interface PcbTransientChannelMeasurementContext {
  /** The far-end waveform of a channel. P − N for a differential channel. */
  getReceiverWaveform: (params: {
    channelName: string
    /** Required when the channel has more than one receiver. */
    receiverRef?: string
  }) => ChannelWaveform
  /** The near-end waveform of a quiet channel, at its driver. */
  getDriverWaveform: (params: { channelName: string }) => ChannelWaveform
}
```

Both functions read the block's own waveform records and never return
Circuit JSON. They throw when the channel is not in the block, when
`receiverRef` is missing for a multi-receiver channel, or when a driver
waveform is requested for a switching channel. Waveforms are exactly the
recorded ones: if the block records receivers at the die, so does
`getReceiverWaveform`.

The function's TypeScript source is not serialized. A measurement that
throws, or returns a value that is not finite, fails the block with the
measurement's name in the error.

## Circuit JSON

Each measurement emits one `simulation_measurement_result`, the record the
analog simulation RFC defines, linked to the transient channel simulation:

```json
{
  "type": "simulation_measurement_result",
  "simulation_measurement_result_id": "simulation_measurement_result_dq0_setup",
  "simulation_pcb_transient_channel_simulation_id": "simulation_pcb_transient_channel_simulation_write",
  "name": "DQ0_SETUP_MARGIN",
  "measurement_values": [378],
  "measurement_unit": "ps"
}
```

A transient channel simulation has no parameter sweep, so
`measurement_values` has one value and the coordinate sets are omitted. The
record carries exactly one of `simulation_experiment_id` and
`simulation_pcb_transient_channel_simulation_id`.

## DDR3 timing package

A separate package, `@tscircuit/ddr3-timing`, exports plain functions over
`ChannelWaveform`s. It has no dependency on core or the pipeline, so it can
also run on exported CSV.

| Function | Returns |
| --- | --- |
| `ddr3StrobeCrossingsMs({ strobe })` | times where `P − N` crosses zero, after the startup bits |
| `ddr3EyeMarginMv({ data, strobe, bitRateBps, vrefV })` | the smallest distance beyond the AC threshold of any data sample at a strobe crossing; negative means a sample inside the threshold |
| `ddr3WriteSetupMarginPs({ data, strobe, bitRateBps, vrefV })` | the smallest setup time to the AC threshold, minus `tDS(base)` |
| `ddr3WriteHoldMarginPs({ data, strobe, bitRateBps, vrefV })` | the smallest hold time from the DC threshold, minus `tDH(base)` |
| `ddr3ReadSetupMarginPs({ data, strobe, bitRateBps, vrefV })` | the smallest setup time at the controller, minus the DRAM's `tDQSQ` |
| `ddr3ReadHoldMarginPs({ data, strobe, bitRateBps, vrefV })` | the smallest hold time at the controller, minus the DRAM's `tHP − tQH` |
| `ddr3StrobeCrossingOffsetMv({ strobeP, strobeN, vddqV })` | the largest distance of the P/N single-ended crossing from VDDQ/2 |

`vrefV` defaults to 0.75 V and `vddqV` to 1.5 V. `bitRateBps` selects the
JEDEC speed bin (DDR3-800, 1066, 1333 or 1600); any other rate is an error. Limits come from JESD79-3: for example, DDR3-1066 uses AC175/DC100
thresholds, `tDS(base)` 25 ps, `tDH(base)` 100 ps, `tDQSQ` 150 ps and
`tQH` 0.38 tCK. Write margins are what the DRAM requires. Read margins are
what is left for the controller after the DRAM's own output timing; the
controller's requirement is in its datasheet, not JEDEC.

`ddr3StrobeCrossingOffsetMv` needs the strobe legs separately, which a
differential channel does not record today. See open question 1.

The first version applies the base limits at the JEDEC reference slew rates
(1 V/ns data, 2 V/ns strobe) and does not derate for other slew rates. Each
margin function's documentation says so.

## Diagnostics

| Condition | Error |
| --- | --- |
| Measurement name repeated in a block | `Block "WRITE" has two measurements named "DQ0_SETUP_MARGIN".` |
| Unknown channel | `Measurement "DQ0_SETUP_MARGIN": block "WRITE" has no channel "DQ9".` |
| Multi-receiver channel without `receiverRef` | `Measurement "ADDR_EYE": channel "A0" has 2 receivers; pass receiverRef.` |
| Driver waveform of a switching channel | `Measurement "D1_NEXT": channel "D1" is switching and has no near-end waveform.` |
| Function throws or returns a non-finite value | `Measurement "DQ0_SETUP_MARGIN" failed: <message>.` |
| Unsupported DDR3 bit rate (package) | `1000000000 bit/s is not a DDR3 speed bin.` |

## Implementation

1. **props:** `simulation.measurement` with `name`, `unit` and `measureFn`.
2. **circuit-json:** `simulation_measurement_result` gains the optional
   `simulation_pcb_transient_channel_simulation_id`, exclusive with
   `simulation_experiment_id`.
3. **core:** collect measurement children of each transient channel
   simulation and keep their functions out of Circuit JSON.
4. **signal-integrity-pipeline:** after a block's waveforms are recorded, run
   its measurement functions with the context above and emit their results.
5. **ddr3-timing:** a new package with the functions above and tests on
   recorded waveforms.

## Alternatives considered

- **A `<simulation.ddr3bytelanecheck>` element.** Rejected: it puts JEDEC
  tables and DDR concepts (strobe, byte lane, speed bin) into props, core and
  Circuit JSON, and the next memory type would need another element.
- **DDR3 checks inside the pipeline.** Rejected by the transient simulation
  RFC: measurements derived from waveforms stay outside the simulation.
- **Only exporting waveforms.** This is today's state. Every user re-derives
  the same numbers in local scripts, and the results are not stored with the
  board.

## Open questions

1. Should differential channels optionally keep their P and N leg waveforms,
   so the strobe crossing offset can be measured in the same block?
2. Should the DDR3 package apply JEDEC slew-rate derating in its first
   version?
3. Package name: `@tscircuit/ddr3-timing`, or a broader `@tscircuit/ddr-timing`
   with DDR4 later?
