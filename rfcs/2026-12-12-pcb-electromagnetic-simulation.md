# PCB electromagnetic simulation in TSX

## Summary

Let a designer describe a repeatable field measurement on a routed board.
Keep the board reusable. Put missing construction data, idealizations, drive
conditions and probes in a separate experiment. **No physical defaults.** Require explicit test
choices and verified physical facts. Derive only unique consequences of
those inputs. If two physically different experiments fit the same
description, ask for the missing information before running either one.

This is a proposed API. The first milestone covers linear, single-frequency
tests of a full, bare PCB in free space. It answers a question like this one
for a NEMA17 motor controller:

> If I impose 1 V peak between the driver's VMA and exposed pad footprints
> at 100 MHz, what electric field do I get 2 mm above VMA?

The pads identify contacts. They tell us neither the supply impedance nor
the switching current of a running motor driver. The test works even with
the driver removed. Its result must be labelled as a driven bare-board test.

## Three independent locations

| Question | Required TSX | What it controls |
| --- | --- | --- |
| Where do we inject the signal? | `positive`, `negative`, `nearestPadEdges` on the source | Two contacts and the physical feed segment |
| Which copper participates? | `<simulation.region fullBoard />` | The complete routed board, including remote return paths |
| Where do we observe it? | A point probe or field plane with explicit placement | The positions where fields are reported |

The designer chooses the test. A name like VMA, proximity to a capacitor,
or a ground pin hint cannot identify the dominant noise source or choose
a return terminal. A single experiment can drive the motor driver, keep
the entire board and measure above a different component.

## What the board tells us today

