# Bluetooth

* [Basics](#basics)
* [Connecting](#connecting)
    * [Connect to bluetooth device on Debian](#connect-to-bluetooth-device-on-debian)
    * [Source and Sink](#source-and-sink)
    * [Multi Sink Connection](#multi-sink-connection)
* [Bluetooth Profiles (Interfaces)](#bluetooth-profiles-interfaces)
    * ( Which profile for audio streaming? )
         * [Profile Stack of A2DP](#profile-stack-of-a2dp)
    * [How does the Receive Audio Stream work?](#how-does-the-receive-audio-stream-work)
* [Protocol implementations](#protocol-implementations)
    * [On Linus (Debian)](#on-linux)
    * [On Mac OSX](#on-mac-osx)

---
---

## Basics

__Definition "Bluetooth":__ "Bluetooth is a wireless technology standard for exchanging data over short distances (using short-wavelength UHF radio waves in the ISM band from 2.4 to 2.485 GHz[4]) from fixed and mobile devices, and building personal area networks (PANs). Invented by telecom vendor Ericsson in 1994,[:page_with_curl:]((https://en.wikipedia.org/wiki/Bluetooth)) it was originally conceived as a wireless alternative to RS-232 data cables. It can connect several devices, overcoming problems of synchronization."

It is managed by Bluetooth Special Interest Group (SIG) and used for many different interactions and communication processes between different electronic devices.

Bluetooth operates at frequencies between 2402 and 2480 MHz, or 2400 and 2483.5 MHz where it uses a radio technology called [:page_with_curl:](https://en.wikipedia.org/wiki/Frequency-hopping_spread_spectrum). During transferring data, the data gets split into packets and will be transmitted via one of 79 available channels.

---

## Connecting

A so called **master Bluetooth device** can communicate to a maximum of 7 different active and up to 255 inactive devices (slaves).

`In our case we want to connect 1 master (raspberry pi with node server) with 2-4 slaves (headphones)`

A "network" which links different devices wireless via bluetooth together is called __piconet__. In a piconet we assume that data can be transferred between all devices back and forwards.

Build in or external bluetooth adapter ("dongles") enable communication via Bluetooth. To simplify the discovery or even setup and pairing of multiple Bluetooth enabled devices different Bluetooth protocols exists.

### Connect to bluetooth device on Debian 

* e.g. you can connect via command line using `hcitool` or the `bluetoothctl` console

* start `bluetoothctl` console:

```
$ bluetoothctl
```

* list of paired devices:

```
[bluetooth]# paired-devices
```

* list all available devices
```
[bluetooth]#devices
```

* pair device:
```
[bluetooth]#pair <mac-address>
```

* trust devices:
```
[bluetooth]#trust <mac-address>
```

* connect:
```
[bluetooth]#connect <mac-address>
```

![Screen_Shot_2015-12-23_at_23.02.18](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/3158958055629f8dda717d5d34682306/Screen_Shot_2015-12-23_at_23.02.18.png)


### Source and Sink

* source defines the sender of data (SRC)
* sink receives and process incoming streamed data via Bluetooth (SNK)

#### [Multi Sink Connection](multi-sink-connection)

> :zap: Motivation: To stream different sounds from one source to multiple sinks (devices)

* with the right protocol type and a bluetooth adapter (dongle) that supports it, it is possible to connect more than one device in parallel


---

## Bluetooth Profiles (Interfaces)

__Which profile for audio streaming?__

There are many profiles for every available Bluetooth service. In our case the **Advanced Audio Distribution Profile (A2DP)** seems to be the most suitable. The A2DP is responsible for describing the behaviour of streaming audio data between devices. In fact, it also supports 2 channel stero-quality audio, which would be necessary for 3D-sound environment with headphones. BUT it does not cover surround-sound distribution!!

This profile is used for example for: 
* MP3 players
* Music phones
* Portable audio recorders
* Stereo adapters
* Stereo headphones
* Stereo speakers
* Wireless microphones

[[:page_with_curl:]](https://developer.bluetooth.org/TechnologyOverview/Pages/ImplementingAdvancedAudioDistributionProfile.aspx)


### Profile Stack of A2DP

![Screen_Shot_2015-12-04_at_13.29.44](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/d127768b6361bf14ebd4c0464e3179a4/Screen_Shot_2015-12-04_at_13.29.44.png)
[:page_with_curl: - A2DP specs (pdf download)](https://www.bluetooth.org/docman/handlers/downloaddoc.ashx?doc_id=8236)

"The Baseband, LMP, L2CAP, and SDP are Bluetooth protocols defined in the Bluetooth Core specifications. AVDTP instead consists of a signaling entity for negotiation of streaming parameters and a transport entity that handles streaming itself.

The Application layer is the entity in which the device defines application services and transport service parameters. It also adapts the audio streaming data into the defined packet format, or vice versa." [:page_with_curl: - A2DP specs (pdf download)](https://www.bluetooth.org/docman/handlers/downloaddoc.ashx?doc_id=8236)

### How does the Receive Audio Stream work?

* AVDTP entity of the SNK receives the stream data from the transport channel by using the selected transport services
* SNK passes it to the application layer through Interface 4
	* when a content-protection method is active
		* application layer of the SNK processes the retrieved AVDTP payload according to the content-protection method (analysis of the content-protection header and decryption of the relevant content)
			* if applicable, the frame of audio data is decoded according to the selected coding format


**SBC encoder**:

The SRC need to have a SBC encoder whereas the SNK correspondingly needs an SBC decoder.

sources: [[:page_with_curl:]](https://developer.bluetooth.org/TechnologyOverview/Pages/ImplementingAdvancedAudioDistributionProfile.aspx)

## Protocol implementations

### On Linux

* [A2DP profile implementation on Linux](a2dp-bluetooth-profile-implementation/on-linux)
* on the raspberry pi running Rasbian the A2DP protocol is implemented and accessible via commandline tools as alsa and pusleaudio

Test project:
> :paperclip: Test project: [Audio streaming to Bluetooth headphone](audio-stream-to-headphones)

### On Mac OSX

* alternative after the connecting of more than 2 devices did not work on Linux, we will try on Mac OSX
    * [Sound Pipeline via Java on Mac OSX](sound-pipepline-via-java-on-mac-osx)