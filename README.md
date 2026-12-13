# Bead Side-Stop Hook for the AMS 200 Length Stop

A 3D-printed hook that attaches to the metal measuring block of an AMS 200 length and stop measuring system on a beading saw. It stops the bead moving sideways during the cut, so bead lengths are more consistent and easier to repeat, especially on long beads.

> **Status:** Prototype in use on the shop floor. Results below are from a small trial. See [Limitations](#limitations).

![V1 Test hook fitted to the AMS 200 measuring block](images/bead.jpeg) ![V1 Test hook side view](images/bead2.jpeg)

---

## Contents

1. [Problem](#problem)
2. [Solution](#solution)
3. [Design](#design)
4. [Results](#results)
5. [Safety](#safety)
6. [Limitations](#limitations)
7. [Licence and acknowledgements](#licence-and-acknowledgements)

---

## Problem

UPVC window beading is cut to length on a saw with a length stop. On longer beads the bead can drift sideways while it is pushed against the stop, so the cut length varies between pieces. Beads that are too long or short must be recut or do not fit the sash properly. It is also harder for new operators to get repeatable results.

## Solution

A hook added to the existing metal measuring block. It holds the bead against a fixed reference so it cannot move side to side while the length is set and cut. The hook is printed in plastic and is mounted to the block without modifying the machine.

A lead-in ramp on the hook guides the bead into position. The operator pushes the bead towards the hook and the ramp steers it into the slot, so the bead does not need to be held or lined up by hand.

Key aims:

- Guide the bead into the hook without holding it
- Reduce variation in cut length
- Make results repeatable between operators
- Help train new operators on the saw
- Add no permanent change to the machine

## Design

| Item | Detail |
|---|---|
| Machine | Beading saw with AMS 200 length and stop measuring system |
| Part type | Single printed hook, clamps or mounts to the measuring block |
| CAD | SolidWorks (`/cad`) |
| Print process | 3D Printing PLA |
| Print settings | 0.2 mm, 30 % |
| Fastening | Tolerance fit, hooks onto the top of metal block, slots into rear screw of the metal block |

### Design decisions

- **Printed, not machined:** cheap to produce, easy to adjust after trying it on the saw.
- **Mounted on the existing block:** no change to the machine itself.
- **Lead-in ramp:** a tapered entry that guides the bead into the mount for low effort insertion.
- **Hook must have a 2mm minimum clearance from the measurement surface, must carry out tolerance tests to ensure the fit is secure to minimise movement during use.**

### Iterations

| Version | Change | Reason |
|---|---|---|
| v1 [BEADING MOUNT V1.SLDPRT] | Initial prototype test modelling the mount with the height of the metal block | The mount was accurately modelled, need to remove some features to allow for better 3D printing. The added height feature for the metal block was 2mm longer than expected. A 2mm lower platform underneath the feature can be added. |
| v2 [BEADING HOOK V1.SLDPRT] | First draft of Hook design and mount specialised for 3D printing  | The new mount does not accurately hold the bead, need to include additional extruded cut. Mount now requires additional support to prevent fracture. Prone to fracture due to the printing orientation. Hook measurements are 3mm off for one feature (rear overhang) but tolerance for the metal block is accurate. |
| v3 [MOUNT TEST.SLDPRT] | Test part for reinforced mount | No longer prone to fracture, added extruded cut now accurately holds bead | 
| v4 | Added lead-in ramp | Let the bead be pushed into the hook without holding it |

## Results (template for trial testing)

Trial summary: [N] beads per condition, [number] bead lengths, [bead profile], one operator, same saw and settings.

| Measure | No hook | Hook only | Hook with ramp |
|---|---|---|---|
| Mean length error (mm) | [X] | [X] | [X] |
| Standard deviation (mm) | [X] | [X] | [X] |
| Range, max minus min (mm) | [X] | [X] | [X] |
| Beads within tolerance (±[X] mm) | [X]% | [X]% | [X]% |
| Time to position bead (s) | [X] | [X] | [X] |
| Misloads or re-pushes per 10 beads | [X] | [X] | [X] |
| Recuts in trial | [X] | [X] | [X] |

![Distribution of length error before and after](images/histogram.png)
<!-- A histogram or dot plot of length error, before vs after, is the single most convincing figure. -->

### Fitting

1. Isolate the saw and make sure the blade has stopped.
2. Clean the measuring block.
3. Fit the hook to the block as shown in [`docs/fitting.md`](docs/fitting.md).
4. Check that it does not touch the blade, guard or stop mechanism and that the block still moves freely.
5. Check the stop reading with a known length before cutting.

## Safety

- Fitted and trialled with supervisor approval.
- Hands stay clear of the blade. The hook is not a guard and does not replace any machine safety feature.
- Check the printed part for cracks before each shift. Replace if damaged.
- Remove the hook before any maintenance on the saw.

## Limitations

- Small sample from one machine, one operator and one bead profile.
- Results may differ on other saws, profiles and bead lengths.
- Printed plastic will wear. Wear rate not yet measured.
- Does not fix other sources of length error, such as stop calibration or blade condition.

## Licence and acknowledgements

Design by Jimmy Maalat as part of a work placement at Place of Work. Thanks to James and Sara for support and to Joshua for testing and feedback.

Licence: Under review by company

AMS 200 is a product of its respective manufacturer. This project is independent and not affiliated with or endorsed by them.
