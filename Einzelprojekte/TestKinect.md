# Testing Kinect capabilities 
## Research 
### System Requirements for Kinect v2

Officially the Kinect One (Kinect for Windows v2) requires Kinect SDK 2.0 to install the needed drivers. The Kinect SDK 2.0 is only available for the following operating systems, which limits the choice of software environments quite significantly:
* Windows 8
* Windows 8.1 
* Windows 10

Other system requirements by the Kinect SDK:
* USB 3.0 controller dedicated to the Kinect v2 sensor
* 64-bit (x64) processor
* 4 GB Memory (or more)
* Physical dual-core 3.1 GHz processor (or faster)
* DirectX 11 capable graphics adapter

Note that due to some 

### Kinect on Mac OS X - OpenKinect libfreenect2

I found out that you can indeed run the Kinect on other operating systems as well. With the help of an open source driver library called **libfreenect2** you can run Kinect v2 on:
* Mac OS X
* Linux (Debian / Ubuntu)
* Windows 7

While Windows 7 support is still unfinished and buggy, the driver for Mac OSX ran fine on my Macbook Pro Retina 15".

Sidenote: libfreenect2 has known bug on systems with 2x graphics cards, i.e. internal GPU and dedicated Nvidia/AMD GPU (like my Macbook model). You have to use OpenCL (not OpenGL) or force the use internal CPU in order for the library to work properly otherwise you will experience system crashes. 

Their Github repository: https://github.com/OpenKinect/libfreenect2

#### Driver features:

This driver supports:

* RGB image transfer
* IR and depth image transfer
* registration of RGB and depth images

Missing features:

* audio transfer
* firmware updates

#### OpenKinect 

The project "libfreenect2" is maintained by large open source community from OpenKinect.org. Their goal is to make use of the amazing Xbox Kinect hardware with our PCs and other devices. They are working on free, open source libraries that enables the Kinect to be used with Windows, Linux, and Mac.
The OpenKinect community consists of over 2000 members contributing their time and code to the Project. Their primary focus is currently the libfreenect software. Code contributed to OpenKinect where possible is made available under an Apache20 or optional GPL2 license.

Official website (a bit outdated): https://openkinect.org

This project is based on the old Kinect 360 (Kinect for Windows v1), which has a seperate Repository.

Here: https://github.com/OpenKinect/libfreenect

--------------------------------------------

## Sound projects using Kinect
### Gestural Music

Gestural Music is a software project by a student from Rochester Institute of Technology, New York (USA).

The project allows a single user to create music through gestures using the Kinect v2 and Ableton Live. The system supports MIDI note generation, looping, partitioning the physical space for control of up to four separate instruments at once, and more, allowing for a user to build their own virtual band.

#### Project Technology stack

* Windows 8 / 8.1 / 10
* Kinect for Windows SDK 2.0
* Visual Studio
* Ableton Live
* Max for Live
* Kinect v2

#### A picture of their user interface:

