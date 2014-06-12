Pardon the dust... Will pretty up after I get everything jotted down.

## Choosing a Power Supply
For the initial FirePick Delta, we will choose a standard ATX power supply, becuase they are cheap, readily available, and safe (they do not require any soldering or wiring of AC power connections like a typical industrial power supply with screw terminals).  A 24 volt supply offers better performance for the steppers, and future FirePick Delta's will be built around such a supply. 

Calculations below are for using an ATX power supply's 12V rail for the motors, 

## Calculations for 12V Rail
* Stepper motors, 5x @ 2 amps each, worst-case
* 3D printer heated bed, RepRap MK2B: 1.1 ohms when wired for 12V
* 3D printer hotend, J-Head, 5.6 ohms when wired for 12V


<table>
<tr><th>Qty.</th><th>Device</th><th>Load (ohms)</th><th>Current (Amps)</th><th>Total current (A)</th><th>Watts</th></tr>
<tr><td>5</td><td>Stepper Motors</td><td>??</td><td>2</td><td>10</td><td>120</td></tr>
<tr><td>1</td><td>3D printer heated bed</td><td>1.1</td><td>10.9</td><td>10.9</td><td>130.8</td></tr>
<tr><td>1</td><td>3D printer hotend</td><td>5.6</td><td>2.14</td><td>2.14</td><td>25.68</td></tr>
<tr><td>2</td><td>Fan</td><td>75</td><td>0.16</td><td>0.16</td><td>2</td></tr>
</table>

## Conclusion
Any standard 350-watt ATX power supply with 25+ amps on the 12V rail should be fine (sometimes they list as 'rail 1' and 'rail 2', which would be ok).  Will update this accordingly after some testing.
