## Which OS? - Arch Linux vs Raspbian 

The operating system Raspbian (Debian) is a very easy to use and to install OS for a raspberry pi. It's installation is made very simple by the [NOOBS](https://www.raspberrypi.org/downloads/noobs/) installer. Rasbian is the most common and recommended OS for a raspberry pi especially for Linux user beginner.

The disadvatage of Raspbian is that the build and all the supported packaged are not up-to-date which could resolve in a problem if you need the newest version of some command line tools or libraries. 

Arch Linux instead is a very light weight OS which is more complicated in installation and probably not the right choice for Linux starter but therefore it is up-to-date and enables a more individual setup of the development environment. 

// sources: [[1]](http://www.linuxuser.co.uk/reviews/top-4-raspberry-pi-os), [[2]](http://jankarres.de/2014/06/raspberry-pi-debian-oder-arch-linux/), [[3]](http://raspberrypi.stackexchange.com/questions/519/what-are-the-benefits-of-using-arch-linux-over-the-standard-debian-build), [[4], including installation steps for both](https://www.linux.com/learn/tutorials/818062-getting-started-with-raspberry-pi-2-install-arch-linux)

The final decision totally depends on the individual use case of the raspberry pi. In case of the bluetooth streaming and addressing a headphone via A2DP protocol, it would be reasonable to start first with the raspbian system 

---

### [Alsa](https://en.wikipedia.org/wiki/Advanced_Linux_Sound_Architecture)

[Tutorial](http://equalarea.com/paul/alsa-audio.html)
[more](http://blog.scphillips.com/posts/2013/01/sound-configuration-on-raspberry-pi-with-alsa/)

* what format should the interface use when converting between the bitstream used by the computer and the signal used in the outside world?
* at what rate should samples be moved between the interface and the computer?
* how much data (and/or space) should there be before the device interrupts the computer?
* how big should the hardware buffer be?

### Install Alsa:

* `sudo apt-get install alsa-utils`

Test speakers:
* `$ speaker-test` will produce some white (pink) noise
* or play a sound snippet with pre-delivered example .wav : `$ aplay /usr/share/scratch/Media/Sounds/Vocals/Singer2.wav"'
* more about controlling, resetting of settings of ALSA here:
   * [link: Sound configuration on Raspberry Pi with ALSA](http://blog.scphillips.com/posts/2013/01/sound-configuration-on-raspberry-pi-with-alsa/)

### [next steps.. ](https://wiki.ubuntuusers.de/.asoundrc)
