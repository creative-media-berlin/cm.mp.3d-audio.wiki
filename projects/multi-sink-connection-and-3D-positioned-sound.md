# Multi Sink Connection + 3D Positioned Sound

| Description | User interaction | Sound | Video link | Interactive? | OpenSource? | Multiplayer? | Technology | Plattform |
|-------------|------------------|-------|------------|--------------|-------------|--------------|------------|-----------|
| Server client architecture where server send 3d positions to multiple clients. Client will generate 3D sound according to received position and stream to specified bluetooth headset. (All can run on 1 machine but address 1 headset per client) | receiving 3d sound via headset | sample manipulated in position |  - |   | YES  | YES (frameworks used) | YES | Node js or/and Java | Mac OSX or Raspbian? (research WIP) |

* Descriptions
    * [Multi Sink Connection](#multi-sink-connection)
    * [3D Positioning of Audio](#3d-positioning-of-audio)
* [Progress of prototyping](#progress-of-prototyping)
    * [Sound pipe to bluetooth headphone](#sound-pipe-to-bluetooth-headphone)
    * [3D Sound](#3d-sound)

---




---

# Hardware

* Raspberry II (Raspbian)
* Macbook Pro Retina 2014 (OSX El Capitan)
* Bluetooth 4.0 USB Adapter: BTA-BC4B6 Inateck
# Progress of prototyping:


---

:stars: == "most promising, right now"


## [Multi Sink Connection](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/technology/communication/multi-sink-connection)
## Sound pipe to bluetooth headphone

|   step   | OS | application | succeed   |  if failed, reason | notes | :paperclip: link to code  |
|----------|----|-------------|-----------|--------------------|-------|---------------------------|
| connect to devices | Raspbian | `bluetoothctl` | :white_check_mark: || using `bluetoothctl` | [pair/trust/connect to device on Debian](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/technology/communication/bluetooth#connect-to-bluetooth-device-on-debian)|
| transfer sound to bluetooth headset | Raspbian | Command line (`Alsa`) | :white_check_mark: || using the OS for handling sound streaming | [using Alsa on Debian](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/technology/communication/testing-a2dp-interface-implementation-called-alsa-under-linux#alsa)|
| bluetooth connection via node | Raspbian | NodeJS | :white_check_mark: | | searching for devices or connection via known device address | [bluetoothConnector.js](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/server-bluetooth-3dAudio/bluetoothConnector.js) | 
| connect to multiple devices  | Raspbian | NodeJS / Command line | :negative_squared_cross_mark: | multiple devices with the same same can't be paired on linux | | [bluetoothConnector.js](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/server-bluetooth-3dAudio/bluetoothConnector.js) |
| transfer sound to bluetooth headset | Raspbian | NodeJS | ? |  | How to address A2DP via Node js? | [bluetoothConnector.js](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/server-bluetooth-3dAudio/bluetoothConnector.js) |
| connect to multiple devices  | Mac OSX | NodeJS / OS / Java | :white_check_mark: | | possible after renaming one device | [bluetoothConnector.js](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/server-bluetooth-3dAudio/bluetoothConnector.js) |
| transfer sound to bluetooth headset | Mac OSX | NodeJS | ? |  | How to address A2DP via Node js? | [bluetoothConnector.js](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/server-bluetooth-3dAudio/bluetoothConnector.js) |
| transfer sound to bluetooth headset | Mac OSX | Java | :white_check_mark: |  | | [SoundExample_Java: App.java, SoundPipe.java](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/3D_SoundExample_java/src/main/java/de/sound/example)| 
| :stars: connect to multiple devices | Mac OSX | Java | :white_check_mark: |  | | [SoundExample_Java](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/3D_SoundExample_java), [ConcurrentApp.java](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/3D_SoundExample_java/src/main/java/de/sound/example/ConcurrentApp.java)| 

## 3D Positioning of Audio 
### 3D Sound

|   step   | OS | application | succeed   |  if failed, reason | notes | :paperclip: link to code  |
|----------|----|-------------|-----------|--------------------|-------|---------------------------|
| 3D sound with `Web Audio API` | Raspbian / Mac OSX | Server side NodeJS | :negative_squared_cross_mark: | AudioListener not implemented for node | | | 
| 3D sound with `3d Javascript Engine` | Raspbian | Javascript in Browser | :white_check_mark: |  | not useful in our case | [3d audio test using Playcanvas](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/bluetooth-3d-audio-dev/code/engine-test/3d-audio-minitest), [3d audio test using BabylonJS](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/bluetooth-3d-audio-dev/code/engine-test/3d-sound-positioning) | 
| 3D sound with `Web Audio API` | Raspbian | Javascript in Browser | :white_check_mark: |  | not useful in our case | [3d sound by using plain web audio api](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/server-bluetooth-3dAudio/public/web-audio-api-3d-test.js) | 
| 3D sound with `OpenAL` Alternative Library in Node | Raspbian | Server side Node app | ? |  not able to link OpenAL alternative library | still trying | |
| 3D sound with `OpenAL` in Node (nvm use 0.10)!! | Mac OSX | Server side Node app | :white_check_mark: |  | using node-openal node add on (c++) | [Node-3d-Audio-Multi-Sink](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/Node-3d-Audio-Multi-Sink) | 
| :stars: 3D sound with `OpenAL` in Node `MULTIPLE Devices` concurrent | Mac OSX | Server side Node app | (:white_check_mark:) | would work if [bug](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/sound/implementations#use-node-add-on-or-write-one-in-c) get fixed in CoreAudio (old version of OpenAL) on OSX | using node-openal node add on (c++) | [Node-3d-Audio-Multi-Sink](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/Node-3d-Audio-Multi-Sink) | 
| :stars: 3D sound with `OpenAL` in Java | Mac OSX | Java app | :white_check_mark: |  |  | [Java OpenAL Audio](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/bluetooth-3d-audio-dev/code/bluetooth-multi-connection/3D_SoundExample_java/src/main/java/de/sound/example/threedimensionalsound/OpenAL3DAudioTest.java) | 
| 3D sound with `OpenAL` in Java pipe to multiple devices | Mac OSX | Java app | :negative_squared_cross_mark: | To extract the raw sound buffer from a technology which generates 3D sound is very complicated and especially not possible on a simple device as a raspberry pi |  | | 



***

# Evaluation

Bluetooth:
We won't be able to stream to multiple devices. To extract the raw sound buffer from a technology which generates 3D sound is very complicated and especially not possible on a simple device as a raspberry pi. Since we need a compass sensor to track the user's head orientation we will need one raspberry pi per headset anyway. So we won't use Bluetooth to stream the sound manually as planned conceptually. We will stream the music via bluetooth or inline cable.