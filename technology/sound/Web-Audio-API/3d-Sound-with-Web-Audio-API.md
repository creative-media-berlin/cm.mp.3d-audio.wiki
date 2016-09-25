# 3d Sound with Web Audio API 

- [x] Which components to use
- [x] How to configure?
    - [x] Understand coordinate system


## Which components to use

Despite the AudioContext we will need the `AudioListener` which represents the audio listener and the `PannerNode` to setup the interpolation mode and to position the sound.

### [`AudioBufferSourceNode`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBufferSourceNode)

* This node will get a pointer to a buffer which includes the loaded and decoded audio data
* for every start (play) it has to be initialized new
* If there is an already running source it has to be stopped first 
* the destination (audio output) has to be set

```
 if(audioCtx.state == "playing") source.stop();
    source = audioCtx.createBufferSource();
    source.buffer = myBuffer;
    source.loop = false;
    source.connect(audioCtx.destination);
    source.start(0);
```

### [`AudioListener`](https://developer.mozilla.org/en-US/docs/Web/API/AudioListener)
![Screen_Shot_2016-01-29_at_23.33.16](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/3da6a8508206bf3e721728aafceb8205/Screen_Shot_2016-01-29_at_23.33.16.png)
[:paperclip: image source](https://developer.mozilla.org/en-US/docs/Web/API/AudioListener)

* understanding parameter see [...](#..)

```
    listener = audioCtx.listener;
    // right handed cartesian coordinate system
    // (0, 1, 0) --> listener faces in positive y axis
    // (0, 0, 1) --> z axis show up
    listener.setOrientation(0, 1, 0, 0, 0, 1);
```

### [`PannerNode`](https://developer.mozilla.org/en-US/docs/Web/API/PannerNode)
![Screen_Shot_2016-01-29_at_23.34.31](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/430ca9b6da1a66a4950cc25fc4c7c749/Screen_Shot_2016-01-29_at_23.34.31.png)
[:paperclip: image source](https://developer.mozilla.org/en-US/docs/Web/API/PannerNode)

* The in combination with the listener the panner node is core part for 3d (binaural) sound in javascript (Web Audio API)

* First, to hear anything, it has to be connected to the source (`AudioBufferSourceNode`)

```
var panner = audioCtx.createPanner();
source.connect(panner);
panner.connect(audioCtx.destination);
```

* panning model:
    * HTRF (Head related transfer function) or equalpower
    * since we use headphones we need the HRTF mode
    * more about that object [here](http://webaudio.github.io/web-audio-api/#idl-def-PanningModelType)

* distance model
    * choose between types: linear, inverse or exponential  (different calculations: [here](https://developer.mozilla.org/en-US/docs/Web/API/PannerNode/distanceModel)

```
    panner.panningModel = 'HRTF';
    panner.distanceModel = 'inverse';
    panner.refDistance = 100;
    panner.maxDistance = 10000;
    panner.rolloffFactor = 10;
    panner.coneInnerAngle = 360;
    panner.coneOuterAngle = 0;
    panner.coneOuterGain = 0;
    panner.setVelocity(0,0,0);
    panner.setOrientation(1,0,0);
```

* most important point: **setting the 3D position**

```
panner.setPosition(xPos, yPos, zPos);
```

## How to configure position?
### Understand coordinate system

* as shown in the diagrams above all calculations are based on the right handed cartesian coordinate system:

![right-hand-cartesian-soordinate-system](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/6d3b85d7143de74e3b109655b3a34025/right-hand-cartesian-soordinate-system.jpg)

* in the method `setOrientation()` the first 3 values define in which direction the listener is looking by setting it to 1 and all others to 0.

* the last 3 values define the position of the 3 axes (x,y,z) by defining the one that shows to the top (here z axis)  

```
    listener = audioCtx.listener;
    // right handed cartesian coordinate system
    // (0, 1, 0) --> listener faces in positive y axis
    // (0, 0, 1) --> z axis show up
    listener.setOrientation(0, 1, 0, 0, 0, 1);
```


---

# Example project:

[![Screen_Shot_2016-01-30_at_00.22.00](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/2ae2bc5a77076550c2b2b7cb9830299f/Screen_Shot_2016-01-30_at_00.22.00.png)](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/bluetooth-3d-audio-dev/code/web-audio-api/3d-sound-positioning)

[branch: bluetooth-3d-audio-dev code/web-audio-api/3d-sound-positioning](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/bluetooth-3d-audio-dev/code/web-audio-api/3d-sound-positioning)