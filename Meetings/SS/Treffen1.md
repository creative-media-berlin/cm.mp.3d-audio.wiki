20.04.16

## Todo:

* [x] Konzept im Detail
   * [x] inkl. Milestone Planung
   * [x] Tests einplanen!
   * [ ] Gyroscope an Raspberry Pi anschliessen und auslesen
   * [x] 2. Kinect besorgen (Alex?)


-------

Gleichzeitiges Sehen und Schritte der anderen hören, austesten wie sich das anfühlt...
Wovon hängt es ab, ob ein sound für einen Schritt generiert wird? Welche Schrittlänge?

> Soll ja nur die Simulation der virtuellen Welt unterstützen. 

Können Probleme auftauchen, gerade such, wenn viele Spiele sich sehr schnell bewegen?

> max vielleicht 4 Player ist realistisch (rein technisch gesehen schon, von der Fläche her und der Anzahl der zur Verfügung stehenden Hardwarekomponenten). In unserem Falle werden es hardware bedingt 2 Personen sein.

Auch im Hinblick, wenn die zu sammelnden Sounds immer kürzer an einer Stelle verharren werden?
Wird der zu sammelnde Sound permanent kontinuierlich abgespielt? Kann es bei mehreren Sounds zu Problemen kommen?

Wie ist das Spielererleben, wenn man mit Augen Realität sieht und auf den Ohren etwas völlig anderes hört?

Warum sollte der Game-Master die Sounds über die Leap-Motion positionieren?

> weil es super intuitive funktioniert in 3d (Spielmechanik, technische Mechanik)

Warum gibt es keinen kollaborativen Spielmodus? Alle gegeneinander kann schnell zu einem Chaos auf dem doch recht kleinen Feld führen.

> Gamelogik kann am Ende immer noch verbessert werden. Das sollte serverseitig nicht das Problem sein. Oder dass man doch noch mehr Daten sammelt und benutzt 

Kann es zu Problemen kommen bei der Identifizierung wo sich ein Sound befindet (z.B. Unterscheidung vorn-hinten)? Welche HRTFs wollte ihr benutzen? Welche Probleme können hier auftauchen? Welche grundlegenden Problematik gibt es bei HRTF?

Was macht ihr beim Kinect Tracking, wenn Verdeckungen auftreten?

> dafür haben wir ja 2 Kinects

Kennt ihr die Limitierung von Daten die gleichzeitig via Websocket gesendet/verarbeitet werden können?


## Achtung bei:

* Fehlerhandling: Wenn Sound für Schritt 1 noch nicht abgespielt wurde und Schritt bereits getriggert wurde, dass Schritt 1 verworfen wird.
* Gyroscope: 
    * Kalibrieren bei Spielstart: Kinect Position als start nehmen und Sensorwerte anpassen
    * Drift beachten


## Entscheidung

* Treffen immer Mittwochs 16Uhr (zweiwöchig)

