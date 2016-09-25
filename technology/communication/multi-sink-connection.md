# Multi Sink Connection

> :zap: To stream different sounds from one source to multiple sinks (devices)

---

## [Progress of prototypes](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/projects/multi-sink-connection-and-3D-positioned-sound#sound-pipe-to-bluetooth-headphone)

---


* [With Node.js I](#with-nodejs)
    * [Raspberry Pi](#raspberry-pi)
    * [On Mac OSX](#on-mac-osx)
* [With Node.js II - Web app with NODE and node-openal extension!](#with-nodejs-ii-web-app-with-node-and-node-openal-extension)
    * [!! TCP/IP server client + using node-openal](#-tcpip-server-client-using-node-openal-project)
* [Java Multi Sink](#java-multi-sink)

---

## With Node.js

### Raspberry Pi

> :rotating_light: not possible to pair more than one headset of the same brand and type 

>> On Mac OSX it works because devices can be renamed via Bluetooth manager software

> [:paperclip: Last code status](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/server-bluetooth-3dAudio/bluetoothConnector.js)

* alternative see [Java app](#java-multi-sink)

### On Mac OSX 

* in general should work 
* but did not follow up research 
     * because 3d sound was not possible via [Web Audio API server side](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/sound/implementations#server-side) 

--- 

## With Node.js II - Web app with NODE and node-openal extension!
#### !! TCP/IP server client + using [node-openal project](https://github.com/jefftimesten/node-openal)

* After finding out that OpenAL works with node extension (C++)
* ==> server and clients can be written in Node js as web application
* [more...](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/sound/implementations#use-node-add-on-or-write-one-in-c)

## Java Multi Sink

> Plan:

* client:
    * interaction:
    * player position fix
    * click event on canvas changes the sound source position
* server:
    * collects positions and calculates the individual 2d distance to sound source
    * forwards this information to java application
* java application/applications:
    * generates sound and sends it to its corresponding headphone which is already connected and paired

### Draft

![Photo_Dec_17__12_19_34](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/7c4fec037a0d39417d07592be8bdb768/Photo_Dec_17__12_19_34.jpg)

