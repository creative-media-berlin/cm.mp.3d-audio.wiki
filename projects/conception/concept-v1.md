# Concept - 3D Sound Enviroment

***

Table of contents
* [Project Description](#project-description)
* [Idea](idea)
    * [Hardware components / Sound Input](#hardware-components-sound-input)
    * [Server-Client-Structure](#server-client-structure)
    * [Virtual audio based scenery](#virtual-audio-based-scenery)
    * [Collectibles](#collectibles)
* [Game / 3D sceneries](#game-3d-sceneries)
    * [Source of sound samples](#source-of-sound-samples)
    * [3D Sound environment](#3d-sound-environment)
    * [3D Sound with Audio Web API and engines](#3d-sound-with-audio-web-api-and-engines)
* [Tracking user positions](#tracking-user-positions)
* [Tracking face directions](#tracking-face-directions)

***

* [Evaluation](#evaluation)

***


# Project Description

This project will focus on research and implementation of a game that allows the user to jump into an imaginary world. The world is based on a manipulated 3D sound environment which could be a setting of a forest or a beach, for example. Bluetooth headphones are used to feed the player with the server side calculated sound. The user relies on his sense of hearing to orientate through the scene. In addition to the ambient sound, we will introduce moving items, which can be distinguished by a remarkable sound. Their function is to be caught or collected by the player or even by one of the player in a multiplayer game. 

In a single player game the player wins when he collects a specific amount of those items, whereas in a multi player version the game ends after all items are collected and the player with the most collected items wins.

The all over purpose of this project is the creation of a pure audio base experience, far away from the ordinary way to interact via a visual interface.  


## Idea
### Hardware components / Sound Input

Server side computed 3D realistic sound will be sent to the user via Bluetooth. Therefore, the user will be equipped with a Bluetooth headphone with an Arduino board attached to it. 

![IMG_1341](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/4f6e554b1e2cdb66d762f53ed1988592/IMG_1341.PNG)

The actual data will be sent from the Arduino board including various modules, such as  WiFi, compass and accelerometer sensor. While the WiFi shield is used to transmit data to the server, the compass or accelerometer module can be used to track head movements. 
Tracking the user’s position within a room a Pozyx module (see “Research Questions - Tracking User Positions”) can also be attached to the headphone or is done by analyzing live pictures from the ceiling of the room.

Taking all of the previous research into account a possible technology stack might look like the following:

**Server-Client-Structure**
![Screen_Shot_2015-11-11_at_22.40.10](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/a32a1a04f253f91313fb89a6797a2669/Screen_Shot_2015-11-11_at_22.40.10.png)

The server software will run on a laptop and collect all positional and head tracking data either through the attached arduino with sensors or by analyzing live pictures from a webcam or Kinect camera. The arduino itself will run a client software gathering the sensor data and sending them back to the server. 
The transmission between arduino and server will be performed through a wifi connection, whereas the connection to the camera will be a USB wired solution. With the tracking data the server will calculate accurate 3D sounds and send them back to the corresponding headphones via a Bluetooth connection. The whole process will be optimized to run as close to real-time as possible to maintain a minimum latency for the user and its sound environment.

# Experiment!

```
!! We will try to use only Bluetooth to send the sound to multiple sinks (headsets) that only bluetooth headsets are necessary for playing
```


### Virtual audio based scenery

![IMG_1347](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/1191bbedb9eb3e0175ab8cdfad09e7d3/IMG_1347.PNG)

Based on a variety of different and manipulated sound samples it will be possible to establish a realistic 3D ambience. The resulting illusion of a different surrounding environment could be a scenery in a noisy city, a forest, a beach or a rainy day. Sound samples such as rain drops, sound of the sea, seagulls, etc. can be stretched, repeated and placed into the existing three-dimensionality. The whole scenery will be assembled sample by sample and by calculating the exact xyz position as well as the sound intensity. The xyz position of the sound’s origin always changes according to the listener’s spatial position (more detailed in [3D Sound environment](#3d-sound-environment)).

In a multiplayer mode the user can also hear the movements of the other player. According to the current virtual surface, the user walk on, every step will resolve in a sound such as the sound of stepping on sand or into a water puddle. So even if the player would walk around with closed eyes he knew the position of his defenders.

### Collectibles

![IMG_9559](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/7a85438b8a279b709dbdc595fe7bfbfc/IMG_9559.jpeg)

In addition to the environmental sounds, the player will recognise one suspicious sound from a very specific location in the room. The user will have to locate the spacial source of the audio signal and to physically move towards this location in order to collect the item and to make a point. 

The items could be located on the ground, in a upper corner of the room or any other arbitrary horizontal and vertical position in the room.

To enhance the level of difficulty the item will move away from the user by changing the direction randomly. But to give the user a chance to catch them they always will rest for a specific duration in one place. From level to level the time of a sound item’s rest in a specific location could be increased and the speed of moving would be increased.

# Research Questions
## Game / 3D sceneries

### Source of sound samples

The website freesound.org seems to be a very good resource for a high variety of sound samples and they are available for free. Their database includes sounds for oceans, rain samples, foot step noises on different floors, etc. so there should be all sound we need in order to build our different sceneries.
According to the common licence [1](http://creativecommons.org/licenses/by/3.0/) restrictions, all the samples are free to use, adapt and to share for any purpose even for commercial use cases. But the author must get an “appropriated credit”, which means that we have to mention each author of every sample we will use in our application.


### 3D Sound environment

Natural human hearing is affected by different aspects. At first we have to describe the space of human hearing. The description is called a “Head-Related-Coordinate- System”. This system is separated into different sectors.

To create the illusion sound is coming from different angles, the source material has to be converted for many sectors differently.

[2](https://iobridger.wordpress.com/spatial-sonification-of-data-2/ sound-synthesis-sonification-and-spatialization/spatialization/acoustics/coordinate-system/
) To manipulate the sound in the horizontal plane it is necessary to know about the two main aspects of directional sensitivity.
One is the volume of the sound source. The volume will be also described as **Interaural Level Difference**. If a sound gets louder the listener has the feeling being nearer to the source. The second aspect is called **Interaural Time Difference**. If a sound comes in front of the listener, the sound waves will travel to his ears in the same amount of time. If the sound is a few angles out of the center maybe 30° to the left, the left ear will recognize the sound earlier than the right. 

If the listener should think sound is more coming from up- or downwards, the sound source needs to be wide broad in his frequency spectrum and needs frequency parts above 7kHz. 
If the sound should switch between front- and backwards the audio signal must be wide broaded too, but it needs a cut-of frequency between 2 und 8 kHz.  This principles are called “Blauertsche Bänder”. 

If we want to create the illusion of a real space on headphones it will be necessary to recreate the physical formula of the ears. This process is called Head-Related-Transfer-Function (HRTF). Sound travels from his source to a listener and receives the traveling waves in another shape than the original. This is caused by the head, torso and by the pinna of the ears. This shaping effect on the frequency domain will be regularly recorded with microphones or can be calculated with imagned values of a sphere instead of a real head. The outcome is a table with angles in the horizontal and vertical plane with the recorded magnitude of each frequency.

The Head-Related-Transfer-Function goes as follow: 

![Screen_Shot_2015-11-11_at_22.48.44](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/9c8a47faf73ab20ba113789db549f09b/Screen_Shot_2015-11-11_at_22.48.44.png)

* PL, PR:	measured sound pressure levels in relationship to the calculated table
* r:		distance between source and listener
* θ:		elevation angle
* φ:		azimuth angle of the source position from the listener's perspective
* f:		current frequency
* a:		parameters which specify human body parts (example: head radius)

P0 is the sound pressure level outgoing from the center of the head if it wouldn’t be there.
The formula for P0 is: 

![Screen_Shot_2015-11-11_at_22.48.50](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/7cf3bfb3032c7978e4e96c776529de84/Screen_Shot_2015-11-11_at_22.48.50.png)

* p0 :		density of the medium (air)
* c :		speed of sound
* Q0:		sound intensity at the source point					
* k = 2πf/c:	number of waves
* exp(-jkr):	transmission of outward waves with distance

### 3D Sound with Audio Web API and engines

Testing different game engines available for javascript, [PlayCanvas](https://github.com/playcanvas/engine) seems to be a good library. This library supports for building a 3D visual output, which we will need during development and it introduces 3D Positional audio via Web Audio API. Demonstrating the acoustic effect of a sound sample moving through 3D space, here is a link to a first code example using PlayCanvas and the Audio Web API. The the code example the sound sample changes its position (radius, height and angle) as if it would be an object running circle vise from the front to the back of a 3D room.

[branch js-engine-test](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/commits/js-engine-test)

```javascript
// Create a PlayCanvas application
var canvas = document.getElementById("application-canvas");
// Create the application and start the update loop
var app = new pc.Application(canvas);
app.start();
app.assets.loadFromUrl("audio/162620__nathanaelsams__walking-in-the-forest.wav", "audio", function (err, asset) {
    entity = new pc.Entity();
    entity.addComponent("audiosource", {
        assets: [
            asset.id
        ],
        loop: true,
        pitch: 1.7
    });
    app.root.addChild(entity);
    // start the audio
    entity.audiosource.play("162620__nathanaelsams__walking-in-the-forest.wav");
    var angle = 135;
    var radius = 3;
    var height = 0;//1.1;
    app.on("update", function (dt) {
        angle += 30*dt;
        if (angle > 360) {
            angle -= 360;
        }
        entity.setLocalPosition(radius * Math.sin(angle*pc.math.DEG_TO_RAD), height, radius * Math.cos(angle*pc.math.DEG_TO_RAD));
        entity.setLocalEulerAngles(0, angle+90, 0);
    });
});
```

Furthermore, the library also provides a simple and clear way of asynchronous loading workflow for organizing resources.  

An alternative would be [Babylon JS](http://doc.babylonjs.com/), which also explicitly specified in its API documentation that the mapping and calculations for the spatial sound environment creation takes the HRTF model into consideration[3](http://doc.babylonjs.com/tutorials/16._Playing_sounds_and_music#creating-a-spatial-directional-3d-sound).

## Tracking user positions

After long investigations on possible solutions for reliable indoor localization of users one comes to the conclusion that there has been several attempts, of which none seem accurate and reliable enough for the given needs.

The _iBeacon_ technology which depends on Bluetooth seems to give too vague location probabilities, as the initial purpose of the Bluetooth protocol had no intentions into the direction of localization. Estimote beacons come with an average measurement error of round about 30% of the actual distance, which leads to an error between 1-4 meters in praxis.

The _WiFi-based_ localization is said to have a *theoretical* (has not been achieved in reality yet) accuracy of up to half a meter, when ideal conditions are existent. As the actual error is expected to be way higher than the theoretical one, this approach does not seem to be appropriate.

One promising approach is currently in its kickstarter phase and is called [_Pozyx_] (https://www.pozyx.io/store) and pledges to reach a localization accuracy of up to 10cm. Due to the early phase of this technology the preorder price settles around 495€ and is expected to be shipped until the December of 2015.

Another solution to the problem might be the _STEM System_ by [SIXENSE] (http://sixense.com/wireless) which, more or less, seems to focus more on motion tracking than on indoor localization but, none the less, can be used to fit our needs. The system consists of a STEM base which serves as a stationary reference for the controllers and STEM packs. While the controllers are used to track hand motions and directions, the STEM packs can be attached to the body to track the user's position relative to the STEM base. The systems range is stated to be an 8 foot radius around the STEM base which roughly converts to 2,5m. Luckily all of the components can be bought separately for 99$ each and are expected to be shipped until December 2015. Shipping is between 40-50$.

## Tracking face directions

To be able to calculate accurate 3D sounds it is mandatory to know what direction the user faces at any given time. The most elegant way to track this is probably to equip a compass module to the arduino board. Alternative ways can be an accelerometer module or again, if everything fails, by analyzing live pictures from the ceiling.

***

# Evaluation

Bluetooth:
We won't be able to stream to multiple devices. To extract the raw sound buffer from a technology which generates 3D sound is very complicated and especially not possible on a simple device as a raspberry pi. Since we need a compass sensor to track the user's head orientation we will need one raspberry pi per headset anyway. So we won't use Bluetooth to stream the sound manually as planned conceptually. We will stream the music via bluetooth or inline cable.

