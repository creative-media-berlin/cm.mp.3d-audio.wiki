# Audio stream to headphones

---
:clipboard: 

- [x] [set up raspbian](#set-up-raspbian)
- [x] [install node js and npm](#install-node-js-and-npm) 
- [x] [install bluetooth and necessary command line tools](#install-bluetooth-and-necessary-command-line-tools)
- [x] [write node js app](#write-node-js-app)
    - [x] write node js basic node which pairs and connects to bluetooth device
    - [ ] extend for **multiple** bluetooth device :rotating_light:

+ [testing A2DP interface implementation called alsa (under linux)](#testing-a2dp-interface-implementation-called-alsa-under-linux)

> :rotating_light: not possible to connect to 2 or more bluetooth devices even by using the operating systems bluetooth manager program. Maybe because both headsets have the same name label.

> :zap: continue working on Mac OSX where it worked after renaming the second bluetooth headset!

---
## Hardware

* Raspberry Pi 2 B model
* Bluetooth Dongle: [Inateck Bluetooth 4.0 USB Adapter](http://www.amazon.de/Inateck-Bluetooth-Wireless-Kompatible-A2DP-Stereo-Wiedergabe/dp/B00MTBZY4A/ref=sr_1_1?ie=UTF8&qid=1449242331&sr=8-1&keywords=bluetooth+dongle+inateck)
* Headphone: Philips SHB7250/00 
    * **Technical data:**
    * frequences range: 8 bis 23.000 Hz
    * maximum input power: 40 mW
    * sensitivity: 104 dB
    * available Bluetooth-Profile:
        * A2DP
        * AVRCP
        * HFP
        * HSP

---

## [Set up raspbian](set-up-raspbian)
## [Install node js and npm](install-node-js-and-npm)

## [Install bluetooth and necessary command line tools](install-bluetooth-and-necessary-command-line-tools)
## [Write node js app](write-node-js-app)
## [Testing A2DP interface implementation called alsa (under linux)](testing-a2dp-interface-implementation-called-alsa-under-linux)

---
## Next Step:

> :page_with_curl: Paper: [Audio streaming over Bluetooth, Marcel Holtmann - BlueZ Project](http://landley.net/kdocs/ols/2008/ols2008v1-pages-193-196.pdf)

* next prototype might look like:


![Screen_Shot_2015-12-04_at_15.55.43](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/325091ddf334dc4dfb3949bff3f19636/Screen_Shot_2015-12-04_at_15.55.43.png)


### Dead End!
> :rotating_light:  Was not possible to connect 2 headphones with the same name on Rasbian 

**But: under Mac OSX it worked because there we could rename the devices label name**