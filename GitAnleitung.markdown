[git](http://git-scm.com/) ist ein verteiltes Version Control System, welches ihr nutzen könnt um kollaborativ an Source-Code zu arbeiten und eure Daten auf unserem Server zu sichern. 

* [Tutorials](http://sixrevisions.com/resources/git-tutorials-beginners/) und [Videos](http://git-scm.com/videos)
* [GUI-Tools](http://delicious.com/matthew.mccullough/git+gui?link_view=compact) (unsortierte Liste)

Die **GitLab**-Webplattform (ein Klon der [GitHub](https://github.com/)-Plattform), auf der ihr euch gerade befindet, bietet euch darüber hinaus einen **Bugtracker** und eine **Wiki** und ermöglicht euch zudem das gesamte Repository zu durchstöbern.

## Begriffe und Commands

![Git Data Transport Commands](http://assets.osteele.com/images/2008/git-transport.png)

Repositories in git sind technisch gesehen gleichwertig, egal ob sie auf einem Server (**Remote-Repository**) oder lokal existieren.

* **Branch**: Ein Entwicklungs-Zweig innerhalb des Repositories
* **Tag**: Referenz auf eine bestimmten Zeitpunkt (revision / commit) innerhalb der Historie
* `clone`: Klonen eines Remote-Repositories in ein lokales Repository
* `commit`: Übertragung der Veränderungen aus dem Arbeitsbereich in das lokale Repository (Hinzufügen einer neuen "Version" in die Historie)
* `push`: Übertragung aller committeten Daten (des aktuellen Branches) aus dem lokalen Repository in das Remote-Repository
* `fetch`: Übertragung aller neuen Daten (des aktuellen Branches)  aus dem Remote-Repository in das lokale Repository (ohne Zusammenführung)
* `merge`: Zusammenführung zweier Branches und Auflösung der Konflikte (sowohl Remote-Branch in lokalen Branch, als auch lokalen in lokalen Branch möglich)
* `pull`: `fetch` mit anschließendem `merge` in einem Befehl