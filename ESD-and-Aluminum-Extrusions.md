## Electrostatic discharge and aluminum extrusions <a href=".index" title="index">...</a>

### Fig 1. Aluminum is a conductor
But aluminum is an insulator when anodized.

<a href="http://commons.wikimedia.org/wiki/File:Esd1.JPG"><img src="http://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Esd1.JPG/320px-Esd1.JPG"></a>

### Fig 2. ESD tape looks like an insulator
The meter probes show no conduction, but that's because they are pointy...

<a href="http://commons.wikimedia.org/wiki/File:Esd2.JPG"><img src="http://upload.wikimedia.org/wikipedia/commons/thumb/a/af/Esd2.JPG/320px-Esd2.JPG"></a>

### Fig 3. ESD tape dissipates charge across a surface
When attached to conductive surfaces such as copper foil, ESD tape is clearly in the dissipative range. The meter show a resistance of 8.45MOhm.

<a href="http://commons.wikimedia.org/wiki/File:Esd3.JPG"><img src="http://upload.wikimedia.org/wikipedia/commons/thumb/a/a1/Esd3.JPG/320px-Esd3.JPG"></a>

### Recommendations
ESD is <a href="http://www.electrostatics.org/images/ESA2010_C1_Berndt.pdf">dangerous</a>.  Some <a href="http://www4.uic.com/wcms/images2.nsf/c06db59d70a043cc85256809004d8cbe/aaeda47220a23bb085256ed700672974/$FILE/AnodizedAluminumAlloys.pdf">research</a> indicates that anodized aluminum can be dissipative enough for ESD mitigation. <a href="http://www.dbicorporation.com/esd-art1.htm">Other sources</a> recommend treating anodized aluminum as an insulator. Moreover, the test equipment required to measure the dissipative resistance is quite expensive. Simple multimeters often measure only up to 10E8 Ohm, and the dissipative range extends well beyond that up to 10E10 Ohm. That sort of leaves you with the choice of feeling lucky (trust your extrusions?), or of doing something verifiable. Lucky is boring, so let's play with ESD tape. The ESD dissipative range starts with 10E6 Ohm, so your multimeter is perfect.

1. Purchase [ESD Tape](http://www.amazon.com/Conductive-Adhesive-Thick-Length-Width/dp/B009KB8MAK). ESD tape with markings is very helpful, since it gives you a positive visual indication of ESD safety.
1. Purchase copper foil adhesive tape. Standard ESD copper foil tape works but is costly overkill because it uses conductive adhesive, which is irrelevant when attached to an insulator. A cheap, effective alternative is the [copper foil tape used for stained glass](http://www.amazon.com/Studio-Pro-4-Inch-Copper-Foil/dp/B0044SAWLQ), which has non-conductive adhesive as a backing for the conductive copper foil.
1. At joints between two extrusions, cover each joint face with copper foil to ensure that the extrusions are electrically connected. In addition, make sure that the copper foil extends beyond the joint so that the foil can be covered and electrically connected to the ESD tape (see Fig. 3)
1. Before applying ESD tape, clean the copper foil with rubbing alcohol to ensure conductivity between tape and foil. 
1. Apply ESD tape liberally to the rest of the extrusion, covering the copper foil that extends beyond the joint.
1. Use ohm meter to verify that separated foil strips are in fact electrically connected (see Fig 3).
1. Attach a grounding wire to a conducting portion (e.g., copper foil) of a frame extrusion with a 1MOhm resistor. The resistor will allow charge to dissipate without risk of short circuit even if VCC touches the frame.
1. The preceding steps will give you a measurably dissipative surface for your anodized extrusions.  
1. Finally, you should also ground the conductive interior of the extrusion itself. A sheet metal screw in one of the extrusion ends should work fine. Verify with ohm meter. It should register <1 Ohm.

Note: if you want a conductive extrusion surface, consider: sanding, lye or Alodine. Chemical treatments tend to be toxic, so be careful. Lastly, aluminum oxidizes, and that is...not conductive.

### Assembly
Here is a picture of aluminum extrusions prepared with 1/4" (6mm) copper foil tape:

<a href="http://commons.wikimedia.org/wiki/File:ESD-d.JPG"><img src="http://upload.wikimedia.org/wikipedia/commons/thumb/f/f2/ESD-d.JPG/229px-ESD-d.JPG"/></a>
<a href="http://commons.wikimedia.org/wiki/File:ESD_extrusion_copper_foil.JPG"><img src="http://upload.wikimedia.org/wikipedia/commons/thumb/d/d4/ESD_extrusion_copper_foil.JPG/320px-ESD_extrusion_copper_foil.JPG"/></a>

1. Use a file to round the extrusion edges where the copper foil tape wraps around the extrusion (sharp edges will tear the tape.)
1. For normal extrusions, apply two strips of copper foil to the outer track edges as shown, wrapping around the entire extrusion, lengthwise.
1. For MakerSlide, apply two strips of copper foil to the outer track edges of the standard extrusion face (i.e., the face without the flanges).

The copper foil will ensure that your frame is one big conductor. Now you can construct your measurably dissipative frame by following these guidelines:

* use lap joints to join two aluminum extrusions 
* for butt joints, use conductive hardware (e.g., Misumi brackets) to join aluminum extrusions.
* apply ESD tape (or any conductor) post-assembly to connect the tape on opposing faces of an extrusion and complete the electrical ground path. This is important. If you omit this step, you will not have a ground path. Zap.
* connect the frame to earth ground with a 1MOhm resistor. Do not connect the frame directly to earth ground unless you wish to electrocute yourself or others.
* use ohm meter to verify ground path on all tape strips

### See Also
* http://www.tecratools.com/product1183.html
