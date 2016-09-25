# Mathematical Background of 3D Sound

Natural human hearing is affected by different aspects. At first we have to describe the space of human hearing. The description is called a “Head-Related-Coordinate- System”. This system is separated into different sectors.

To create the illusion sound is coming from different angles, the source material has to be converted for many sectors differently.

> [:page_with_curl: Source](https://iobridger.wordpress.com/spatial-sonification-of-data-2/ sound-synthesis-sonification-and-spatialization/spatialization/acoustics/coordinate-system/
) 

To manipulate the sound in the horizontal plane it is necessary to know about the two main aspects of directional sensitivity.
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