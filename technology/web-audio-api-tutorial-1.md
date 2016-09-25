#  Audio Web API - Subtractive Synthesis #

## Browser make sound!

* The Web Audio API provides a powerful and versatile system for controlling audio on the Web, allowing developers to choose audio sources, add effects to audio, create audio visualizations, apply spatial effects (such as panning) and much more.

```javascript
var audioContext = new AudioContext()
```

* To generate and process sounds using the Web Audio API, you create a series of Nodes that connect together to form a signal path.


1. Create audio context
1. Inside the context, create sources — such as <audio>, oscillator, stream
1. Create effects nodes, such as reverb, biquad filter, panner, compressor
1. Choose final destination of audio, for example your system speakers
1. Connect the sources up to the effects, and the effects to the destination.


![01](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/37dbf8a1b4e34a530b85119a7d22e909/01.png)

## Generate a simple audio pitch


```javascript
var audioContext = new AudioContext()

var oscillator = audioContext.createOscillator()
oscillator.connect(audioContext.destination)
oscillator.type = 'sawtooth'

oscillator.start(audioContext.currentTime)
oscillator.stop(audioContext.currentTime + 2)
```

## Waveform Shape

You can change the shape of the generated wave by setting the oscillator.type property.

By default it is set to 'sine'.

Available shapes are 'sine', 'triangle', 'sawtooth', and 'square'.

`oscillator.type = 'square'`

## Setting Oscillator Frequency

* `oscillator.frequency` is an instance of `AudioParam`
* So to set the frequency of the oscillator to 880 Hz, you would do this:


```javascript

// woo finally something works!
oscillator.frequency.value = 880
```

--- 

**Exercise:** 
`Pass this exercise by modifying the code on the right so that the generated frequency is 220 Hz instead of the default 440 Hz.`

![02](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/3ed18e4a1d815e21ad40453c675216b5/02.png)

*Solution*

```javascript
var audioContext = new AudioContext()

var oscillator = audioContext.createOscillator()
oscillator.connect(audioContext.destination)

oscillator.type = 'sawtooth'
oscillator.frequency.value = 220

oscillator.start(audioContext.currentTime)
oscillator.stop(audioContext.currentTime + 2)
```

---

## Mapping Frequencies to Musical Notes

```

                         -3  -1   1       4   6       9   11
                       -4  -2   0   2   3   5   7   8   10  12
  .___________________________________________________________________________.
  :  | |  |  | | | |  |  | | | | | |  |  | | | |  |  | | | | | |  |  | | | |  :
  :  | |  |  | | | |  |  | | | | | |  |  | | | |  |  | | | | | |  |  | | | |  :
  :  | |  |  | | | |  |  | | | | | |  |  | | | |  |  | | | | | |  |  | | | |  :
<-:  |_|  |  |_| |_|  |  |_| |_| |_|  |  |_| |_|  |  |_| |_| |_|  |  |_| |_|  :->
  :   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   :
  : A | B | C | D | E | F | G | A | B | C | D | E | F | G | A | B | C | D | E :
  :___|___|___|___|___|___|___|___|___|___|___|___|___|___|___|___|___|___|___: 
    ^                           ^           ^               ^           ^
  220 Hz                      440 Hz      523.25 Hz       880 Hz     1174.65 Hz
(-1 Octave)                 (middle A)                 (+1 Octave)
```



Chromatic note frequencies are slightly tricky to calculate because the frequency doubles every octave (12 semitones) you go up.

Changing the frequency from `440` to `880` would go up one octave, or `+12` semitones.

The formula for this is `baseFrequency * Math.pow(2, noteOffset / 12)`.

So if you wanted to transpose from middle A up 7 semitones to E, you would do the following:

```
oscillator.frequency.value = 440 * Math.pow(2, 7 / 12) // 659.255...
```

This works going down as well. Here we **transpose down 14 semitones to G**:

```
oscillator.frequency.value = 440 * Math.pow(2, -14 / 12) // 195.998...
```
### A slightly easier way

