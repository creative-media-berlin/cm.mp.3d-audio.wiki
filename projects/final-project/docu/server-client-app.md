# Client Server app

* includes Sound app 

* [How to identify a player?](#how-to-identify-a-player)
    *  [From Kinect](#from-kinect)
    *  [From server side - registration on mobile](#from-server-side-registration-on-mobile)

-----

## How to identify a player?

### From Kinect

* player (`bodyId`) standing left is mapped to player 1
* player (`bodyId`) standing right is mapped to player 2

### From server side - registration on mobile

> :zap: Being able to connect to server as a player and mapping to a unique player id on Kinect and server side

> :paperclip: [commit](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/commit/5a2b00d09a60335984236dd0ab086a577b80f3d8)

* goal: user on mobile can click a button to register as player 1 or 2
* player 1 has to stand left and player 2 right (that mapping with kinect works)

 ![Screen_Shot_2016-06-12_at_16.55.06](/uploads/44d911a43ba608b5899dc3ac13c666a8/Screen_Shot_2016-06-12_at_16.55.06.png)

*  when player 1 presses `player 1` button the server will create a new player and add it to the collection. The socket will be stores as property of the player

![Screen_Shot_2016-06-12_at_16.47.26](/uploads/0958b0cbd580b05b9d15a0217c97275f/Screen_Shot_2016-06-12_at_16.47.26.png)

* same for player 2

![Screen_Shot_2016-06-12_at_16.47.49](/uploads/a82f7bd0c6f5701b7c4e3c80a0ba39b7/Screen_Shot_2016-06-12_at_16.47.49.png)

* when a player attempts to register again (e.g. due to network interruption) the new socket will be added to the existing player instance

![Screen_Shot_2016-06-12_at_16.48.17](/uploads/3ea75e27315de8981017cdce3abe969f/Screen_Shot_2016-06-12_at_16.48.17.png)

![Screen_Shot_2016-06-12_at_16.48.06](/uploads/aa00cebff98e824f0f8ac92d4bc2e574/Screen_Shot_2016-06-12_at_16.48.06.png)


* to disable the option that a player can register for both player ids the button of the second player gets disabled after player felt a decision

![Screen_Shot_2016-06-12_at_17.18.12](/uploads/0ea11dc99bf9d733a3178778876344e9/Screen_Shot_2016-06-12_at_17.18.12.png)

* player mobile interface:

![Photo_Jun_12__18_43_25](/uploads/a4e1d2dbdf4e2a408944b9e174f746d1/Photo_Jun_12__18_43_25.png)![Photo_Jun_12__18_43_17](/uploads/8e28a124d5bd81e039d60bfa19a9b2ff/Photo_Jun_12__18_43_17.png)
