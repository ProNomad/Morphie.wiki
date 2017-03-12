# Git-Tutorial
Dies soll zur Einführung dienen und soll eine gute Zusammenarbeit untereinander ermöglichen.

**Bevor wir mit dem Tutorial beginnen muss folgendes erfüllt sein:**
* Du musst einen GitHub-Account besitzen. Falls du noch keinen hast kannst du es [hier](https://github.com/join?source=header) nachholen.
* Frage einen der Projektleiter um auf GitHub Mitglied des Projektes "ProNomad" zu sein.
* Lad dir den Client von GitHub [runter](https://desktop.github.com/).
* Melde dich in dem Client an.

> Los geht's!

# Einleitung
**Schritt 1** - Öffne über das "Plus" das Clone-Menü.

![schritt01](https://picload.org/image/rllpadwl/schritt01.jpg)

**Schritt 2** - Wenn du erfolgreich deinen Account mit ProNomad verknüpft hast, dann müsstest du "Morphie" zu Auswahl haben. Bestätige deine Auswahl mit dem "Clone Morphie"-Button. Suche dir einen leeren Ordner zum Abspeichern aus!

![schritt02](https://picload.org/image/rllpaacr/schritt02.jpg)

**Schritt 3** - Wenn du alles richtig gemacht hast müsstest du folgende Übersicht haben:

![schritt03](https://picload.org/image/rllpcwpr/schritt03.jpg)
Wie sehen auf dem Bild links unsere Projektübersicht, in der Mitte die letzten Commits und rechts eine Art Datei-Browser der die Dateien des ausgewählten Commits anzeigt. Oben im Interface haben wir eine Hierarchie (Zeitstrahl) aller Commits.

## Branches
**In unserem Projekt arbeitet wir mit verschiedenen Arbeitszweigen:**
* **Master** - Wird zur Veröffentlichung von Software benutzt oder für Demo-Versionen.
* **Development** - Dort wird die aktuellste Version gespeichert.
* **Dein Branch** - Ist bei der Erstellung immer eine Kopie von Development und wird nach erfolgreicher Arbeit gelöscht.

**Hierarchie:** Master --> Development --> dein Branch --> ...

![schritt04](https://picload.org/image/rllpigwi/schritt04.jpg)

> Wichtig!!! Auf dem Master- und dem Development-Branch darf nicht direkt gearbeitet werden.

## Funktionsweise
**Wenn man an dem Projekt arbeiten möchte muss folgendes getan werden:**

* Erstelle einen eigenen Branch (Arbeitskopie von "Development") und nenne sie zu Erkenntlichkeit "Session_{USERNAME}"

![schritt05](https://picload.org/image/rllpillw/schritt05.jpg)

* Arbeite...
* Merge nach deiner Arbeit den Development-Branch in deinen Branch um sicher zu gehen, dass deine Änderungen mit der aktuellen Projektversion funktionieren
* Teste ausgiebig
* Lade deinen Fortschritt in den Development-Branch (Merge)
* Synchronisiere dein Repository per "Sync-Button"