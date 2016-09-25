Ihr könnt sowohl über `SSH`, als auch per `HTTP` auf das Remote-Repository zugreifen - je nachdem über welche URL ihr das Repository klont. Die URLs findet ihr auf der Startseite eures Projekts. Der Zugriff ist authentifiziert.

## Anmeldung mit SSH

Um euch mit dem Repository zu verbinden, müsst ihr einen SSH-Key verwenden, welchen ihr zuvor in euren [Benutzereinstellungen](/profile/keys) hinzufügen müsst. 

* Informationen in der [GitHub-Hilfe](https://help.github.com/articles/generating-ssh-keys) (benötigt unter Windows die Git Bash enthalten in [Git for Windows aka msysgit](http://msysgit.github.io/))
* Für das Windows-Tool [TortoiseGit](http://code.google.com/p/tortoisegit/) empfiehlt sich zur Key-Paar-Erzeugung [PuTTYgen](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)


---------------
## Struktur des Repositories

git Repositories können beliebig viele Branches enthalten. Aktuell enthält euer Repository drei Branches:

* `master`: Source-Code-Branch für lauffähigen, stabilen Source-Code
* `development`: Source-Code-Branch / Entwicklungs-Branch mit aktuellster Version des Source-Codes
* `project_data`: Für Dokumentationen, Berichte, Release-Executables, Recherche-Paper, etc.
 * Bitte beachtet: binäre Dateien können das Repository immens vergrößern und jede Version einer binären Datei bleibt in der History erhalten. **Überlegt euch also gut, welche binären Dateien ihr dem Repository hinzufügt!! Wir bitten euch, nur so viel Speicherplatz zu verbrauchen wie nötig.**

Wie aus der Struktur ersichtlich, müssen Branches nicht kontextuell miteinander zusammenhängen, sondern können auch separiert vollkommen unabhängige Daten enthalten (wie hier `project_data`). Solche Waisen-Branches können mit `git checkout --orphan NEWBRANCH` angelegt werden. Derartige Branches solltet ihr euch zum einfacheren Zugriff neben dem Source-Code in ein eigenes Verzeichnis klonen.

**Tipp:** Im Sinne eurer Teammitglieder solltet ihr **keinen nicht-kompilierbaren Code** in `master` und `development` **committen**. Erstellt euch dafür am Besten, wie unten beschrieben, Feature Branches.

### README.md

Jeder Branch (eigentlich sogar jeder Ordner) innerhalb des Repositories kann eine Datei mit dem Namen `README.md` enthalten, welche in GitLab direkt formatiert angezeigt wird und kurz euer Projekt beschreibt.

* [Syntax-Guide von GitLab flavored Markdown](/help/markdown)

### Feature Branches

Branches kosten nichts. Ihr könnt ruhig für jedes neue Feature einen neuen Branch anlegen (und nach dem Mergen wieder löschen). Schaut euch ruhig mal den Artikel [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) an.

Wie in dem Artikel beschrieben, solltet ihr beim Mergen die Option _No Fast-Forward_ (`--no-ff`) benutzen, damit die historische Information über den Feature Branch nicht verloren geht.

**Tipp:** Achtet darauf in den richtigen Remote-Feature-Branch zu pushen!

---------------
## Problemebereiche

### Was gehört alles in das Repository? Was nicht?

Für gewöhnlich sollte nur euer eigener Code sowie Grafiken, etc. in das Repository - **nicht** die zusätzlichen Abhängigkeiten wie notwendige Programme, Treiber, `node.js` Module oder Laufzeitumgebungen. Selbstverständlich gibt es auch Ausnahmen. Sofern ihr für ein Web-Projekt nicht `Bower` verwendet, können Bibliotheken wie `jQuery` mit ins Repository.

Abhängigkeiten, die nicht im Repository enthalten sind, sollten im [Build & Deployment Sheet](BuildAndDeployment) aufgelistet und die Befehle zur Installation der Abhängigkeiten (z. B. `npm install`) dargestellt werden.

Generierte Dateien, seien es C++ Build-Ordner (siehe unten) oder mit `grunt` erzeugte Dateien, gehören ebenso wenig in das Repository.

### Binäre Dateien in Source-Code-Branches

Binäre Dateien führen häufig zu Merge-Problemen, wenn mehrere Nutzer die gleiche Datei bearbeiten. Es empfiehlt sich daher binäre Dateien, die sich häufig ändern nicht dem Repository hinzuzufügen. 

Das schließt unter Anderem Build-Ordner (z. B. von C++-Projekten) und Java `class`-Dateien ein. Es empfiehlt sich generell, **aus dem Source-Code generierte Dateien nicht dem Repository hinzuzufügen**! 

Benutzt dafür `.gitignore`-Dateien, innerhalb derer ihr spezielle Regeln zum Ignorieren von Dateien anlegen könnt. Ein Beispiel ist in der [GitHub-Hilfe](https://help.github.com/articles/ignoring-files) zu finden. Vom globalen `.gitignore` raten wir eher ab, da die Regeln darin lokal auf dem Rechner gespeichert sind und von den anderen Team-Mitgliedern somit nicht genutzt werden. Zusätzlich gibt es auch eine [Sammlung hilfreicher .gitignore Templates](https://github.com/github/gitignore).

Um binäre Dateien, die nicht zum Source-Code gehören (Release-Executables, PDFs aus Recherchen, Dependencies, Berichte etc.), zu sichern, könnt ihr einfach den Branch `project_data` benutzen oder sie in GitLab direkt als Anhang von einer Wiki-Seite oder einem Bug hochladen.

### Zeilenenden

Wenn die Mitglieder des Teams auf unterschiedlichen Plattformen arbeiten, gibt es häufig Merge-Probleme aufgrund der unterschiedlichen Zeilenenden. 

Um dieses Problem zu umgehen, solltet ihr **alle Typen von Text-Dateien und binären Dateien in der `.gitattributes`-Datei definieren**. Dies sorgt dafür das Text-Dateien innerhalb des Repositories mit Unix-Zeilenenden gespeichert, aber beim Checkout in die Zeilenenden der jeweiligen Plattform konvertiert werden (letzteres jedoch nur wenn `core.autcrlf` auf `true` gesetzt ist). Dies muss für jeden Branch gemacht werden! Mehr Informationen gibt es in der [GitHub-Hilfe](https://help.github.com/articles/dealing-with-line-endings).

### Ihr habt schon ein git Repository?

Wenn ihr schon ein Repository habt, dann löscht einfach die Remote-Branches, welche dieselben Namen wie die Branches eures Repositories haben (höchstwahrscheinlich gehört dazu `master`) und pushed eure Branches hier in dieses Repository. Vergesst nicht die `README.md`, `.gitignore` und `.gitattributes` zuvor in euer existierendes Repository zu übernehmen.