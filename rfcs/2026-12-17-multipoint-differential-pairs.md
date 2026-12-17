# Differential pairs with duplicate contacts at one endpoint

**Draft for discussion.** Extend the [point-to-point rule](./2026-08-05-differential-pairs-must-not-branch.md)
for a connector with two alternative contact pairs. Keep two logical endpoints
and a single coupled run. Require the router to join the duplicate contacts
locally and check the path from each possible entry.

## Example

A USB-C receptacle can expose USB 2.0 data on A6/A7 and B6/B7. Both
orientations must reach the same receiver. The two positive pads need a short
PCB connection, as do the two negative pads. An unrelated test point on D+
is still an extra terminal. See [TI's Type-C guide, figure 14](https://www.ti.com/lit/wp/slyy109b/slyy109b.pdf#page=12).

![Saved top-layer copper with the connector joins enlarged](../assets/2026-12-17-multipoint-differential-pairs/usb-c.svg)

This is a saved-route connectivity example on C165948 with an SOIC-8 standing
in for the receiver. It also exposes a skew failure described below. The
dimensions in this RFC are test inputs, not USB design rules.

## Proposed TSX

Keep the board's existing wiring. Add one optional pair of contact tuples and
a local length bound to `<differentialpair>`. Each row pairs the contacts that
are active together. The same two receiver pin selectors work in either
orientation.

```tsx
<trace from="J1.DP1" to="net.USB_DP" />
<trace from="J1.DP2" to="net.USB_DP" />
<trace from="U1.pin3" to="net.USB_DP" />
<trace from="J1.DM1" to="net.USB_DM" />
<trace from="J1.DM2" to="net.USB_DM" />
<trace from="U1.pin2" to="net.USB_DM" />

<differentialpair
  name="USB"
  positiveConnection=".U1 > .pin3"
  negativeConnection=".U1 > .pin2"
  contactPairs={[
    { positive: "J1.DP1", negative: "J1.DM1" },
    { positive: "J1.DP2", negative: "J1.DM2" },
  ]}
  maxContactJoinLength="3mm"
  pcbTraceGap="0.22mm"
  maxLengthSkew="0.05mm"
/>
```

- In this form each connection selects one remote pin. Each contact selector
  resolves to one distinct port on the same connector instance. The two rows
  are unordered. Swapping rows must preserve the result. Swapping only the
  negative entries changes the electrical orientations.
- Require exactly the two declared contacts and one remote terminal per
  polarity, on two distinct nets in one routing scope and phase. Check any
  known pin roles. Reject missing, shorted, conflicting or extra terminals
  before routing. The declaration never creates electrical connections.
- `maxContactJoinLength` bounds the **entire physical path between the two
  same-polarity contact centers**, separately for each polarity. Require a
  positive distance from the declaration or a component recommendation.
  Reject a bound without contact information. Never assume 3 mm globally.
- Without contact groups, retain existing two-terminal declarations, named
  traces and ordered paths. Do not infer a group from terminal count, proximity
  or DP/DM spelling. A bare three-terminal pin selection remains ambiguous.

For example, report `USB D+ has an extra terminal TP1.pin1 outside J1.DP1,
J1.DP2 and U1.pin3. Remove the tap or describe a separate supported path.`
A failed resolution must stop before creating a partial router constraint.

## What the router must preserve

For each polarity choose a junction J in the connector escape. J can be a
contact pad or a legal point on the local join. The required topology is:

```text
DP1 ─┐                       ┌─ DM1
     J+ ════ U1.pin3         J− ════ U1.pin2
DP2 ─┘                       └─ DM2
```

The two double lines form one coupled run. A contact coincident with its
junction has a zero-length leg. The join must remain connected with the
outgoing run removed. Routing both contacts all the way to U1 and using
U1 as the junction is invalid.

**Permanent edges mean required adjacency.** A router may move a junction,
rip up copper and try another escape. It must retain every leg and both
outgoing paths. Saved copper separately fixes geometry. There is no global
order for routing these edges. An explicit `<trace path>` still imposes
adjacency in written order where supplied. Reject incompatible orders
instead of silently rearranging them.

### Compiler and routing contract

1. **Core and Circuit JSON.** Resolve the pair once, before the current
   [terminal-count check](https://github.com/tscircuit/core/blob/49afb83/lib/components/primitive-components/DifferentialPair_doInitialSourceDesignRuleChecks.ts#L118-L136).
   Keep all source trace IDs. Extend `source_bus.differential_pair` with
   contact tuples of source port IDs, remote positive and negative port IDs
   and the join bound in mm. Retain polarity, gap, skew, uncoupled limit and
   impedance target. A representative source trace cannot identify the run
   by itself. Live and serialized boards must yield identical constraints.
2. **Simple Route JSON.** Carry the resolved tuples and remote endpoints as
   point IDs on the pair, with stable pair and net IDs. Keep the two
   electrical connections intact. Require explicit backend support before
   dispatch. An older backend must report an unsupported constraint.
3. **Topology planning.** Jointly evaluate positive and negative escape
   candidates against pads, keepouts, bound and pair spacing. For each
   candidate emit required edges keyed by pair, polarity and endpoint IDs.
   Give each outgoing run its own stable ID. Record collapsed legs and
   already satisfied edges. Reject conflicting cycles. Seed the residual
   spanning forest with required connectivity and optimize only the
   remaining edges. [Zero-weight edges alone](https://github.com/tscircuit/tscircuit-autorouter/blob/2b586c2/lib/solvers/NetToPointPairsSolver/NetToPointPairsSolver.ts#L175-L263)
   can disappear during cycle removal. Enforce this independently of width.
4. **Routing and cleanup.** Map the two run IDs directly to the coupled
   solver. Preserve their identity through splits, net merging, retries,
   simplification and tuning. Avoid selecting a run by its whole-net alias.
   Keep gap and uncoupled constraints through [post-processing](https://github.com/tscircuit/tscircuit-autorouter/blob/2b586c2/lib/utils/getDifferentialPairsForPostProcessing.ts#L46-L109).
   Local joins need clearance and length checks, with no requirement to
   run parallel to one another. Reject a shortcut that changes required
   topology. Validate fixed routes under the same rules.
5. **Result.** Return per-pair measurements and any fallback reason. A
   known violation fails the requested constraint. If geometry or backend
   support prevents measurement, mark it unverified. Neither result counts
   as a successful differential route.

## Why equal trace lengths can still fail

Build a layer-aware graph of final copper. Split at same-layer contacts,
vias and junctions. Merge coincident segments. For the planar test below,
use pad centers and routed centerlines, splitting at the actual branch
point. A shared segment is traversed only when it lies on the chosen path.
Report ambiguous loops or unsupported pad transitions as unverified.

In the saved example, both local route records measure 2.739 mm and both
outgoing records measure 12.084 mm. The positive records overlap for
0.766 mm leaving DP2. A signal entering DP1 takes the branch directly
instead of going to DP2 and back. Adding the records double-counts that
distance. The negative join approaches DM2 from the other side.

| Entry to receiver | D+ (mm) | D− (mm) | Absolute skew (mm) |
| --- | ---: | ---: | ---: |
| DP1 / DM1 | 13.291 | 14.823 | **1.532** |
| DP2 / DM2 | 12.084 | 12.084 | 0.000 |

Both rows must satisfy `maxLengthSkew`. This fixture must **fail** at
0.05 mm. It is a useful negative test even though connectivity passes.
These numbers describe planar paths. They do not measure propagation delay.

Check the requested edge gap on the coupled section. For each orientation,
count all uncoupled lengths along each active path, including the local
legs and escapes, against any `maxUncoupledLength`. The unused contact leg
still participates in the join bound. Report actual impedance as unverified
without suitable stackup analysis.

## Component generation

First support the explicit form above. Then let a built-in connector or
datasheet describe the same contact tuples using component-local pin IDs
and an external join requirement. Resolve them per instance after wiring.
Generated component TSX need not know the remote component's name.

When both nets have unique remote terminals, lower this metadata to the same
pair as the explicit form. Merge equivalent declarations, let explicit board
constraints override defaults and reject contradictory membership. Ignore
unused power-only ports. Diagnose partial wiring. Preserve actual internal
shorts separately. Never apply this rule to SuperSpeed lanes by analogy.

## Alternatives and scope

- **Ordered paths alone** preserve a chain but force an anchor choice and
  do not identify which contacts are active together. Keep them for
  intentional waypoints. A coupled-start index alone cannot express an
  interior junction.
- **A public required flag on every trace** preserves adjacency but still
  needs orientation metadata and a join bound. Derive the required edges
  from the declaration first. A general graph API can follow independently.
- **Automatic grouping alone** leaves custom footprints without a reliable
  override. Explicit tuples and component metadata share one representation.

The first version covers one duplicated endpoint and one direct receiver.
Arbitrary fanout, taps, two duplicated ends and matching across series parts
need separate rules. Preserve existing supported behavior outside this form.

## Acceptance tests and rollout

1. Add TSX regressions reproducing the current three-terminal warning and
   the distinct two-terminal control. Snapshot the connector escape and
   check the saved overlap example above. Use the same fixture with a
   synthetic symmetric graph as a positive measurement control.
2. Land the props and Circuit JSON schemas, core resolution and capability
   check. Test row permutation, renamed nets, duplicate instances, a stray
   test point, missing contacts and a database-only round trip.
3. Exercise the router on a feasible board without saved routes. Assert
   both joins, one paired run, both orientation skews and clearance after
   cleanup. Force a cheaper bypass, a blocked escape, a conflicting fixed
   route and a solver fallback. None may silently drop a required edge.
4. Require identical measurements under segment splitting, reversal and
   shared-segment deduplication. Only enable automatic component generation
   after the end-to-end tests pass.
