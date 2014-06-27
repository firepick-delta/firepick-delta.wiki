## Raspberry Pi model B <a href=".index" title="index">...</a>

### Bill of Materials <a href='http://165.225.149.255:8080/firebom/rest/build?url=https%3A%2F%2Fgithub.com%2Ffirepick1%2Ffirepick-delta%2Fwiki%2FEPIB&x=29&y=12'><img src='http://upload.wikimedia.org/wikipedia/commons/4/45/FireBOM.JPG' height=20px/></a>
> **@Sources**
> * http://www.adafruit.com/products/998
> * http://www.amazon.com/RASPBERRY-MODEL-756-8308-Raspberry-Pi/dp/B009SQQF9C
> * http://www.amazon.com/Raspberry-Pi-Model-Latest-VERSION/dp/B008PT4GGC

### Assembly <img src="../../FirePick/wiki/stable.png"/> 

#### Install Raspbian Wheezy (~30m)
Although you can use many different operating systems on the Raspberry Pi, a bare bones Raspbian Linux server with no desktop works best:

1. [Format 16GB SD card with latest version of Raspbian](http://elinux.org/RPi_Easy_SD_Card_Setup) _tested with 2014-01-07 Raspbian Wheezy <30m_
1. Connect [ethernet cable](http://www.raspberrypi.org/quick-start-guide) Raspberry Pi
1. Connect [Raspberry Pi camera](http://www.raspberrypi.org/camera) to Raspberry Pi
1. Connect [power](http://www.raspberrypi.org/quick-start-guide) to Raspberry Pi
1. Use an SSH utility (e.g., [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) for Windows) to login to **raspberrypi** as user **pi**, password **raspberry**. 

#### Update your Raspberry Pi with the latest software (~15m)
1. `time sudo bash -c "apt-get update;apt-get -y upgrade;apt-get autoremove;rpi-update"`
1. `sudo reboot`
1. `uname -a` _verify firmware version is following version or later:_

> Linux raspberrypi 3.12.20+ #687 PREEMPT Fri May 30 16:39:11 BST 2014 armv6l GNU/Linux

#### Put your Raspberry Pi on a diet (<10m)
Apply liposuction to almost 1GB of excess weight:
<pre>
sudo apt-get install -y libopencv-dev
sudo apt-get --purge remove -y ruby1.9.1
sudo apt-get --purge remove -y wolfram-engine
sudo apt-get --purge remove -y libgfortran3:armhf
sudo apt-get --purge remove -y scratch
sudo apt-get --purge remove -y minetest
sudo apt-get --purge remove -y minetest-dbg
sudo apt-get --purge remove -y minetest-server
sudo apt-get --purge remove -y xgalaga++
sudo apt-get --purge remove -y terminatorx
sudo apt-get --purge remove -y lletters
sudo apt-get --purge remove -y libjmathtex-java-gcj
sudo apt-get --purge remove -y koules
sudo apt-get --purge remove -y squeak-plugins-scratch
sudo apt-get --purge remove -y squeak-plugins-scratch-dbg
sudo apt-get --purge remove -y lightspark
sudo apt-get --purge remove -y lightspark-common
sudo apt-get --purge remove -y lightspark-dbg
sudo apt-get --purge remove -y browser-plugin-lightspark
sudo apt-get --purge remove -y xwax
sudo apt-get --purge remove -y python3-pifacedigital-scratch-handler
sudo apt-get --purge remove -y aspell
sudo apt-get --purge remove -y aspell-en
sudo apt-get --purge remove -y jackd
sudo apt-get --purge remove -y jackd2
sudo apt-get --purge remove -y libjack-jackd2-0:armhf
sudo apt-get --purge remove -y libruby1.9.1
sudo apt-get --purge remove -y supercollider
sudo apt-get --purge remove -y supercollider-common
sudo apt-get --purge remove -y supercollider-server
sudo apt-get --purge remove -y libsclang1
sudo apt-get --purge remove -y libscsynth1
sudo apt-get autoremove
</pre>

Alternatively you can create a file that does this all at once.
1. `nano liposuction.sh`
1. Copy all of the above liposuction code into the nano editor window
1. Save the file by pressing `Ctrl-X` `Y` `Enter`
1. The file can now be executed by typing `sh liposuction.sh`
*Some interaction may be required*


#### Tune Raspberry Pi for FirePick (<15m)
FirePick works best configured as follows:

1. (Recommended) [Set up wireless](RPI-WIFI)
1. `sudo raspi-config`
1. **Expand Filesystem** `Yes`
1. **Change User Password** change your password or allow the world to hack your home!
1. **Internationalisation Options | Change Locale** choose a UTF-8 locale such as en_US.UTF-8
1. **Internationalisation Options | Change Timezone**
1. **Enable Camera** `Yes`
1. **Overclock** `High` usually works. If your RPi freeze intermittently, choose a lower speed.
1. **Advanced Options|Hostname** `FirePick`
1. **Advanced Options|Memory Split** `16` Provide more RAM for compiler, etc.
1. **Would you like to reboot now?** `Yes`

> Note: Since you changed your hostname from _raspberrypi_ to _FirePick_, you may need to reconfigure your SSH utility to use the new hostname after rebooting.

#### Test the camera (IMPORTANT!)
Before going further, test your camera to make sure the hardware all works:

1. `raspistill -o camera.jpg`

Copy the saved _camera.jpg_ to another computer and Verify that _camera.jpg_ shows what you expect.
Check this now before installing any FirePick software. 

> NOTE: The Raspberry Pi camera can't be shared, and FirePick's use of the camera will cause _raspistill_ and _raspivid_ to faile with ENOSPC error.



#### Install FirePick components
Your Raspberry Pi is now ready for FirePick components:

1. [Build FireREST](https://github.com/firepick1/FireREST/wiki/Raspberry%20Pi%20Installation)
1. [Build FirePiCam](https://github.com/firepick1/FirePiCam/wiki/Build-FirePiCam)
1. [Build FireFuse](https://github.com/firepick1/FireFuse/wiki/Build-FireFuse)
