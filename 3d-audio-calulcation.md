The web audio api provides a few methods to calculate 3D audio. Most of the calculation process is done by the "panner" object. A panner declares a relationship between the listener and the given sound source where the panner is created from. 

There are three different distance models which declare how the volume of a sound is calculated through the distance between the listener and the sound source:

- linear
- exponential
- inverse

The linear distance model is the only one which can have a volume (or also called gain) value of zero. The other two will always calculate a gain value greater than zero. The linear distance model sounds not very much realistic because the volume of a sound source goes down by the formular 1 : distance value and not linear. That is the reason why we build our own gain calculation models, which are four in total. 
 
## Custom Distance Models

The y-axis is representing the gain (g) and the x-axis represents the distance (d) of the listener to the sound source. All calculations have the properties to start with the value 1 and decrease to the given plate center on the x-axis, which will be declared by the maximum distance (m) value of the sound source.

### Continous
Formula: 
![continous_formula](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image1.png)

![continoues](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image2.png)


### Slow
Formula:
![slow_formula2](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image3.png)

![slow](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image4.png)

### Fast
Formula:
![fast_formula](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image5.png)

![fast](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image6.png)

### Steep
Formula:
![steep_formula](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image7.png)

![steep](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image8.png)


# Binaural Hearing

To accomplish the listing model of the human ear we had to use the so called Head-Related-Transfer-Function. This function defines how much the left or the right ear will hear if a sound is coming from a defined direction in dependence of the frequency contents. We used a class called: BinauralFIR from the site: https://github.com/Ircam-RnD/binauralFIR which is under the BSD-3-Class licence model. 

This class contains a custom panner which accomplish a much better HRTF then the standard model of the Web-Audio-Api. To setup the orientation of this panner it needs an azimuth and an elevation value. The azimuth describes where the sound is standing to the listener on the horizontal axis and the elevation how high the sound is in dependence to the listener.

Because the panner is part of the sound and not of the listener, we need to think backward. 
If the listener is looking at a sound with 0° of azimuth and 0° in elevation the sound will stay in front of the listener. When the listener moves her view the sound source will stay on the same spot but not in dependence to the new listener coordinate system. If the listener is rotating in 90° on the horizontal axis, the sound will be rotating -90° because the listener coordinate system is always the focus.

![viewDirection_explanation](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image9.png)

The player which also represents the listener will give us a view direction as an XYZ-vector. So we had to convert the cartesian coordinate system to a sphere coordinate system. 

![image](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image11.png)

Source: https://de.wikipedia.org/wiki/Kugelkoordinaten#/media/File:Kugelkoord-def.svg, 2016-09-03

The shifting process is: 

sphere.**x** = cartesian.**z**

sphere.**y** = cartesian.**x**

sphere.**z** = cartesian.**y**


What we are trying to archive is to find the azimuth *(phi)* and elevation *(theta)* differences between the view direction of the listener and the current sound position which we are analyzing. The azimuth or also called phi value is going from -180 ° to +180° degrees.  The elevation or theta value has instead a range from -90° up to +90°. 

![sphere_calc_explanation](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image12.png)

Let's assume the listener is in the middle of the playground (0.5, 0, 0.5) and the sound is floating on the left side to the listener (1.0, 0.5, 0.5). The listener is looking directly forward (0.0, 0.0, 1.0). 

![vectors](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image13.png)

At first we need to calculate the vector between the listener to the sound position. It is important to notice that this calculation for phi goes from the sound  to the listener position and for theta it needs to be the other way around.

![soundVectorCalc](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image14.png)

The second step is to shift these vectors so we can use them inside a
 sphere coordinate system. It is important to notice that the new z-coordinate needs to be negotiated because we are working with a right handed coordinate system where the z-axis is upside down.

![vectors_to_sphere](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image15.png)


The third step is to calculate the phi value of the SL vector and the theta value of the LS vector. The calculation for phi and theta goes as follows:

![phi_theta_calc](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image16.png)

So we need to put in the coordinates from the vectors. The phi and theta of the view direction has to be known, in our project case we read those values from the gyroscopes of our mobile devices directly:

![calc_phi_theta_values](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image17.png) 

Last but not least we calculate the difference (delta) between the phis and thetas. The delta phi will be calculated by the view direction phi minus the SL phi. Delta theta is calculated by the LS theta minus the view direction theta. 

![theta_phi_results](https://github.com/creative-media-berlin/cm.mp.3d-audio/wiki/Images/3d-audio/image18.png)

These results for phi can be used as azimuth value and the theta value for the elevation entry to setup the hrtf panner.

# In code
------

The experimental tracked data for calculate the sound by HRTF gives us an authentic sound experience. The data set (the hrtf table) is used to setup a custom panner for every angle of the player's head (view direction). The data set itself and the internal calculation is done by a library we use called [BinauralFIR](https://github.com/Ircam-RnD/binauralFIR). We have to determine the angles **Phi** and **Theta** in the polar coordinates system and these values are needed for the hrtf calculation.

View direction to angles see:

`function calcHRTFOrientation(soundPos, listenerPos, viewDirection) ` inside  [`scene.js`](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/master/code/Final_project/server-game-logic/data/models/sound/sceneModel.js)

For every view direction change we do a new calculation:

see `SceneModel.prototype.updateViewDirection = function (viewDirection)`:

```javascript
    var hrtfOrientation = calcHRTFOrientation(collectableSound.position, self.listener.position, viewDirection)
    collectableSound.updateHRTFOrientation(hrtfOrientation[0], hrtfOrientation[1])
```

where `hrtfOrientation[0]` represents **Phi** and  `hrtfOrientation[1] ` **Theta**.

We  import the script inside the `index.html`, that they are available globally for the code base:

```javascript
<script src="resources/extern_scripts/binaural-fir.min.js"></script>
 <script src="resources/extern_scripts/complete_hrtfs.js"></script>
```

Inside the `scene.js`([see file here](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/blob/master/code/Final_project/server-game-logic/data/models/sound/sceneModel.js))  model we prepare more than 700 buffer and put them into an array which is used later to set up `binauralFIRNode`s. 

```javascript
// HRTF files loading
  for (var i = 0; i < hrtfs.length; i++) {
    var buffer = this.audioContext.createBuffer(2, 128, 44100);
    var bufferChannelLeft = buffer.getChannelData(0);
    var bufferChannelRight = buffer.getChannelData(1);
    for (var e = 0; e < hrtfs[i].fir_coeffs_left.length; e++) {
      bufferChannelLeft[e] = hrtfs[i].fir_coeffs_left[e];
      bufferChannelRight[e] = hrtfs[i].fir_coeffs_right[e];
    }
    hrtfs[i].buffer = buffer;
  }
```
