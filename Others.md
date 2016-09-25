## [Git-Anleitung](GitAnleitung)

## [Informationen zum Git-Repository](ZugriffAufDasRepository)

* [Zugriff auf das Repository](ZugriffAufDasRepository#toc_0)
* [Struktur des Repositories](ZugriffAufDasRepository#toc_3)
* [Problembereiche](ZugriffAufDasRepository#toc_6) - **WICHTIG**

### [Welche Dateien gehören nicht ins Repository?](ZugriffAufDasRepository#toc_7)

* aus dem Source-Code generierte Dateien (C++ Build-Ordner, durch `grunt` erzeugte Distribution-Ordner, etc.)
* Abhängigkeiten (verwendete Bibliotheken, Programme, Treiber, node.js Module etc.) - es gibt natürlich Ausnahmen
* Ausführbare Dateien (zumindest nicht zum Quellcode - können aber in den Branch `project_data`)