Instances of OscillatorNode also have a `detune` **AudioParam**, which allows you to specify transposes in `100ths of semitones`.

So using detune, if you wanted to transpose from middle A up 7 semitones to E, you would do the following:

```
oscillator.detune.value = 700 // noteOffset * 100
```

We will be using the detune method for the remainder of this section.

---
**Exercise:**
Pass this exercise by modifying the code on the right so that the generated `frequency` is middle C instead of the default middle A.

![03](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/025fb3c90fcd27b86a73578fe4e891cd/03.png)

*Solution*

```javascript
var audioContext = new AudioContext()

var oscillator = audioContext.createOscillator()
oscillator.connect(audioContext.destination)

oscillator.type = 'sawtooth'
// oscillator.frequency.value = 440 * Math.pow(2, 3/12)
// or

oscillator.detune.value = 300
oscillator.start(audioContext.currentTime)
oscillator.stop(audioContext.currentTime + 2)
```
---

## Scheduling Events

Like we saw in the previous example, we need to specify the start and stop time of each generator node. This is specified relative to audioContext.currentTime which is time in seconds since the AudioContext was first created.

---

**Exercise:**
Complete the `play()` function on the right so that the sequence is played correctly.

![04](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/56653e8422fac9412d44f04ff18d8b25/04.png)

*Solution*

```javascript
var audioContext = new AudioContext()

play(0, 3, 0.5)
play(1, 10, 0.5)
play(2, 15, 0.5)


function play(delay, pitch, duration) {
  var startTime = audioContext.currentTime + delay
  var endTime = startTime + duration
  var oscillator = audioContext.createOscillator()
  oscillator.connect(audioContext.destination)
  
  oscillator.type = 'sawtooth'
  oscillator.frequency.value = 440 * Math.pow(2, pitch / 12)
  
  oscillator.start(audioContext.currentTime + delay)
  oscillator.stop(audioContext.currentTime + delay + duration)
}
```

---

## Filter

* e.g Applying 'High' and 'Lowpass' Filter

```javascript
// ...
  var oscillator = audioContext.createOscillator()
  var filter = audioContext.createBiquadFilter()
  filter.connect(audioContext.destination)
  
  filter.type = 'highpass'
  filter.frequency.value = 10000

  oscillator.connect(filter)

  oscillator.type = 'sawtooth'
  oscillator.detune.value = pitch * 100 

  oscillator.start(startTime)
  oscillator.stop(endTime)

```

### Lowpass

The lowpass filter is the default type. It allows all signals with a frequency lower than frequency to pass and attenuates all signals with higher frequency.

```javascript
// filter out all frequencies above 500 Hz
filter.type = 'lowpass'
filter.frequency.value = 500
```

### Highpass

Works the same as the lowpass, except the other way around. All signals with a frequency higher than frequency are allowed and anything lower is attenuated.

```javascript
// filter out all frequencies below 3000 Hz
filter.type = 'highpass'
filter.frequency.value = 3000
```

### Bandpass

Only allows frequencies that are within a certain tolerance of frequency specified by Q.

The greater the Q value, the smaller the frequency band.

```javascript
// filter out all frequencies that are not near 1000 Hz
filter.type = 'bandpass'
filter.frequency.value = 1000
filter.Q.value = 1
```

---

**Exercise:**
Modify the code on the right so that the audio is `filtered` to `remove` all frequencies `lower` than 10000 Hz.

![05](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/9adddfa51a0f4552bbff2748097377e1/05.png)

*Solution*

```javascript
var audioContext = new AudioContext()

play(0, 3, 0.5)
play(1, 10, 0.5)
play(2, 15, 0.5)

function play(delay, pitch, duration) {
  var startTime = audioContext.currentTime + delay
  var endTime = startTime + duration

  var oscillator = audioContext.createOscillator()
  var filter = audioContext.createBiquadFilter()
  filter.connect(audioContext.destination)
  
  filter.type = 'highpass'
  filter.frequency.value = 10000

  oscillator.connect(filter)

  oscillator.type = 'sawtooth'
  oscillator.detune.value = pitch * 100 

  oscillator.start(startTime)
  oscillator.stop(endTime)
}
```
---