![user interface](http://i.imgur.com/snPYQiG.png)

live demonstration video 1: https://www.youtube.com/watch?v=5LAG0SH2lwg

live demonstration video 2: https://www.youtube.com/watch?v=NU2ZUjyDzuI

Their Github repository: https://github.com/ahollenbach/GesturalMusic


### Kinect Body Instruments

Another project for creating sounds and playing instruments with the Kinect and body movements. It comes from a british sound designer. The technology used is quite similar to the one form "Gestural Music", though it is based on Kinect 360 / Kinect v1. 

Sound workflow: 
1. **_NI Mate_** send OSC messages 
2. into **_Max for Live_** which does all the data processing
3. which in turn sounds MIDI into **_Ableton Live_** where all the sound processing happen

live demonstration video 1: https://www.youtube.com/watch?v=uoS0bS6nP1s

live demonstration video 2: https://www.youtube.com/watch?v=EtBYoccFDe0

Unfortunately the creator didn't publish his project on Github, so it remains closed source.  His website: http://www.rossflight.com/research/


## Position tracking with Kinect

### Body Tracking

The most essential part of Kinect is Body tracking. The initial version of Kinect allowed us to track up to 20 body joints. The second version allows up to 25 joints. The new joints include the fists and thumbs! Moreover, due to the enhanced depth sensor, the tracking accuracy has been significantly improved. Experienced users will notice less jittering and much better stability. 

A comprehensive guide how track the human body: http://pterneas.com/2014/03/13/kinect-for-windows-version-2-body-tracking/

### Kinect Coordinate Mapping

If you want to project the human body joints on top of the color image, you will need Coordinate Mapping. Body tracking is performed using the depth sensor, so the coordinates (X, Y, Z) of the body points are correctly aligned with the depth frame only. If you try to project the same body joint coordinates on top of the color frame, you’ll find out that the skeleton is totally out of place. 

CoordinateMapper’s job is to identify whether a point from the 3D space corresponds to a point in the color or depth 2D space – and vice-versa. CoordinateMapper is a property of the KinectSensor class, so it is tight to each Kinect sensor instance.

Github repository example: https://github.com/Vangos/kinect-2-coordinate-mapping

### Hand tracking with 

The Kinect v2 sensor lets you determine the state of the users’ hands. The state is just an enumeration with values of “Open”, “Closed”, “Lasso”, “Unknown” and “NotTracked”. This is really useful for creating smoother natural user interfaces. For example, we can now determine that the user is performing a wave gesture when the hand joint is moving AND the hand state is “Open”. 

For more detailed information, see Candescent NUI framework: http://candescentnui.codeplex.com/

### Tracking multiple people

demo: https://www.youtube.com/watch?v=YVbYQt78tJ8

### Indoor-Positioning System using Kinect

--Developing an indoor-positioning system for a demand oriented lighting system--

Lighting management systems are nowadays more and more important in the area of intelligent building design. Fraunhofer institute for building physics has developed a demand oriented lighting system in a mock-up room, which is an intelligent lighting management system by the use of the calculation of optimal dimmer level of the LEDs to save energy with considering of personal needs and comfort. The goal of this system is to create a suitable light for the individuals based on where they are located and look towards. To achieve this aim a positioning system needs to be established to measure the position and orientation of users. The Figure 1 shows the ground view of the mock-up room and actual working scene. The Figure 2 presents the system chain of the whole demand oriented lighting system.

Mock up room and LED lights:

![Mock up room and LED lights](http://i.imgur.com/GOUiFU5.png)


It is known that a Kinect has a defined view of field. To cover the mock-up room completely, multiple devices are needed. The configuration of 3 Kinects is showed in Fig. 4, so that the following requirements are achieved. The move-up room is completely covered. Because of overlapping areas the users wouldn’t be lost, when they go through the edge of one Kinect.

Configuration of 3 Kinects in horizontal plane:

![Configuration of 3 Kinects in horizontal plane](http://i.imgur.com/nmyPIqH.png)


As shown in Fig.5, firstly, it has to be determined how many Kinects are connected to the computer. The skeletal tracking of each connected Kinect is started in different sub-processes. All the tracked data is sent to a pipe-server in the main process. Then those data is further processed for the purpose of user identification and visualization.  

Flowchart of the positioning system:

![Flowchart of the positioning system](http://i.imgur.com/IvhOFCL.jpg)

Diploma thesis at "Institut für Photogrammetrie - Stuttgart": http://www.ifp.uni-stuttgart.de/lehre/diplomarbeiten/fang/

### Reliable Kinect-based Navigation in Large Indoor Environments

Research Paper Microsoft: http://research.microsoft.com/pubs/249742/kSLAM.pdf

## Resources 

### Open Source library collection for Kinect

https://channel9.msdn.com/coding4fun/kinect

### Open NI framework

http://structure.io/openni

------------------------------------------------

## Setting up Kinect Softare Enviroment:

### Official software support vs unofficial open source support 

As it turnes out it is quite complicated to setup a test project on Macbook with the help of either the **libfreenect2** Kinect driver or a virtual mashine running Windows 10. I spend a couple of hours on that and I couldn't get the example project "Gestural Music" to run, which I wanted to show as a live demonstration test.

### Other problems I ran into

My personal lack of programming languages other than Java or Swift. When I took the on the Kinect project I wasn't aware of the fact that I had I to program any actual software project in a Microsoft programming language like C++, C# or VB.NET. For this interim result I therefor concentrated on testing Kinect software libraries, other existing open source Kinect projects and doing research on what is possible with Kinect v2.

### Kinect with Processing

#### Processing Language and ID 

Processing is an open source programming language and integrated development environment (IDE) built for the electronic arts, new media art, and visual design. It's purpose of teaching the fundamentals of computer programming in a visual context and to serve as the foundation for electronic sketchbooks. One of the stated aims of Processing is to act as a tool to get non-programmers started with programming, through the instant gratification of visual feedback. The language builds on the Java language, but uses a simplified syntax and graphics programming model. 

#### Getting Started Guide

They provide a library especially designed to work Kinect v1 and Kinect v2 and comprehensive getting started guide with examples. 

Guide: http://shiffman.net/p5/kinect/ 

Link to Kinect Processing library: https://github.com/shiffman/OpenKinect-for-Processing