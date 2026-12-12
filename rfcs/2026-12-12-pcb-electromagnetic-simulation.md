# PCB electromagnetic simulation in TSX

## Summary

Let a designer describe a repeatable field measurement on a routed board.
Keep the board reusable. Put missing construction data, idealizations, drive
conditions and probes in a separate experiment. **Infer only what follows
from the inputs.** If two physically different experiments fit the same
description, ask for the missing information before running either one.

This is a proposed API. The first milestone covers linear, single-frequency
tests of a full, bare PCB in free space. It answers a question like this one
for a NEMA17 motor controller:

> If I impose 1 V peak between the driver's VMA and exposed pad footprints
> at 100 MHz, what electric field do I get 2 mm above VMA?

The pads identify contacts. They tell us neither the supply impedance nor
the switching current of a running motor driver. The test works even with
the driver removed. Its result must be labelled as a driven bare-board test.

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
    <simulation.idealacvoltagesource
      positive=".DRIVER > .VMA"
      negative=".DRIVER > .EP"
      peakVoltage="1V"
      frequency="100MHz"
    />
    <simulation.electricfieldprobe above=".DRIVER > .VMA" height="2mm" />
  </simulation.pcbelectromagneticsimulation>
)
```

The root binds exactly one board. The two explicit model choices matter:

- `bareboard` retains routed conductors, plating and the declared material
  layers. All component pads are unpopulated. Even decoupling capacitors
  are absent. No motor, harness or package is included.
- `freespace` places that board in unbounded vacuum with outgoing radiation.
  There is no fixture, ground table or enclosure.

The ideal sinusoidal source fixes the voltage difference across its contacts.
There is no series resistor to guess. The positive terminal sets the sign
and the single drive defines the phase reference. Each selector must resolve
to one physical pad. Use a localized lumped feed along the straight segment
between exposed pad centers. Reject an obstructed feed or a shorted pair.
Record the feed geometry so that two runs use the same excitation.

The point probe takes x and y from the pad center. Height is measured
outwards from the top surface of the declared stackup, in board coordinates.
The single drive fixes the frequency. Return the three complex peak E
components in V/m using the exp(+iωt) convention. No monitor name, supply
alias, frequency range or pulse is needed.

## When the design only contains layout

For a hypothetical two-layer version of the same layout, supply the missing
construction alongside the experiment. This example explicitly chooses a
smooth, nonmagnetic board without solder mask and measures a field map.
The dimensions and material values are example inputs, never library defaults.

```tsx
import { simulation } from "@tscircuit/core"
import MotorController from "./index.circuit"

const copper = { thickness: "35um", conductivity: "58MS/m" }

export default () => (
  <simulation.pcbelectromagneticsimulation name="VMA near-field map">
    <MotorController />
    <simulation.bareboard />
    <simulation.freespace />
    <simulation.stackup platedHoleCopperThickness="20um">
      <simulation.copperlayer layer="top" {...copper} />
      <simulation.dielectriclayer
        thickness="1.53mm"
        relativePermittivity={4.2}
        lossTangent={0.018}
        atFrequency="100MHz"
      />
      <simulation.copperlayer layer="bottom" {...copper} />
    </simulation.stackup>
    <simulation.idealacvoltagesource
      positive=".DRIVER > .VMA"
      negative=".DRIVER > .EP"
      peakVoltage="1V"
      frequency="100MHz"
    />
    <simulation.fieldplane
      height="2mm"
      overBoardBounds
      sampleSpacing="0.5mm"
      quantities={["E", "H"]}
    />
  </simulation.pcbelectromagneticsimulation>
)
```

Layer order is top to bottom. This stack totals 1.60 mm. The stack describes
all physical layers for this experiment. Omission of mask from an explicitly
complete stack means no mask. Missing construction on an imported board
means unknown. The first milestone supports smooth conductors and linear,
isotropic, nonmagnetic materials only. Report those restrictions in the
resolved model and reject incompatible data.

The plane covers the board's x/y bounding box, starting at its minimum x
and y and stepping by the requested spacing while inside the bounds.
Return complex E in V/m and H in A/m at each point. Changing sample spacing
changes the requested output points. It must never crop the board or set
the internal mesh.

A reusable TSX component can return the same stack for several experiments.
Prefer adding verified construction to the board once it is known. An
experiment-local stack never changes fabrication output.

## Resolution and validation

1. Resolve one routed board, its outline, copper and physical contacts.
   Preserve the board's coordinate system. Fail on incomplete routing,
   unsupported geometry or ambiguous contacts instead of dropping them.
2. Read confirmed construction. Preserve whether each value came from
   explicit board input, a referenced material definition or experiment
   TSX. Schema-generated values are unconfirmed. For legacy JSON where
   provenance was lost, require explicit construction or confirmation
   before relying on ambiguous values.
3. Match the experiment stack against routed layer names and confirmed
   board properties. Reject conflicts. For example, an inner-layer trace
   rules out the two-layer example even if the total thickness matches.
   Do not silently replace known construction. Require barrel thickness
   when plated holes exist and material data at the requested frequency.
4. Require explicit population, surroundings, drive and observation.
   Resolve all independent errors together. A missing value is different
   from a deliberate idealization such as zero dielectric loss.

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
  "ideal_ac_voltage_source": {
    "positive_pcb_smtpad_id": "pad_vma",
    "negative_pcb_smtpad_id": "pad_ep",
    "peak_voltage_v": 1,
    "frequency_hz": 100000000
  },
  "electric_field_probe": {
    "above_pcb_smtpad_id": "pad_vma",
    "height_mm": 2
  }
}
```

Pad references plus the feed convention define the segment. For a plane,
replace the point probe with `field_plane` containing `height_mm`,
`over_board_bounds`, `sample_spacing_mm` and `quantities`. An experiment-local
stack serializes using the existing stackup layer shape, scoped to the
experiment snapshot. Keep a source map for diagnostics and provenance.
Physical IDs must suffice for replay without re-evaluating TSX selectors.

The TSX and serialized experiment contain only physical inputs and requested
measurements. Execution selects numerical methods, mesh refinement and
outer computational boundaries separately. Record achieved convergence
and any unresolved errors with the run. A failed accuracy check must remain
visible even if a field map can be drawn.

## Scope and extensions

- **Full board.** Automatic refinement around vias, gaps and feed contacts
  is allowed. Automatically deleting distant copper can change return
  currents and radiation. A future reduced model must explicitly describe
  the cut and what terminates each severed conductor.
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

Use TSX fixtures for both examples. Check that an equivalent explicit and
board-provided stack resolve to the same physical model, that changing probe
spacing leaves all copper intact, and that missing material data, ambiguous
contacts and incompatible stacks prevent execution. Round-trip the resolved
experiment without numerical settings. For numerical qualification, double
the drive on a linear fixture and check that the complex fields double,
then compare against an independent reference across mesh refinements.

Should stackup TSX be shared directly with the board API from day one?
Should the initial release also allow explicit lumped loads across pad
pairs so designers can compare a bare layout with fitted bypass capacitors?