## Modulating Audio Parameters

An `AudioParam` can be set to a specific value as we did in the previous lesson, but it can also be set to change over time.

Here we will ramp the filter frequency from 200 Hz to 6000 Hz over 2 seconds:

```javascript
// preset value to avoid popping on start
filter.frequency.value = 200

// schedule the start time
filter.frequency.setValueAtTime(200, audioContext.currentTime)

// ramp the value, and set end time!
filter.frequency.linearRampToValueAtTime(6000, audioContext.currentTime + 2)
```

`setValueAtTime(value, time)`

Schedules an instant change to the value of the AudioParam at a precise time, as measured against AudioContext.currentTime.

`linearRampToValueAtTime(value, endTime)`

Schedules a gradual linear change in the value of the AudioParam. The change starts at the time specified for the previous event, follows a linear ramp to the new value given in the value parameter, and reaches the new value at the time given in the endTime parameter.

`exponentialRampToValueAtTime(value, endTime)`

Schedules a gradual exponential change in the value of the AudioParam. The change starts at the time specified for the previous event, follows an exponential ramp to the new value given in the value parameter, and reaches the new value at the time given in the endTime parameter.

---
**Exercise:**

Modify the code on the right so that each note has a `highpass` filter that sweeps from `10000 Hz` to `500 Hz` over the duration of the sound (`linear`).

![06](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/4b923c323aa6d3661c8636ff50a63e5d/06.png)

*Solution*

```javascript
var audioContext = new AudioContext()

play(0, 3, 0.5)
play(1, 10, 0.5)
play(2, 15, 0.5)

function play(delay, pitch, duration) {
  var startTime = audioContext.currentTime + delay
  var endTime = startTime + duration

  var filter = audioContext.createBiquadFilter()
  filter.connect(audioContext.destination)
  filter.type = 'highpass'
  filter.frequency.value = 10000

  var oscillator = audioContext.createOscillator()
  oscillator.connect(filter)
  
  // schedule the start time
  filter.frequency.setValueAtTime(10000, startTime)
  // ramp the value, and set end time!
  filter.frequency.linearRampToValueAtTime(500, endTime)

  oscillator.type = 'sawtooth'
  oscillator.detune.value = pitch * 100 

  oscillator.start(startTime)
  oscillator.stop(endTime)
}
```
*******************

## Add an envelope

**Scheduling attack and release**

Just like with BiquadFilterNode.frequency in the previous example, we can sweep the value of `amp.gain` over time. Though for the purposes of `attack` and `release` envelopes, it sounds a lot nicer (and is easier) to use setTargetAtTime.

`audioParam.setTargetAtTime(targetValue, startTime, timeConstant)` **!**

Schedules the start of a change to the value of the AudioParam. The change starts at the time specified in startTime and exponentially moves towards the value given by the target parameter. The exponential decay rate is defined by the timeConstant parameter, which is a time measured in seconds.

**Attack**
If we want to soften the "attack" of the sound (the start), we can sweep the value from 0 to 1:

```
#!javascript 
amp.gain.value = 0
amp.gain.setTargetAtTime(1, audioContext.currentTime, 0.1)
```

**Release**
If we want to soften the "release" of the sound (the tail end), we can sweep the value back to 0.

```
#!javascript 
var endTime = audioContext.currentTime + 2
amp.gain.setTargetAtTime(0, endTime, 0.2)
```

Keep in mind that if you are going to add a release envelope to a sound, the sound needs to keep playing until the release sweep finishes, otherwise it will just stop.

```javascript 
// provide enough time for the exponential falloff
oscillator.stop(endTime + 2)
```

* **Change Volumne (Gain)**

```javascript 
var amp = audioContext.createGain()
amp.connect(audioContext.destination)
oscillator.connect(amp)

// halve the output volume
amp.gain.value = 0.5 
```

