## Raspberry Pi camera <a href=".index" title="index">...</a>
_Image courtesy modmypi.com_:

<a href="https://www.modmypi.com/image/cache/data/raspberry-pi-expansion-boards/raspberry-pi/raspberry-pi-camera-board-close-800x800.JPG2"><img src="https://www.modmypi.com/image/cache/data/raspberry-pi-expansion-boards/raspberry-pi/raspberry-pi-camera-board-close-800x800.JPG" height=200px></a>

### Function
The standard Raspberry Pi camera range of focus is about 60cm-infinity. Unscrewing the lens till it's almost out (less one turn) voids the warranty AND converts the lens to a macro lens. The camera resolution of 2592x1944 is quite generous. Reducing image height to 400 and width to 533 provides very nice images. For example, the following Raspberry Pi command results in a 142KB jpg:
`raspistill -o cam.jpg -h 400 -w 533 -n -th 0:0 -t 0`

Here are some pictures taken with the lens unscrewed by different amounts. The pictures were taken in the evening with illumination from a single white LED. The lens is fairly sensitive in the macro range and a mere 1/5 turn changes the far focus by 15mm:

**~55mm far focus =>**
<a href="http://commons.wikimedia.org/wiki/File:Raspberry_Pi_camera_400x533_Macro.jpg"><img src="http://upload.wikimedia.org/wikipedia/commons/0/04/Raspberry_Pi_camera_400x533_Macro.jpg" height=200px></a>

**~40mm far focus =>**
<a href="http://upload.wikimedia.org/wikipedia/commons/4/41/Raspberry_Pi_Camera_%28Macro%29.jpg"><img src="http://upload.wikimedia.org/wikipedia/commons/4/41/Raspberry_Pi_Camera_%28Macro%29.jpg" height=200px></a>


### Bill of Materials <a href='http://165.225.149.255:8080/firebom/rest/build?url=https%3A%2F%2Fgithub.com%2Ffirepick1%2Ffirepick-delta%2Fwiki%2FEPIC&x=-514&y=-24'><img src='http://upload.wikimedia.org/wikipedia/commons/4/45/FireBOM.JPG' height=20px/></a>
> **@Sources**
> * http://www.adafruit.com/products/1367
> * https://www.sparkfun.com/products/11868
> * http://www.amazon.com/Raspberry-5MP-Camera-Board-Module/dp/B00E1GGE40
> * http://www.makershed.com/Raspberry_Pi_Camera_Module_p/mkrpi3.htm
> * http://www.seeedstudio.com/depot/Raspberry-Pi-Camera-Module-p-1659.html

### Assembly
* [Install RPi camera](https://www.modmypi.com/blog/installing-the-raspberry-pi-camera-board)
* [Read cautions about adjusting camera lens](http://www.truetex.com/raspberrypi)
* [Convert your RPi camera lens into a macro lens](http://www.youtube.com/watch?v=FPv1sMk_fv4)
* A small blob of Instamorph can be used as a nut driver, but make sure to put a hole in the center to avoid scratching the lens. Also do not get the camera wet.

### See Also
* [FirePiCam](../../FirePiCam/wiki/Home)
