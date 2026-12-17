# Differential pairs with duplicate contacts at one endpoint

**Draft for discussion.** Extend the [point-to-point rule](./2026-08-05-differential-pairs-must-not-branch.md)
for a connector with two alternative contact pairs. Keep two logical endpoints
and a single coupled run. Require the router to join the duplicate contacts
locally and check the path from each possible entry.

## Example

A USB-C plug uses one USB 2.0 pair at a time. The receptacle exposes two
positions, A6/A7 (DP1/DM1) and B6/B7 (DP2/DM2). Plug orientation selects the
active position. Both must reach the same receiver.

[USB Type-C specification, Table 3-5, note 2](https://www.usb.org/sites/default/files/USB%20Type-C%20Spec%20R2.0%20-%20August%202019.pdf#page=69)
calls the local connection a **shorting trace** and recommends at most
3.5 mm for this implementation. The prop names and pad-center measurement
below are tscircuit proposals.

![Saved top-layer copper with the connector joins enlarged](../assets/2026-12-17-multipoint-differential-pairs/usb-c.svg)

The saved copper uses a C165948 receptacle and an SOIC-8 test endpoint.
It passes connectivity and fails the skew check below.

## Proposed TSX

Read each **row** of `contactPairs` across to see which two contacts carry
data together. Read each **column** down to see which contacts need a
shorting trace. A6 connects to B6 and A7 connects to B7. Never short A6 to A7.

```tsx
<differentialpair
  name="USB"
  positiveConnection="U1.pin3"
  negativeConnection="U1.pin2"
  contactPairs={[
    { positive: "J1.A6", negative: "J1.A7" },
    { positive: "J1.B6", negative: "J1.B7" },
  ]}
  maxShortingTraceLength="3.5mm"
  pcbTraceGap="0.22mm"
  maxLengthSkew="0.05mm"
/>
```

The declaration constrains existing wiring. The gap and skew are example
values. These six traces use the existing wiring syntax.

```tsx
<trace from="J1.A6" to="net.USB_DP" />
<trace from="J1.B6" to="net.USB_DP" />
<trace from="U1.pin3" to="net.USB_DP" />
<trace from="J1.A7" to="net.USB_DM" />
<trace from="J1.B7" to="net.USB_DM" />
<trace from="U1.pin2" to="net.USB_DM" />
```

- Require exactly two rows, each with a positive and a negative pin selector.
  All four contacts belong to one connector instance. Each connection prop
  selects one remote pin. Resolve all six pins in one routing scope and phase.
- Swapping whole rows changes nothing. Swapping only A7 and B7 preserves
  connectivity but checks the wrong orientations. Reject a mismatch with
  known component data. For a custom connector the author supplies the mapping.
- Require two distinct nets, each containing exactly its declared three pins.
  Reject missing, shorted, conflicting or extra terminals before routing.
- Supply `contactPairs` and `maxShortingTraceLength` together. The latter
  is a positive upper bound on the routed centerline length between contact
  pad centers, checked independently for each polarity. There is no default.
- Omitting both preserves existing two-terminal declarations, named traces
  and ordered paths. A bare three-terminal pin selection remains ambiguous.

For example, report `USB D+ has an extra terminal TP1.pin1 outside J1.A6,
J1.B6 and U1.pin3. Remove the tap or describe a separate supported path.`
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
   and the shorting trace limit in mm. Retain polarity, gap, skew, uncoupled limit and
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

Both positions must satisfy `maxLengthSkew`. This fixture must **fail** at
0.05 mm. It is a useful negative test even though connectivity passes.
These numbers describe planar paths. They do not measure propagation delay.

Check the requested edge gap on the coupled section. For each orientation,
count all uncoupled lengths along each active path, including the local
legs and escapes, against any `maxUncoupledLength`. The unused contact leg
still participates in the shorting trace limit. Report actual impedance as unverified
without suitable stackup analysis.

## One declaration for routing

Only `<differentialpair>` requests coupled routing. Component metadata can
validate the contact mapping or help a generator write that same element.
Pin attributes, net names and proximity never create routing constraints.

Warn when an active interface with known differential roles lacks a matching
declaration covering both polarities. Extra ordinary traces do not gain
pair membership. Check the full terminal set separately. Ignore unused
power-only ports and diagnose partial wiring. Keep internal shorts separate
from PCB connections. Do not apply USB 2.0 contact rules to SuperSpeed lanes.

## Alternatives and scope

- **Ordered paths alone** preserve a chain but force an anchor choice and
  do not identify which contacts are active together. Keep them for
  intentional waypoints. A coupled-start index alone cannot express an
  interior junction.
- **A public required flag on every trace** preserves adjacency but still
  needs orientation metadata and a shorting trace limit. Derive required
  edges from the declaration first. A general graph API can follow later.
- **Separate positive and negative lists** make reviewers cross-reference
  indices or keys to reconstruct each orientation. Named rows keep both
  contacts together and make polarity explicit even for numbered pins.

The first version covers one duplicated endpoint and one direct receiver.
Arbitrary fanout, taps, two duplicated ends and matching across series parts
need separate rules. Preserve existing supported behavior outside this form.

## Acceptance tests and rollout

1. Add TSX regressions reproducing the current three-terminal warning and
   the distinct two-terminal control. Snapshot the connector escape and
   check the saved overlap example above. Use the same fixture with a
   synthetic symmetric graph as a positive measurement control.
2. Land the props and Circuit JSON schemas, core resolution and capability
   check. Test row permutation, a swapped negative contact, renamed
   nets, duplicate instances, a stray test point, missing contacts and a
   database-only round trip.
3. Exercise the router on a feasible board without saved routes. Assert
   both joins, one paired run, both orientation skews and clearance after
   cleanup. Force a cheaper bypass, a blocked escape, a conflicting fixed
   route and a solver fallback. None may silently drop a required edge.
4. Require identical measurements under segment splitting, reversal and
   shared-segment deduplication. Test that names and metadata alone
   never request coupled routing.