*Example for soft attack and release:*

```javascript
var startTime = audioContext.currentTime 
var endTime = audioContext.currentTime +2
var oscillator = audioContext.createOscillator()

oscillator.type = 'sawtooth'
oscillator.detune.value = 100 

var amp = audioContext.createGain()
amp.connect(audioContext.destination)
amp.gain.value = 0
amp.gain.setTargetAtTime(1, startTime, 0.1)
amp.gain.setTargetAtTime(0, endTime, 0.2)


oscillator.connect(amp)
oscillator.start(startTime)
oscillator.stop(endTime+2)
```

![07](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/80652254ad0e8184bd972dac0d17e710/07.png)

---
**Exercise:**

Modify the code on the right so that each note has an attack with a time constant of `0.1` and a release with a time constant of `0.2` (exponential decay).

```javascript
var audioContext = new AudioContext()

play(0, 3, 0.5)
play(1, 10, 0.5)
play(2, 15, 0.5)

function play(delay, pitch, duration) {
  var startTime = audioContext.currentTime + delay
  var endTime = startTime + duration
    
  var oscillator = audioContext.createOscillator()

  oscillator.type = 'sawtooth'
  oscillator.detune.value = pitch * 100 
  
   var envelope = audioContext.createGain()
  envelope.connect(audioContext.destination)
// === audioParam.setTargetAtTime(targetValue, startTime, timeConstant) ===
  envelope.gain.value = 0
  envelope.gain.setTargetAtTime(1, startTime, 0.1)
  envelope.gain.setTargetAtTime(0, endTime, 0.2)
  
  oscillator.connect(envelope)

  oscillator.start(startTime)
  oscillator.stop(endTime+2)  
}
```

![08](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/40c2516eeb23c014a1ce05c3a72fdfa7/08.png)

---

## Vibrato

### Modulating Audio Parameters with Nodes

As well as setting the time events manually as in previous lessons, you can use an **AudioNode** to modulate the value.

The easiest way to use this is with an **OscillatorNode** with it's `frequency` set to something low that we can perceive (< 20 Hz).

Here we create a simple tremolo effect, where the gain will oscillate between 0 and 2 at 5 Hz.

```javascript
var amp = audioContext.createGain()
amp.connect(audioContext.destination)
oscillator.connect(amp)

var lfo = audioContext.createOscillator()
lfo.frequency.value = 5
lfo.connect(amp.gain)
```

We also need to remember to start and stop our `lfo` oscillator accordingly.

```javascript
// sync start time
oscillator.start(audioContext.currentTime)
lfo.start(audioContext.currentTime)

// sync end time
oscillator.stop(audioContext.currentTime+2)
lfo.stop(audioContext.currentTime+2)
```

**Modulating Pitch**

If we want to add a vibrato effect (i.e. pitch modulation) to an oscillator, we can use a similar technique to above, except we'll need to amplify the output of the lfo before we connect it to oscillator.detune.

This example modulates the detune value by +/- 100 cents at 2 Hz.

```javascript
var vibrato = audioContext.createGain()
vibrato.gain.value = 100
vibrato.connect(oscillator.detune)

var lfo = audioContext.createOscillator()
lfo.connect(vibrato)
lfo.frequency.value = 2

lfo.start(audioContext.currentTime)
lfo.stop(audioContext.currentTime+2)
```

---
**EXAMPLES:**


```javascript
// #1

var startTime = audioContext.currentTime 
var endTime = audioContext.currentTime +2
var oscillator = audioContext.createOscillator()

oscillator.type = 'sawtooth'
oscillator.detune.value = 100 

var amp = audioContext.createGain()
amp.connect(audioContext.destination)
amp.gain.value = 1
oscillator.connect(amp)

oscillator.start(startTime)
oscillator.stop(endTime+2)

```

![09](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/1c797c5222b245425b38383818429c54/09.png)

