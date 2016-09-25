# 2. Treffen

## Agenda:

### Was bisher geschah...

Kristina:

* setup Pis
* [track view direction with pi and gyroscope/accelerometer sensor](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/technology/body-tracking/head-position-tracking)
* [server-client structure with client dummies](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/tree/master/code/Final_project/server-game-logic)
* [Artikel: How we work with git](https://gitlab.cm.htw-berlin.de/studentenprojekte/mp-interactive-sound-environment/wikis/git-workflow)

...
* .. screenshots trello (z.b.)

André:
* video and audio capturing the "Rolling Synth"
* editing the video and audio material
* finalizing the documentation: https://www.youtube.com/watch?v=clSfYA8k-ls
* internal meeting with Kristina to setup the pi


Konrad:
* Versucht zwei Kinect v2 an einem Rechner zu betreiben 
    * Windows: von Kinect SDK 2.0 nicht unterstützt 
    * Mac: mittel OpenFrameworks und ofxMultiKinect wohl möglich, konnte ich aber nicht zum laufen bekommen (Bandbreiten-Probleme)
* Alternative1: ausprobieren von zwei Kinect v1 an einem Rechner zu betreiben
    * vom SDK unterstützt, zusammenfügen der Daten aus beiden Kameras machbar
    * Kamera-Auflösung sehr schlecht, Erkennung daher ebenfalls deutlich schlechter 
* Alternative2: zwei Kinect v2 an zwei separaten Rechnern betreiben
    * Daten müssen extern zusammen gefügt werden >> 2x Kinect-Clients liefern Daten + 1x Server mergt die Daten
    * Daten einer Kinect auszulesen nicht kompliziert, daher weitgehend fertig programmiert
    * Kinect Server-Struktur >> morgen Treffen mit Joshua


Alle zusammen:

* server client - interface planning