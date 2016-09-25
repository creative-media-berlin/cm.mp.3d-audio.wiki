# Leap Motion - Prototype Project
## Technology stack
* [ThreeJS (Leightweight 3D-Library)](https://github.com/mrdoob/three.js/)
* [LeapMotion JS SDK](https://developer.leapmotion.com/documentation/javascript/api/Leap_Classes.html)
* [Web Audio API](https://developer.mozilla.org/de/docs/Web/API/Web_Audio_API)

## Idea
Outputing a sound as a sine wave to the users screen and make it possible for the user to virtually touch the wave through the LeapMotion device and alter it in its appearance. The further goal is to correlate the waves appearance to an acoustical output through the Web Audio API.

Further features are, to implement different kind of waves, such as the sawtooth wave and to be able to draw an own wave using ones finger tip.

## Current state of progress
### Current Version
Since I was not too happy with the interaction possibilities of the last version, I tried to find a better way to change the waves appearance through gestures. The current version recognizes pinch gestures between the index finger and thumb of each hand. Once you pinch with the right hand, you can alter the waves amplitude by moving your hand (all while pinching) up and down. To alter the waves frequency, move it from left to right. Doing the same gesture with your left hand from left to right you can alter the BETA parameter of a frequency modulation synthesis according to the formula below (taken from wikipedia).

![fm-synthesis]

As the significant changes since *version 1* have almost only taken place in the *LeapLoop*, I will only show this very bit.

```javascript
var pinchingRightStartPos = null, currentRightPinch = null;
var pinchingLeftStartPos  = null, currentLeftPinch  = null;
// Main Leap Loop
Leap.loop({ enableGestures: true }, function(frame) {
  var rightHand = null, leftHand = null;
  // detect right hand
  frame.hands.forEach(function(hand, index) {
    rightHand = hand.type == "right" ? hand : null;
    leftHand  = hand.type == "left"  ? hand : null;
  });
  
  // when right hand is pinching
  if(rightHand && rightHand.pinchStrength && rightHand.pinchStrength > 0.99) {
    // and pinching start position hasn't been set yet
    if(pinchingRightStartPos == null) {
      var pincher;
      var closest = 500;
      for(var f = 1; f < 5; f++) {
        current = rightHand.fingers[f];
        distance = Leap.vec3.distance(rightHand.thumb.tipPosition, current.tipPosition);
        if(current != rightHand.thumb && distance < closest) {
            closest = distance;
            pincher = current; 
        }
      }
      
      // check whether its the index finger pinching
      if(pincher.type == 1) {
        // set location where pinching started
        pinchingRightStartPos = pincher.dipPosition;
        console.log("pinching right with index finger started");
      }
    // we are still pinching, but the start position of the pinch is already saved
    } else {
      // calculate pinching vector
      currentRightPinch = new THREE.Vector3((rightHand.indexFinger.dipPosition[0] - pinchingRightStartPos[0]) * 0.01,
                                            (rightHand.indexFinger.dipPosition[1] - pinchingRightStartPos[1]) * 1.00,
                                            0);
    }
  // no pinching
  } else {
    if(pinchingRightStartPos) {
      pinchingRightStartPos = null;        
      console.log("right pinching stopped");
    }
    if(currentRightPinch) {
      xWaveScale += currentRightPinch.x;
      yWaveScale += currentRightPinch.y;
      currentRightPinch = null;
      console.log("saved current right scaling parameters");
    }
  }
  

  // when left hand is pinching
  if(leftHand && leftHand.pinchStrength && leftHand.pinchStrength > 0.99) {
    // and pinching start position hasn't been set yet
    if(pinchingLeftStartPos == null) {
      var pincher;
      var closest = 500;
      for(var f = 1; f < 5; f++) {
        current = leftHand.fingers[f];
        distance = Leap.vec3.distance(leftHand.thumb.tipPosition, current.tipPosition);
        if(current != leftHand.thumb && distance < closest) {
            closest = distance;
            pincher = current; 
        }
      }
      
      // check whether its the index finger pinching
      if(pincher.type == 1) {
        // set location where pinching started
        pinchingLeftStartPos = pincher.dipPosition;
        console.log("pinching left with index finger started");
      }
    // we are still pinching, but the start position of the pinch is already saved
    } else {
      // calculate pinching vector
      currentLeftPinch = new THREE.Vector3((leftHand.indexFinger.dipPosition[0] - pinchingLeftStartPos[0]) * 0.01,
                                           (leftHand.indexFinger.dipPosition[1] - pinchingLeftStartPos[1]) * 1.00,
                                           0);
    }
  // no pinching
  } else {
    if(pinchingLeftStartPos) {
      pinchingLeftStartPos = null;        
      console.log("left pinching stopped");
    }
    if(currentLeftPinch) {
      beta += currentLeftPinch.x*10;
      currentLeftPinch = null;
      console.log("saved current left frequency modulation parameter");
    }
  }

  // redraw wave when theres a pinch currently happening
  if(pinchingLeftStartPos || pinchingRightStartPos) {
    // prevent null pointer exceptions
    currentLeftPinch  = currentLeftPinch  ? currentLeftPinch  : { x: 0, y: 0 };
    currentRightPinch = currentRightPinch ? currentRightPinch : { x: 0, y: 0 };

    line.geometry.vertices = [];
    for (var i = -wavePeriods*360; i <=  wavePeriods*360; i++) {
      var angle = Math.PI/180*i + (beta + currentLeftPinch.x*10) * Math.sin(Math.PI/180*i);
      var x     = i               * (xWaveScale + currentRightPinch.x);
      var y     = Math.sin(angle) * (yWaveScale + currentRightPinch.y);
      var z     = 0;
      line.geometry.vertices.push(new THREE.Vector3(x, y, z));
    }
    line.geometry.verticesNeedUpdate = true;

    // also alter the audio output
    // oscillator.frequency.value -= currentRightPinch.x;
    // gainNode.gain.value        += currentRightPinch.y;
  }
});
```

### Old Version (1)
Setting up the scene and camera in ThreeJS.
```javascript
var scene   = new THREE.Scene();
var camera  = new THREE.PerspectiveCamera( 75, window.innerWidth / window.innerHeight, 0.1, 1000 );

var renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize( window.innerWidth, window.innerHeight );
document.body.appendChild( renderer.domElement );

camera.position.z = 200;
```



Setting up necessary variables to draw sine wave and cube (which represents the fingers location).
```javascript
var line = new THREE.Line( new THREE.Geometry(), new THREE.LineBasicMaterial({color:0x87CEFA, linewidth:4}));
var cube = new THREE.Mesh( new THREE.BoxGeometry( 2, 2, 2 ), new THREE.MeshBasicMaterial({color: 0x00ff00}) );

// cube position offset
cube.position.y = -10;

// scaling variables to set wave periodlength and amplitude
var yWaveScale = 50;
var xWaveScale = .5;

// amount of wave periods drawn to each side of the y-Axis
var wavePeriods = 2;
```



Drawing the sine wave and adding both objects into the scene.
```javascript
for (var i = -wavePeriods*360; i <=  wavePeriods*360; i++) {
  var angle = Math.PI/180*i;
  var x     = i               * xWaveScale;
  var y     = Math.sin(angle) * yWaveScale;
  var z     = 0;
  line.geometry.vertices.push(new THREE.Vector3(x, y, z));
}

scene.add(line);
scene.add(cube);
```

The Leap loop which constantly tracks hand and finger positions and hands it to us via the frame object. This object contains everything we need to determine where the hand currently is. This way we try to calculate whether the finger is currently touching the sine wave and calculate the direction of the current movement. With the direction and the position of the finger we can tell how the sine wave needs to be transformed (actual transforming the wave is yet to happen).

```javascript
var indexTip = null, lastIndexTip = null;
// Main Leap Loop
Leap.loop({ enableGestures: true }, function(frame) {
  var rightHand = null;
  // detect right hand
  frame.hands.forEach(function(hand, index) {
    rightHand = hand.type == "right" ? hand : null;
  });

  // if right hand detected, save index finger position
  if(rightHand) {
    lastIndexTip  = indexTip;
    indexTip      = rightHand.indexFinger.dipPosition;
    // get the direction by substracting current pos from last pos
    if(indexTip && lastIndexTip) {
      var xAxis           = new THREE.Vector3(1, 0, 0);
      var indexVector     = new THREE.Vector3(indexTip[0], indexTip[1], 0);
      var lastIndexVector = new THREE.Vector3(lastIndexTip[0], lastIndexTip[1], 0);

      // vector to show in which direction the movement currently happens
      var movementVector  = new THREE.Vector3();
      // substract current position and last position of the finger
      movementVector.subVectors(indexVector, lastIndexVector);
      // apply movement to the cubes position
      cube.position.add(movementVector);

      // check each of the waves vertex whether it is near enough to the finger position, to be counted as a collision
        line.geometry.vertices.forEach(function(v, i) {
          if(v.distanceTo(cube.position) < .5) {
            var attenuationFactor = 0.05;
            var amplificationFactor = 1.5;

            // determine where the wave got hit
            if(i % 360 < 180) {
              // transform the wave accordingly
              xWaveScale += movementVector.x * attenuationFactor;
              yWaveScale += movementVector.y * amplificationFactor;
            } else {
              // transform the wave accordingly
              xWaveScale += movementVector.x * attenuationFactor;
              yWaveScale -= movementVector.y * amplificationFactor;
            }

            // remove old vertices and redraw wave
            line.geometry.vertices = [];
            for (var i = -wavePeriods*360; i <=  wavePeriods*360; i++) {
              var angle = Math.PI/180*i;
              var x     = i               * xWaveScale;
              var y     = Math.sin(angle) * yWaveScale;
              var z     = 0;
              line.geometry.vertices.push(new THREE.Vector3(x, y, z));
            }
            line.geometry.verticesNeedUpdate = true;
          }
        });
    }
  }
});
```



The ThreeJS loop that draws the scene with 60fps
```javascript
// ThreeJS animation loop
function loop() {
  requestAnimationFrame(loop);
  renderer.render(scene, camera);
}
loop();
```

## Screenshots
![v2_screen]

Version 1:
![v1_screen]


[v1_screen]: LeapTest_Bilder/v1_screen.png
[v2_screen]: LeapTest_Bilder/v2_screen.png
[fm-synthesis]: https://upload.wikimedia.org/math/1/8/8/1883d50733de45a21fec822446c6506f.png


Next step would be to actually transform the wave according to the way the finger intersects with the wave and then to correlate the form of the wave to some acoustical output.