```javascript
// #2

// ... oscillator and time setup

var amp = audioContext.createGain()
amp.connect(audioContext.destination)
amp.gain.value = 0
amp.gain.setTargetAtTime(1, startTime, 0.1)
amp.gain.setTargetAtTime(0, endTime, 0.2)
oscillator.connect(amp)

oscillator.start(startTime)
oscillator.stop(endTime+2)

```

![10](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/ec8d34de001f1b6ffb5b4ff9e38c7502/10.png)

```javascript
// #3 

// ... oscillator and time setup

var amp = audioContext.createGain()
amp.connect(audioContext.destination)
amp.gain.value = 1
oscillator.connect(amp)

// second iscilator (Low frequency ocillator)
var lfo = audioContext.createOscillator()
lfo.frequency.value = 1
lfo.connect(amp.gain)

oscillator.start(startTime)
lfo.start(startTime)
oscillator.stop(endTime+2)
lfo.stop(endTime+2)

```

![11](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/7bff6c79ec1f561dbbf230b8ba4b77f1/11.png)

```javascript
// #4

// ... oscillator and time setup

var amp = audioContext.createGain()
amp.connect(audioContext.destination)
amp.gain.value = 0
amp.gain.setTargetAtTime(1, startTime, 0.1)
amp.gain.setTargetAtTime(0, endTime, 0.2)
oscillator.connect(amp)

var lfo = audioContext.createOscillator()
lfo.frequency.value = 1
lfo.connect(amp.gain)	// but this time the gain changes of time! -> unregular pattern

oscillator.start(startTime)
lfo.start(startTime)
oscillator.stop(endTime+2)
lfo.stop(endTime+2)

```

![12](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/0f2f91f9e310c322b11365a3fe816c70/12.png)

```javascript
// #5

// ... oscillator and time setup

var amp = audioContext.createGain()
amp.connect(audioContext.destination)
amp.gain.value = 0
amp.gain.setTargetAtTime(1, startTime, 0.1)
amp.gain.setTargetAtTime(0, endTime, 0.2)
oscillator.connect(amp)

var vibrato = audioContext.createGain()
vibrato.gain.value = 100
vibrato.connect(oscillator.detune)


var lfo = audioContext.createOscillator()
lfo.frequency.value = 1
lfo.connect(vibrato)


oscillator.start(startTime)
lfo.start(startTime)
oscillator.stop(endTime+2)
lfo.stop(endTime+2)

```

![13](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/9aa49a349cdc37284c4aeb44de48d33f/13.png)

```
#!javascript
// #6

lfo.frequency.value = 2
```

![14](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/e7d16e219843002e03a2992db4d0ee28/14.png)

```
#!javascript
// #7

lfo.frequency.value = 3
```


![15](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/60bb784365844718f7f1eeeaafd5fdd4/15.png)



---
**Exercise:**

Modify the code on the right so that `each note` has a `5 Hz` vibrato of +/- 30 `cents`.

```javascript
var audioContext = new AudioContext()

play(0, 3, 0.5)
play(1, 10, 0.5)
play(2, 15, 0.5)

function play(delay, pitch, duration) {
  var startTime = audioContext.currentTime + delay
  var endTime = startTime + duration

  var oscillator = audioContext.createOscillator()
  oscillator.type = 'sawtooth'
  oscillator.detune.value = 100 * pitch
  
  var amp = audioContext.createGain()
  amp.connect(audioContext.destination)
  amp.gain.value = 0
  amp.gain.setTargetAtTime(1, startTime, 0.1)
  amp.gain.setTargetAtTime(0, endTime, 0.2)
  oscillator.connect(amp)
  
  var vibrato = audioContext.createGain()
  vibrato.gain.value = 30
  vibrato.connect(oscillator.detune)
  
  
  var lfo = audioContext.createOscillator()
  lfo.frequency.value = 5
  lfo.connect(vibrato)
  
  oscillator.start(startTime)
  lfo.start(startTime)
  oscillator.stop(endTime+2)
  lfo.stop(endTime+2)
}
```

![16](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/5c9694f378c1c0c0fc79bfa9fd5aaac1/16.png)
---
