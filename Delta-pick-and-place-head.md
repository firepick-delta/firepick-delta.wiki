### Function


### Design Requirements
1. Shall be designed to fit into the Delta auto-tool-change holder / end-effector.
1. Initial design shall allow interchangeable vacuum nozzles.  Later designs may hold several nozzles simultaneously.
1. Because the nozzles are interchangeable, and because the delta design moves in Z, the pick and place head does not need a "Z" axis (or axes) of its own.

##### Optical constraints
1. The vacuum nozzle tip shall not be more than 50-60mm from the RasPiCam focal plane in the Z direction. If a mirror is used, this limitation applies to the length of the light travel path from the part to the mirror and back to the lens.
1. All vacuum nozzle vertical axes must be within an XY circle of radius 35mm centered on the RasPiCam lens axis in order be in the field of view with sufficient magnification for macro work. This restriction only applies if a mirror is used to compute XYA part error on spindle. 

##### Vacuum constraints
1. Murata delivers 1kP at 0.5L/m. This is 0.1g/mm @ 8cc/s
1. 0603 package is 0.002g, 0.8x1.6mm requires Murata tip with a ID 0.5 hole for 0.02gf (~10X weight).
1. ATMEGA 128P TQFP 32 pin package,~0.3g, 7x7mm requires Murata tip with ID 6mm hole for 3gf (~10x weight).  
1. The implication of the above is that a Murata PnP tip must be carefully XY aligned with the part and exactly perpendicular to the part to eliminate nozzle/part air gaps. Higher vacuum pumps may be more tolerant to misalignment or nozzle tip size variations.

### Bill of Materials

