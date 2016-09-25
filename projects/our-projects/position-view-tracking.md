# :paperclip: Position & View Direction Tracking

 
| User interaction | Sound | Interactive? | OpenSource? | Multiplayer? | Technology | Plattform |
|-----------------|-------|--------------|-------------|--------------|------------|----------|
| Tracking a user in 3D sound room | no | YES | YES  | YES  | Kinect 2, Open Frameworks, ofxKinectV2 addon, Xcode | Windows C# / Mac OSX C++ |


### Navigation
* [Technology stack](#technology-stack)
* [Project Decription - Idea](#project-description-idea)
* [To-do](#to-do)
* [Code Example: Tracking the body joints with Kinect v2](#code-example-tracking-the-body-joints-with-kinect-v2)
    * [Joint States](#joint-states)
    * [Body Joint IDs](#body-joint-ids)
    * [Drawing the Body Joints](#drawing-the-body-joints)
* [View Direction Tracking](#view-direction-tracking-possible-approaches)
    * [Wireless Compass Sensor](#wireless-compass-sensor)
    * [Optical Marker Tracking](#optical-marker-tracking)
    * [IR-Emitter Tracking](#ir-emitter-tracking)
* [Conclusion](#conclusion)

------

## Technology Stack 
* [Kinect for Xbox One (Kinect v2)](https://dev.windows.com/en-us/kinect/develop)

### Windows 10 - `C#`
* [IDE: Visual Studio Enterprise 2015](https://www.visualstudio.com/de-de/products/visual-studio-enterprise-vs.aspx)
* [Kinect for Windows SDK 2.0](https://dev.windows.com/en-us/kinect/develop)
* [Open Frameworks 0.9.0 (Open Source Library with 100s of addons)](http://openframeworks.cc/)
* [Addon: ofxKinect2 (addon for Openframeworks)](https://github.com/sadmb/ofxKinect2)

### Mac OSX 10.11 - `C++`
* [IDE: Xcode 7](https://itunes.apple.com/de/app/xcode/id497799835)
* [Open Frameworks 0.9.0 (Open Source Library with 100s of addons)](http://openframeworks.cc/)
* [Addon: ofxKinectV2 (enables Kinect on Mac OSX](https://github.com/ofTheo/ofxKinectV2)


## Project Description - Idea
The idea is to enable position tracking of one or more people in a 3D sound room as they move around. Ideally this also allow us to track the viewing direction in which the person is looking, in order to create the appropriate sounds on their headset. 

For tracking technology we mainly focused on the Kinect v2 sensor which by default is already able to track multiple bodies in a room. The Kinect body joints not only give us information about X-Y-Z coordinates, but also give a cardinal direction (compass) to derive the viewing direction. 

![KinectCoordinates](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/bafd9ba6a96fa62730dfa56579d83c23/KinectCoordinates.png)


### To-do
- [x] research about frameworks & drivers
- [x] testing Kinect v2 sensor capabilties
- [x] develop small Body tracking example
- [ ] testing different software setups
    - [x] Windows 10 Setup 1: Visual Studio 2015 + Kinect SDK
    - [x] Windows 10 Setup 2: Visual Studio 2015 + Openframeworks 0.9.0 + ofxKinect2
    - [ ] Mac OSX Setup: Xcode + Openframeworks 0.9.0 + ofxKinectV2
- [x] having an insightful skype talk with other Kinect project group
- [ ] testing accuracy of body tracking and viewing direction


## Code Example: Tracking the body joints with Kinect v2

### Project Setup

```c#
void Reader_MultiSourceFrameArrived(object sender, MultiSourceFrameArrivedEventArgs e)
        {
            var reference = e.FrameReference.AcquireFrame();

            // Color
            //...

            // Depth
            //...

            // Infrared
            //...

            // Body
            using (var frame = reference.BodyFrameReference.AcquireFrame())
            {
                if (frame != null)
                {
                    canvas.Children.Clear();

                    _bodies = new Body[frame.BodyFrameSource.BodyCount];

                    frame.GetAndRefreshBodyData(_bodies);

                    foreach (var body in _bodies)
                    {
                        if (body != null)
                        {
                            // Do something with the body
                        }
                    }
                }
            }
        }
```

This gives us access to the bodies Kinect identifies to readout their coordinates. The sensor provides us with the position (X, Y, Z) and the rotation information for each one of them. Additionally the sensor lets us know whether the joints are tracked, hypothsized or not tracked. 

### Joint states:
1. tracked
2. hypothsized (interpolation)
3. not tracked (not available this moment)

The following code illustrates how we can access the different body joints:

```c#
if (body != null)
{
    if (body.IsTracked)
    {
        Joint head = body.Joints[JointType.Head];
        
        float x = head.Position.X;
        float y = head.Position.Y;
        float z = head.Position.Z;

        // Draw skeleton.
        if (_displayBody)
        {
            canvas.DrawSkeleton(body);
        }
    }
}
```

### Body Joint IDs

Each body consists of 25 joints. The supported joints by Kinect 2 are the following:

* SpineBase
* SpineMid
* Neck
* Head
* ShoulderLeft
* ElbowLeft
* WristLeft
* HandLeft
* ShoulderRight
* ElbowRight
* WristRight
* HandRight
* HipLeft
* KneeLeft
* AnkleLeft
* FootLeft
* HipRight
* KneeRight
* AnkleRight
* FootRight
* SpineShoulder
* HandTipLeft
* ThumbLeft
* HandTipRight
* ThumbRight

### Drawing the Body Joints

After determining the coordinates of every joint, we are ablte to draw the . However, Kinect provides a distance in millimetres, so we need to map the millimetres to screen pixels. This is done via methods ToBitmap. After the mapping is done the only method we need to call is the DrawPoint and DrawLine. Here is the DrawPoint:

```c#
public static void DrawPoint(this Canvas canvas, Joint joint)
{
    // 1) Check whether the joint is tracked.
    if (joint.TrackingState == TrackingState.NotTracked) return;

    // 2) Map the real-world coordinates to screen pixels.
    joint = joint.ScaleTo(canvas.ActualWidth, canvas.ActualHeight);

    // 3) Create a WPF ellipse.
    Ellipse ellipse = new Ellipse
    {
        Width = 20,
        Height = 20,
        Fill = new SolidColorBrush(Colors.LightBlue)
    };

    // 4) Position the ellipse according to the joint's coordinates.
    Canvas.SetLeft(ellipse, joint.Position.X - ellipse.Width / 2);
    Canvas.SetTop(ellipse, joint.Position.Y - ellipse.Height / 2);

    // 5) Add the ellipse to the canvas.
    canvas.Children.Add(ellipse);
}
```

![14-01-2016_13-25-31](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/4e6b60c05e917f623b38b2b1b9c1af18/14-01-2016_13-25-31.jpg)

![14-01-2016_13-25-46](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/020a6bbe91d1117077e883f28fde3b41/14-01-2016_13-25-46.jpg)


------

## Kinect area calculation example

* vertical field of view = 70°
* play area max. = 5,5m x 5,5m

__To achieve that this maximum tracking area, the two Kinect sensors have to be 9m apart from each other__

![Screenshot_2016-01-25_19.52.43](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/7f53f7c0a5d260bbde952207f5b7df0e/Screenshot_2016-01-25_19.52.43.png)
![Screenshot_2016-01-25_19.40.56](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/ddd23d9f790f1bc740c8b686250a2838/Screenshot_2016-01-25_19.40.56.png)


------

# View Direction Tracking - Possible Approaches 

## Wireless Compass Sensor

The easiest approach to track the view direction of an individual in a room would be to use a wireless compass sensor attached to the head. The benefit of this solution is, that we would be able to track the head viewing angle independently from the body. For example if the body faces a certain direction and the individual turns only his head left or right, we would be able to track this. 

Downside to this solution is the acquisition costs for the wireless compass sensor it's corresponding Raspberry Pi receiver board. For this solution We would need these two units:

![Tarts-Compass-Sensor](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/9e4e89b7a3fcff17af3869bd845907c6/Tarts-Compass-Sensor.jpg)
![Tarts-Rasp-Pi](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/12047b570b65e9637da529f3cdd3298f/Tarts-Rasp-Pi.jpg)

__Wireless Compass Sensor:__ https://www.tartssensors.com/product/wireless-compass-sensor/?attribute_pa_frequency=868

__Tarts Raspberry Pi Plate:__ https://www.tartssensors.com/product/tarts-raspberry-pi-plate/?attribute_pa_frequency=868

#### Price totals:

__103$ = ~92€__ (05.02.2016)

![wireless-compass-price](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/db26ef0ea8e46c78c0fef4c739701068/wireless-compass-price.PNG)


## Optical Marker Tracking

Another option would a mere visual tracking solution. Rather than letting the Kinect SDK determine the face direction and therefore being able to track the viewing direction through colored markers. We would use multiple optical markers on a headphone to track front facing, left facing and right facing. For example if the individual turns his head left, one of the optical markers would not be visible to the Kinect anymore. Through that and an mathematic algorithm that would be able to reckon the direction in which the individual currently looking. 

![optical-marker](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/uploads/4a8d066886921a042d60728e75571ca2/optical-marker.png)

Downside to this solution would be again accuracy, just as with the Kinect face recognition. Depending on the quality of the algorithm, we would probably not be able to determine the exactly angle in which the individual is turning his head. It would be a "true" / "false"	detection, like "head turned left" or "head facing front". Also there would probably be a lot of errors for example when the body not facing any of the two Kinects.

## IR-Emitter Tracking

This approach is very similar to the optical marker tracking and inspired by the tracking mechanism of the Oculus Rift virtual reality headset. Instead of using colored markers we would attach IR-Emitter LED's to the headphone. In this scenario each IR-LED would have a different frequency, so each IR-LED can tracked separately. 

But we would the same problems as with the optical tracking solution. The Tracking would only be as good as the algorithm behind it and a large number of possible body position and viewing direction combinations could potentially produce a lot of errors.

------

## Conclusion

* Kinect is a very powerful tool
   * tracking up to distinct 25 body joints (dots) of body is quite mighty
* a lot of sensors offer a wide range of use cases
   * integrated mic-array could be used to localize noises in a 3D room
* Kinect v2 is really tracking sophisticated and a lot more error-tolerant than Kinect v2 
   * its really accurate
   * even while fast moving around
   * or when turning body (turning doesn't matter for the head body joint)
* tracking from birds-eye perspective is not ideal
   * due to the limited field of view (FOV) of the Kinect 
   * trackable area would be too too small -> circle of about 1,70 diameter

* alternative for simple 2D tracking -> use of one or more webcams

