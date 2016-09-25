# Sound synthesis

### Navigation

* [Audio buffering](#audio-buffering)
* [Generating sine wave values](#generating-sine-wave-values)

## Audio buffering
The goal is to set up memory space, where we store the audio information that we intend to output to the user. The so called audio buffer. To access any audio specific modules of the Web Audio API we first need to create an *AudioContext* which grants us access to the necessary functionality.

```javascript
var audioCtx = new AudioContext();
```

To be able to directly process direct audio information, the *ScriptProcessorNode* is used. To instantiate one, we call the *createScriptProcessor* with the following parameters.

>**bufferSize**
>The buffer size in units of sample-frames. If specified, the bufferSize must be one of the following values: 256, 512, 1024, 2048, 4096, 8192, 16384. If it's not passed in, or if the value is 0, then the implementation will choose the best buffer size for the given environment, which will be a constant power of 2 throughout the lifetime of the node.
This value controls how frequently the audioprocess event is dispatched and how many sample-frames need to be processed each call. Lower values for bufferSize will result in a lower (better) latency. Higher values will be necessary to avoid audio breakup and glitches. It is recommended for authors to not specify this buffer size and allow the implementation to pick a good buffer size to balance between latency and audio quality.

> **numberOfInputChannels**
> Integer specifying the number of channels for this node's input, defaults to 2. Values of up to 32 are supported.

> **numberOfOutputChannels**
> Integer specifying the number of channels for this node's output, defaults to 2. Values of up to 32 are supported.


```javascript
var scriptProcessor = audioCtx.createScriptProcessor(1024, 1, 1);
```

The actual filling of the buffer happens whenever the buffer is empty and gets triggered by the *onaudioprocess* event.

```javascript
scriptProcessor.onaudioprocess = function(event) {
  var buffer = event.outputBuffer.getChannelData(0);
  // fill buffer here
};
```

At last connect the *ScriptProcessorNode* to our *AudioContext* destination, to make the processed audio hearable to the user.

```javascript
scriptProcessor.connect(audioCtx.destination);
```

## Generating sine wave values
An example of what the buffer gets filled with is values of a sine wave. These values need to be recalculated every buffer run, so the phase of the sine wave is seamless and there is no hearable jump in the wave. Just imagine the buffer to be not as big as one cycle (or times any whole number) of the sine wave we want to output, there will always be a small hearable cut where the phases of the last wave and the current wave overlap.

![Sine_Wave](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/b3b58932c9af6e5002f54b172fcf1862/Sine_Wave.gif)

Below, there's an example code of a function that calculates sine wave values of a certain frequency, amplitude and taking in account the last sine waves angle to calculate seamless values.

```c
private int[] sinusWaveForm(double angle, double freq, int sampleRate, int frames, double maxAmp) {
    int[] output = new int[frames];

    double curphase =  angle;
    double incr = freq * Math.PI / sampleRate;
    incr = incr * 2;

    for (int i = 0; i < frames; i++) {
        double sinPhase = Math.Sin(curphase);
        output[i] = (int)Math.Round(sinPhase * maxAmp);

        curphase = curphase + incr;

        if (curphase >= _twoPi) {
            _sumPi = _sumPi + _twoPi;
            curphase -= _twoPi;
        }
        _angle = curphase;
    }
    return output;
}
```