- [pcb_board](https://github.com/tscircuit/circuit-json/blob/bfbb66615c09e893ca594af97a4988424d6fe68c/src/pcb/pcb_board.ts)
  can supply an outline, but parsing can also supply 1.4 mm, four layers
  and FR-4 when the author supplied none of those. Even a confirmed total
  thickness does not locate the inner copper.
- [pcb_stackup](https://github.com/tscircuit/circuit-json/blob/bfbb66615c09e893ca594af97a4988424d6fe68c/src/pcb/pcb_stackup.ts)
  describes ordered layers. Conductivity, barrel plating, dielectric
  permittivity, loss tangent and measurement frequency can be absent.
  A laminate name alone cannot fill these gaps.
- Routed traces, pours, pads, holes and vias describe physical geometry.
  A netlist alone cannot locate a return path. A component footprint does
  not describe the impedance between its pads.

Follow the [return-current experiment](https://github.com/tscircuit/props/blob/1d42f9a4c23e694876b8fc1fae4a5bef3e3e3096/docs/pcb-return-current-simulation.md)
and [channel simulation RFC](./2026-11-08-pcb-transient-channel-simulation.md)
by using the `simulation` namespace and resolving selectors after routing.
Rendering TSX only declares the experiment.

## Smallest experiment with a characterized board

The examples use illustrative test inputs. They make no claim about the
actual controller's construction. Assume the board in this first example
already carries a complete, confirmed stackup valid at 100 MHz.

```tsx
import { simulation } from "@tscircuit/core"
import MotorController from "./index.circuit"

export default () => (
  <simulation.pcbelectromagneticsimulation name="VMA field at 100 MHz">
    <MotorController />
    <simulation.bareboard />
    <simulation.freespace />
    <simulation.region fullBoard />
    <simulation.idealacvoltagesource
      positive=".DRIVER > .VMA"
      negative=".DRIVER > .EP"
      nearestPadEdges
      peakVoltage="1V"
      frequency="100MHz"
    />
    <simulation.electricfieldprobe above=".DRIVER > .VMA" height="2mm" />
  </simulation.pcbelectromagneticsimulation>
)
```

The root binds exactly one board. Population and surroundings are explicit:

- `bareboard` retains routed conductors, plating and the declared material
  layers. All component pads are unpopulated. Even decoupling capacitors
  are absent. No motor, harness or package is included.
- `freespace` places that board in unbounded vacuum with outgoing radiation.
  There is no fixture, ground table or enclosure.

The ideal sinusoidal source fixes the voltage difference across its contacts.
There is no series resistor to guess. The positive terminal sets the sign
and the single drive defines the phase reference. Each selector must resolve
to one physical pad. The required `nearestPadEdges` flag requests the
unique shortest straight segment between exposed coplanar pad boundaries.
Resolve rotation, mask openings and actual pad shapes first. Reject ties,
overlap, shorted contacts, missing exposure data or an intervening conductor.
Never fall back to pad centers or pick the first match.

For example, the NEMA17 layout has a rotated pill at VMA (pin 4) and a
rectangle at EP (pin 29). In the layout's x/y coordinates, the center line
clips AOUT1 (pin 5). The facing edges give a candidate segment from
(6.3000087, −14.025078) to (5.8501239, −14.025078) mm. The gap is
0.4498848 mm. This is a geometry calculation, not proof of the actual
stackup, operating conditions or a clear feed through all geometry.

The point probe takes x and y from the pad center. Height is measured
outwards from the top surface of the declared stackup, in board coordinates.
The single drive fixes the frequency. Return the three complex peak E
components in V/m using the exp(+iωt) convention. No monitor name, supply
alias, frequency range or pulse is needed.

## When the design only contains layout

The four-layer layout needs a verified construction record. Pass it as a
required input. A material lookup by name, nominal catalog values or an
empty layer list cannot satisfy this contract.

```tsx
import { simulation } from "@tscircuit/core"
import MotorController from "./index.circuit"
import type { VerifiedStackup } from "./construction"

export default function FieldMap({ stack }: { stack: VerifiedStackup }) {
  return (
    <simulation.pcbelectromagneticsimulation name="VMA near-field map">
      <MotorController />
      <simulation.bareboard />
      <simulation.freespace />
      <simulation.region fullBoard />
      <simulation.stackup
        layers={stack.layers}
        platedHoleCopperThickness={stack.plating}
        solderMask={stack.mask}
        evidence={stack.evidence}
      />
      <simulation.idealacvoltagesource
        positive=".DRIVER > .VMA"
        negative=".DRIVER > .EP"
        nearestPadEdges
        peakVoltage="1V"
        frequency="100MHz"
      />
      <simulation.fieldplane
        aboveBoard="2mm"
        overBoardBounds
        sampleSpacing="0.5mm"
        quantities={["E", "H"]}
      />
    </simulation.pcbelectromagneticsimulation>
  )
}
```

`VerifiedStackup` denotes project-supplied construction with evidence for
each property. A type name alone grants no trust. Validate the ordered
conductors (top, inner1, inner2, bottom), intervening dielectrics, thicknesses,
conductivities, permittivities, losses, frequency applicability and plating.
For each face require either documented mask construction and openings or
an explicit declaration of no mask. Missing mask information is unknown.
The first milestone requires documented compatibility with smooth conductors
and linear, isotropic, nonmagnetic media or an explicit idealized experiment
declaring those choices. Never infer compatibility from a material name.

The plane covers the board's x/y bounding box, starting at its minimum x
and y and stepping by the requested spacing while inside the bounds.
Return complex E in V/m and H in A/m at each point. Changing sample spacing
changes the requested output points. It must never crop the board or set
the internal mesh.

A reusable TSX component can return the same stack for several experiments.
Prefer adding verified construction to the board once it is known. An
experiment-local stack never changes fabrication output.

## Full board, local region and observation window

Exactly one region is required. Omitting the region is an error. Only
`fullBoard` is executable in the first milestone. To sample a smaller area
without removing any copper, replace the field plane above with this one:

```tsx
<simulation.fieldplane
  center=".DRIVER"
  width="15mm"
  height="15mm"
  aboveBoard="2mm"
  sampleSpacing="0.5mm"
  quantities={["E", "H"]}
/>
```

Here `center` resolves to the unique PCB component placement origin,
with axes parallel to the board. Use either `overBoardBounds` or explicit
center and dimensions. In both forms `aboveBoard` is the vertical offset.

A future reduced model could instead replace the **region**:

```tsx
<simulation.region center=".DRIVER" width="15mm" height="15mm" />
```

This selects the indicated x/y rectangle through the stack. The rectangle
alone is insufficient to execute. Require explicit treatment of every
severed conductor and cut surface, including planes, and reject excluded
contacts. Never assume an open circuit, ground or a termination resistance.
An automatic crop may be offered as a preview only. It cannot change the
experiment or appear in `derived` as a physical fact. Mesh refinement and
view zoom must preserve the declared region.

## What counts as known?

- **Specified** values define the experiment. For example, the author
  requests 1 V peak at 100 MHz. That does not establish a property of
  the real driver. These values have no fallback when omitted.
- **Verified** facts require traceable evidence for the exact board
  revision, field, units and operating conditions. Preserve the immutable
  source reference and field path. A populated JSON field alone is
  insufficient if parsing could have inserted it. Reject untraceable
  legacy values, conflicts and evidence from a different revision.
- **Derived** values follow uniquely from those inputs by a documented
  deterministic rule. Every dependency must itself satisfy these rules.
  A repeatable heuristic is still a guess. Confidence scores, web searches,
  typical values and the most likely interpretation never qualify.

Certainty applies to what the evidence establishes. A tolerance interval
does not establish its midpoint as an exact physical value. If an exact
input is required and only a range is known, stop. Never invent precision.
An explicit hypothetical test must stay labeled as such.

Validate the full dependency graph before execution. Reject missing,
ambiguous, contradictory, circular or unverifiable inputs together with
their field paths. Do not drop failed geometry, assume absent components,
or run a partial experiment. The editor may still show diagnostics.

For example, a layout with no material data and two pads matching EP should
produce actionable diagnostics before execution:

```text
VMA field at 100 MHz
  Board: missing physical stackup. Supply simulation.stackup or a confirmed pcb_stackup.
  Negative contact: .DRIVER > .EP matches two pads. Select one physical pad.
```

## Serialized experiment

Extend [simulation_experiment](https://github.com/tscircuit/circuit-json/blob/bfbb66615c09e893ca594af97a4988424d6fe68c/src/simulation/simulation_experiment.ts)
with `experiment_type: "pcb_electromagnetic"`. Associate a proposed
`simulation_pcb_electromagnetic` record by experiment ID. Below is the
resolved portion of the first example, with illustrative IDs. The referenced
board, pads and stackup travel with the experiment in the same immutable
Circuit JSON snapshot.

```json
{
  "type": "simulation_pcb_electromagnetic",
  "simulation_experiment_id": "experiment_1",
  "pcb_board_id": "board_1",
  "pcb_stackup_id": "stack_1",
  "bare_board": true,
  "free_space": true,
  "region": { "full_board": true },
  "ideal_ac_voltage_source": {
    "positive_pcb_smtpad_id": "pad_vma",
    "negative_pcb_smtpad_id": "pad_ep",
    "nearest_pad_edges": true,
    "peak_voltage_v": 1,
    "frequency_hz": 100000000
  },
  "electric_field_probe": {
    "above_pcb_smtpad_id": "pad_vma",
    "height_mm": 2
  },
  "derived": {
    "feed_segment_xy_mm": {
      "value": [[6.3000087, -14.025078], [5.8501239, -14.025078]],
      "rule": "unique_nearest_exposed_edges_v1",
      "inputs": ["pad_vma", "pad_ep", "board_1", "stack_1", "/ideal_ac_voltage_source/nearest_pad_edges"]
    },
    "probe_xy_mm": {
      "value": [7.165755, -14.025078],
      "rule": "pad_center_xy_v1",
      "inputs": ["/electric_field_probe/above_pcb_smtpad_id", "pad_vma"]
    },
    "probe_frequency_hz": {
      "value": 100000000,
      "rule": "single_drive_frequency_v1",
      "inputs": ["/ideal_ac_voltage_source/frequency_hz"]
    }
  }
}
```

### The required `derived` field

`derived` is a read-only object on the resolved experiment. Emit `{}` if
nothing was derived. Reject user-authored overrides. Each entry contains
the value with units in its key, a versioned rule and every input reference.
Paths beginning with `/` are JSON Pointers into this record. Other references
resolve to records and their supporting evidence in the pinned snapshot.
The example is conditional on verified exposure and a validated feed. Coordinates are
shown to the layout precision. Use the original geometry for validation.

Recompute entries on import and whenever an input changes. Reject stale
or inconsistent entries, unresolved sources and unknown rules before
execution. Never trust cached coordinates. Missing inputs produce errors,
never a guessed value in `derived`. Keep explicit test choices, numerical
settings and calculated simulation results out of this field.

For a plane, replace the point probe with `field_plane` containing `above_board_mm`,
`over_board_bounds` (or center and dimensions), `sample_spacing_mm` and
`quantities`. Derive plane bounds and frequency instead of point coordinates.
An experiment-local
stack serializes using the existing stackup layer shape, scoped to the
experiment snapshot. Keep a source map for diagnostics and provenance.
Physical IDs must suffice for replay without re-evaluating TSX selectors.

The TSX and serialized experiment contain only physical inputs and requested
measurements. Execution selects numerical methods, mesh refinement and
outer computational boundaries separately. Record achieved convergence
and any unresolved errors with the run. A failed accuracy check must remain
visible even if a field map can be drawn.

## Scope and extensions

- **Broadband tests.** Request specific frequencies or a sampling rule.
  A range alone does not determine the samples. A numerical test pulse is
  internal. A user studying a physical pulse must specify its waveform,
  timing and source model.
- **Operating emissions.** A populated controller needs component and load
  models, switching conditions or measured terminal waveforms with returns,
  and the relevant cable and motor geometry. A single VMA test cannot
  predict emissions from the running assembly. A future operating experiment
  should bind those inputs explicitly and report omissions.
- **Radiation measurements.** A field at 3 m needs a position or angular
  sampling and a reference origin. A far-field approximation also needs a
  validity check for the source extent and wavelength. Defer both until
  these measurement contracts are defined.

## Acceptance criteria and review questions

Use TSX fixtures for both examples. Remove the region, mask declaration,
feed rule or material evidence one at a time and assert no run starts.
Reject equal-distance feed candidates, parser defaults, a fabricated
`derived` entry and a cached segment after rotating a pad. Moving the
probe must leave the feed and board geometry unchanged. A valid single
drive must produce exactly its specified probe frequency.

Check that an equivalent explicit and board-provided stack resolve to the same physical model, that changing probe
spacing leaves all copper intact, and that missing material data, ambiguous
contacts and incompatible stacks prevent execution. Round-trip the resolved
experiment without numerical settings. For numerical qualification, double
the drive on a linear fixture and check that the complex fields double,
then compare against an independent reference across mesh refinements.

Should stackup TSX be shared directly with the board API from day one?
Should the initial release also allow explicit lumped loads across pad
pairs so designers can compare a bare layout with fitted bypass capacitors?
