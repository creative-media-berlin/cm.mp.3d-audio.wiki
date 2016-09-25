# Regeln

1. Jedes Einzelprojekt (unter "Final Project") bekommt einen eigenen Branch
    * sprich immer neue branch erstellen, wenn es Sinn macht:
    * `git checkout master`
    * `git pull --rebase`
    * `git checkout -b <neuer branch name>`

2. Niemals einfach zu Master pushen (mergen) - immer erst __Rebasen__ (siehe "How to rebase?")
3. !! Niiiiiemals `push --force` auf `master` branch oder auf branches auf denen mehrere Leute arbeiten !!
4. Immer mit commit message!
4. Immer mit commit message anfangen mit: `[<eure branch name>] ...` 

# How tos

## Was ist git?? oO

* bitte [hier Tutorial](https://try.github.io/levels/1/challenges/1) machen! [oder](https://www.codeschool.com/courses/git-real?gclid=Cj0KEQjw0dy4BRCuuL_e5MeqmNABEiQAq8iNI1JQc9IJjcmR-LyRCJ2wbc9tmsjcQC2bsrDanKgO0XwaAhhf8P8HAQ)

## How to rebase from `master`?

terminal:
* `git checkout master`
* `git pull --rebase`
* `git checkout <your branch>`
* `git rebase master`
* Theoretisch selten, aber: hierbei kann es zu Konflikten kommen
     1. schaut euch im Terminal an, welche Dateien Konflikte haben
     2. öffnet diese in einem beliebigen Editor
     3. löst den Konflikt indem ihr nach '<<' oder '>>' sucht und diese Kommentarzeilen löscht, sowie den Code teil der nicht korrekt ist (hierzu am besten bei Ungewissheit mit demjenigen Kommunizieren, der die Änderung vorgenommen hat) 
     4. nach bearbeiten, speichern und schliessen aller Dateien die Konflikte hatten `git add .` ausführen 
     5. Rebase fortsetzen mit `git rebase --continue`
     6. wenn rebase dann durchläuft ohne weitere Konflikte: dann __mergen__ zu master via GUI oder Terminal und __pushen__ zu master (ansonsten wieder ab 1.)



* Für den Fall ihr seid beim Konfliktlösen völlig unsicher und ihr wollt erst einmal abbrechen: `git rebase --abort` 


## GUI 

* kostenlos: [Sourcetree](https://www.sourcetreeapp.com/)


