# Implementation of 3D Positioning

* [With Web Technology](#with-web-technology)
    * [In Browser](#in-browser)
         * [:paperclip: With pure Audio Web API](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/technology/sound/Web-Audio-API/3d-Sound-with-Web-Audio-API)
         * [With 3D Web Engines](#with-3d-web-engines)
         * [With pure Web Audio API support](#with-pure-web-audio-api-support)
    * [Server side](#server-side)
         * [Web Audio API for Node](#web-audio-api-for-node)
         * [With 3D Web engines](#with-3d-web-engines-1)
* [ALTERNATIVE?](#alternative)
    * [Use Node add on or write one in C++](#use-node-add-on-or-write-one-in-c)
    * [Write Java application](#write-java-application)

---
## With Web Technology

> :rotating_light: Hard to implement server side

### In Browser
#### With 3D Web Engines

* 3D sound:
    * [three.js](http://threejs.org/)
    * [playcanvas](https://playcanvas.com/)
          * only for speaker
          * [test code](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/js-engine-test/code/engine-test/3d-audio-minitest)
    * [Babylon.js](http://doc.babylonjs.com/classes/2.1/Sound)
         * also supports **HRTF** for headphone
         * HRFT supporting Libraries (npm modules):

> :paperclip: [Babylon js test project](babylon-js-test-project)

#### With pure Web Audio API support

* [Implementing Binaural (HRTF) Panner Node with Web Audio API](https://codeandsound.wordpress.com/2015/04/08/implementing-binaural-hrtf-panner-node-with-web-audio-api/)
* [Tutorial with code example](http://creativejs.com/resources/web-audio-api-a-bit-more-advanced/)
    * 3D positioning with Audio Web API

### Server side 

> :zap: Motivation: To process incoming coordinates and to communicate back to multiple sound output streams / devices

#### Web Audio API for Node

* only a few features of the Audio Web API are available for Node js

> :page_with_curl: Source: [NPM module 'node-web-audio-api'](https://github.com/sebpiq/node-web-audio-api)

__What's implemented__:

- AudioContext(partially)
- AudioParam (almost there)
- AudioBufferSourceNode
- ScriptProcessorNode
- GainNode
- OscillatorNode (coming soon)
- DelayNode (coming soon)

```javascript

var API = require('web-audio-api')
    , AudioContext = API.AudioContext
//, AudioListener =  = require('web-audio-api').AudioListener  // !!! is missing!
    , fs = require('fs')
    , context = new AudioContext
    , Speaker = require('speaker')

console.log('encoding format : ' + context.format.numberOfChannels + ' channels ; ' + context.format.bitDepth + ' bits ; ' + context.sampleRate + ' Hz')
context.outStream = new Speaker({
    channels: context.format.numberOfChannels,
    bitDepth: context.format.bitDepth,
    sampleRate: context.sampleRate
})

fs.readFile(__dirname + '/../resources/audio/rain.wav', function(err, buffer) {
    if (err) throw err
    context.decodeAudioData(buffer, function(audioBuffer) {
        var soundSource = context.createBufferSource()
        soundSource.connect(context.destination)
        soundSource.buffer = audioBuffer
        soundSource.loop = true
        soundSource.start(0)
    })
    context.listener.setPosition(20, -5, 0); // not available in node-audio-web-api
})

```

> :rotating_light: Dead End: missing AudioListener class implementation!! ==> not possible to change the position of sound server side by using Audio Web API

#### With 3D Web engines

> :rotating_light: Dead End (similar as above)

* are all created for usage in browser 
     * need the browser's 'windows' object
* would also use the Web Audio API at the end

---

## ALTERNATIVE? 

### Use Node add on or write one in C++

* using OpenAL
     * open al using add on which we can specify for using multiple devices: 
     * code : https://github.com/jefftimesten/node-openal

### Editing / Customize Add-on code

`openal.cc`:

```cpp

// Enumerate OpenAL devices
	if (alcIsExtensionPresent (NULL, (const ALCchar *) "ALC_ENUMERATION_EXT") == AL_TRUE)
	{
		const char *s = (const char *) alcGetString(NULL, ALC_DEVICE_SPECIFIER);
		while (*s != '\0')
		{
			cout << "OpenAL available device: " << s << endl;
			while (*s++ != '\0');
		} 
		// ...


```

[according to tip on stackoverflow:](http://stackoverflow.com/questions/28960638/listing-all-devices-open-al-does-not-work)

> __change__ `ALC_ENUMERATION_EXT` to `ALC_ENUMERATION_EXT_ALL` 

> __change__ `ALC_DEVICE_SPECIFIER` to `ALC_ALL_DEVICES_SPECIFIER`!!

> __Thus, we get a list of all available devices!__


> :rotating_light: BUG!: [Mac OSX has an OpenAL bug due to old version used by CoreAudio](http://playcontrol.net/ewing/jibberjabber/defective_core_audio_mac_os.html)


and differentiation between different devices in `NodeOpenALDevice.cpp` : 

```cpp
// ... 

NodeOpenALDevice::NodeOpenALDevice() {
	// differentiate between different devices here
	// e.g. device = alcOpenDevice((const ALCchar *) "Built-in Output\0");
	device = alcOpenDevice(NULL);
    if(device==NULL) {
		std::cout << "cannot open sound card" << std::endl;
		return;
    }
};

//...
```

### Write Java application

* using OpenAL



