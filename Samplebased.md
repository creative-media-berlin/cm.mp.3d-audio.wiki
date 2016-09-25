## Sample-based Audio

Digital audio in general is based on samples where for a given time (x) a value y has to exist. If you compare an analog signal with a digital you will see an approximation of the original signal. The analog signal has a wider range (up to infinity) of values to recreate the original input signal. The digital signal has only a given set to recreate these values so it will not be that accurate. 
![Bildtitel](http://www.centerpointaudio.com/Images/Analog-Digital%20frequency%20examples.png)

### Properties

#### Samplerate
The samplerate defines a time domain how many samples will be need to record or play one second of audio. If you have a samplerate of 44.1 kHz it means you need 44100 values in the x-coordinate to represent one second of audio. Here is a more visual approach: 

![samperateExample](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/6afedf16760178725d605c2b0802877d/samperateExample.png)

The left side contains less pixel information than the right side of the same motive. You would loss information if the pixel scale or for our audio case the samplerate is to small. You could also image an old record player for vinyl. If an album was recorded with 33^(1/3) rounds per minute and you would play it with 45 the record will be faster moved then it should be. So the sound will be sped up and it wouldn't approach the original signal which was intended.
 
#### Bitrate
The bitrate defines the resolution to represent the amplitude of the signal. If you set the bitrate to 8 bit you will have a value range from 0 to 255 or from -127 to 128. The amplitude could be only described by these values. If you want to have a more detailed wave you would need a higher bitrate like 16 bit. Here goes the range from 0 to 65535 or -32767 to 32768. 

Here follows a visual example again:

![bitDepthExample](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/8cf2e224e1826cd3ce675c2dc2ef9d4b/bitDepthExample.png)

There only 4 colors on the left side while 256 colors exist on the right. The scale is the same but the bitrate is different. If you want to have a better recreation of the original motive, the bitrate should be high enough to represent it as close as possible. 


### Creation of an Oscillator
This example is about how to use a simple oscillator from the Web-Audio-API to create sample values and play them directly through your browser.

1. Open up a text editor and create an HTML-file with the following code:
  ```html
<!DOCTYPE html>
<html>
    <head>
        <title>Play Oscillator</title>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    </head>
    <body>
    <button type="button" onclick="javascript:playOscillator()">Play</button>
   	<label id="lbFreq">Frequency:</label>	
   	<input type="text" id="freq" value = "220"/>
    <button type="button" onclick="javascript:stopOscillator()">Stop</button>

    </body>
   	<script type="text/javascript" src= "./oscillatorScript.js"></script>
</html>
   ```
2. Create a new JavaScript-file with the name oscillatorScript.js in the project folder and write the following code:
  ```javascript

    	window.AudioContext = window.AudioContext||window.webkitAudioContext;
		var audioContext = new AudioContext();
		var oscillator = audioContext.createOscillator()
		oscillator.connect(audioContext.destination)
		var isPlaying = false

		//play the oscillator
		//if its already playing, stop it first
		function playOscillator(){

			if(isPlaying) stopOscillator(); 
			oscillator = audioContext.createOscillator()			
			
			var freq = document.getElementById("freq").value	
			freq = Number(freq) 

			oscillator.type = 'sine'
			oscillator.frequency.value = freq 
	
			oscillator.connect(audioContext.destination)
			oscillator.start()
			isPlaying = true

		}

		//stops the oscillator
		function stopOscillator(){
			if(!isPlaying) return
			oscillator.stop()
			oscillator.disconnect();
			isPlaying = false
		}
  ```

Now you can use your HTML file to use the Web-Audio-API to create a simple oscillator which is kind of the simplest digital synthesizer you can use.