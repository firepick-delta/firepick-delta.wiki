<a href="https://github.com/firepick1/FirePick/wiki/Status"><img src="https://github.com/firepick1/FirePick/wiki/prototype.png"></a>

#### Master Spreadsheet
NOTE: The spreadsheet linked is the most up-to-date source of info until we have time to get this wiki page updated to match it.  You may not have access to this spreadsheet if you're not part of the official HaD FPD team.
https://docs.google.com/spreadsheets/d/1C8N2AF3YvxBIjGV2p9kEHpT_lvgWlrrlwfGayoD33NE/edit?usp=sharing


#### 4-Axis Motion Controller Board [[Team-Hack-a-Day-2014]]

* **Power Input:** +(TBD)V via TBD connector
* **On Board Power:** +5.5V, +3.3V, GND
* **Stepper Output:** 3x 12V @ 7-10A
* **Limit Switch Input:** 3x, Normally Open
* **Moduler tool head connector:** 1x 16-pin 0.1" 2-row male, rectangular connector
* **Raspberry Pi GPIO:** 1x 26-pin 2-row GPIO connector for flat cable connecdtion to Raspberry Pi
* **Dimensions:** 1x hexagonal TBD
* **LCD display/button/encoder connector:** 1x 16-pin 0.1" female 2-row rectangular connector
* **Camera pass-through:** 1x 15-pin FFC from RasPi camera, and HDMI connector (goes to end-effector)
* **End effector connector:** 1x 6-pin Molex Microfit right-angle

![](http://i1196.photobucket.com/albums/aa409/FlyingLotus1983/FirePickDeltaElectronicsBlockDiagram_zpsaf916142.png)
NOTE: This image may be outdated.  The drawing lives at  (may only be viewable and editable by FirePick Delta core team members)

#### Design Considerations
Our main reasons for going with a custom board (over something commercially available like a RAMPS 1.4) are as follows:
* **Quality control:**  A lot of cheaper Chinese boards have major issues.  I've dealt with this first-hand have over $150 worth of dead Melzi boards sitting in my lab that are trashed.  By making them ourselves, we can control the parts that are going onto the boards, rather than relying on whatever the manufacturer decided to use, parts-wise and pcb-wise.
* **SMT Manufacturability:**  By keeping the parts 100% SMT (as opposed to through-hole), or as close to it as possible, then we can manufacture our own boards with ease.  Most RepRap boards make heavy use of through-hole parts (e.g. RAMPS 1.4)
* **Cable Management.**  We can route the connectors to minimize the length of wires, and can arrange the connectors in a logical manner.  This makes it easier to wire, and 
* **Personalization.**  We can make the board to the exact size for our FirePick Delta.  It will look like it was meant to be there, rather than something that was just thrown on haphazardly.
* **Raspberry Pi Integration.**  Unlike most RepRaps, ours requires a Linux embedded computer.  It makes sense to tightly integrate the two and save some parts/connectors (detailed below)
* **Anal Retentiveness.**  I've used a lot of RepRap controllers, and none of them have gotten it 100% right.  And that's annoying.  This will be our attempt at making a better RepRap motion controller board.
* **Cost.** Finally, when we eliminate the middle-man, we will bring the cost down by quite a bit (at least when compared to the RepRap boards that were made State-side or in Europe).  Sort of like how we wouldn't go to Seeed Studio to 3D print something if we owned a 3D printer.  Why not just make it ourselves and save the cost to have them manufactured?  We do have pick and place machines after all.

For more information, see [newsgroup discusssion](https://groups.google.com/forum/#!topic/firepick/8xDJVpdXeus)

#### Bill of Materials <a href='http://165.225.149.255:8080/firebom/rest/build?url=https%3A%2F%2Fgithub.com%2Ffirepick1%2Ffirepick-delta%2Fwiki%2FEMC01&x=0&y=0'><img src='http://upload.wikimedia.org/wikipedia/commons/4/45/FireBOM.JPG' height=20px/></a>
> **@Requires**
> * http://www.digikey.com/product-detail/en/AT90USB1287-AU/AT90USB1287-AU-ND/1010019
