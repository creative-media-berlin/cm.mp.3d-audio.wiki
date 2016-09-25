# Location tracking

### Navigation
- [Theory](#theory)
    - [Trilateration & triangulation](#trilateration-triangulation)
- [Technology](#technology)
    - [iBeacons](#ibeacons)
    - [WiFi](#wifi)
    - [Pozyx & STEM](#pozyx-stem)
    - [Kinect](#kinect)

------

## Theory
### Trilateration & triangulation
Both terms describe processes of determining absolute or relative locations of points. The main difference is that trilateration uses the measurement of distances by using the geometry of spheres, whereas triangulation uses the measurement of angles.

*Summarized*: In triangulation you need angles from 3 known points. In trilateration you need distances from 3 known point.

![trilateration]

Since signals based on electromagnetic waves travel in spherical forms, the signal strength theoretically correlates directly to the distance of the signals source. Which leads us to the conclusion that trilateration might be the correct choice to localize users.


## Technology
### iBeacons
#### Problems
1. In non-controlled environments, where you can find metals, and other objects that affect the signal, the received signal strength of the beacons changes so often that it seems impossible to get error range below 5 meters.

2. Depending on the way that the user is handling the receiver device, the readings can change a lot as well. If the user puts his/her hand over the bluetooth antenna, then the algorithm will have low signals as input, and thus the beacons will supposed to be very far from the device. See [this image](http://sotovik.ru//images/review/Apple/iPad3/an.jpeg) to see the precise location of the Bluetooth antenna.

#### Example code (Objective-C)
```objective-c
- (CGPoint)getCoordinateWithBeaconA:(CGPoint)a beaconB:(CGPoint)b beaconC:(CGPoint)c distanceA:(CGFloat)dA distanceB:(CGFloat)dB distanceC:(CGFloat)dC {
    CGFloat W, Z, x, y, y2;
    W = dA*dA - dB*dB - a.x*a.x - a.y*a.y + b.x*b.x + b.y*b.y;
    Z = dB*dB - dC*dC - b.x*b.x - b.y*b.y + c.x*c.x + c.y*c.y;

    x = (W*(c.y-b.y) - Z*(b.y-a.y)) / (2 * ((b.x-a.x)*(c.y-b.y) - (c.x-b.x)*(b.y-a.y)));
    y = (W - 2*x*(b.x-a.x)) / (2*(b.y-a.y));
    //y2 is a second measure of y to mitigate errors
    y2 = (Z - 2*x*(c.x-b.x)) / (2*(c.y-b.y));

    y = (y + y2) / 2;
    return CGPointMake(x, y);
}
```

[source](http://stackoverflow.com/a/20976803)

### WiFi
The WiFi-based localization is said to have a theoretical (has not been achieved in reality yet) accuracy of up to half a meter, when ideal conditions are existent. As the actual error is expected to be way higher than the theoretical one, this approach does not seem to be appropriate.

### Pozyx & STEM
One promising approach is currently in its kickstarter phase and is called [_Pozyx_] (https://www.pozyx.io/store) and pledges to reach a localization accuracy of up to 10cm. Due to the early phase of this technology the preorder price settles around 495€ and is expected to be shipped until the December of 2015.

Another solution to the problem might be the _STEM System_ by [SIXENSE] (http://sixense.com/wireless) which, more or less, seems to focus more on motion tracking than on indoor localization but, none the less, can be used to fit our needs. The system consists of a STEM base which serves as a stationary reference for the controllers and STEM packs. While the controllers are used to track hand motions and directions, the STEM packs can be attached to the body to track the user's position relative to the STEM base. The systems range is stated to be an 8 foot radius around the STEM base which roughly converts to 2,5m. Luckily all of the components can be bought separately for 99$ each and are expected to be shipped until December 2015. Shipping is between 40-50$.

### Kinect

A really good solution to track persons in a close range is the Kinect sensor. I can track up to 6 people in room
- range
- 

[trilateration]: https://upload.wikimedia.org/wikipedia/commons/c/c3/3spheres.svg