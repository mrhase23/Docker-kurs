# Tag 1: Was ist Docker?

## Teil A: Container und virtuelle Maschine

Arbeitet zu zweit. Füllt die Tabelle nach der Einführung aus. Danach vergleichen wir gemeinsam.

| Frage | Virtuelle Maschine | Container |
|---|---|---|
| Hat ein eigenes, vollständiges Betriebssystem? |Ja|Nein nutzt OS vom Host|
| Wie lange dauert der Start ungefähr? |Sekunden bis minuten|millisekunden bis sekunden|
| Wie groß ist so etwas ungefähr? |mehrere GB|wenige MB bis einige GB|
| Wie viele passen auf einen Rechner? |Wenige bist ein paar|Sehr viele|
| Kann ein Windows-Programm auf einem Linux-Rechner laufen? |Ja mit einer Win VM| Standartmäßig nein|

Nennt eine Situation, in der ihr lieber eine VM nehmen würdet.

Wenn ich auf einem Linux-Rechner ein Windows-Programm ausführen möchte oder einen Windows Server mit Active Directory zu Testzwecken einrichten möchte.

## Teil B: Docker Hub erkunden

Öffne https://hub.docker.com und such nach `nginx`.

1. Woran erkennst du ein offizielles Image („Docker Official Image“)? Warum ist das wichtig?

An der Kennzeichnung „Docker Official Image“.

Das ist wichtig, weil die offizielle Images:
- Regelmäßig aktualisiert werden.
- Von Docker geprüft werden.
- Eine ausführliche Dokumentation besitzen.
- Bestimmte Qualitäts- und Sicherheitsstandards erfüllen.

2. Wie oft wurde nginx heruntergeladen?

über 1 Milliarde mal 

3. Such zusätzlich nach `mariadb` und `wordpress`. Sind das auch offizielle Images?

Ja es sind auch offizielle Images

4. Such nach einem Image, das kein offizielles ist. Woran erkennst du den Unterschied?

- Die Kennzeichnung "Docker Offical Image" fehlt
- Der Name des Herausgebers steht vor dem Image-Namen


5. Öffne die Seite des offiziellen nginx-Images und such den Abschnitt „How to use this image“. Was steht dort?

Dort wird anhand von Beispielen erklärt, wie man das Image verwendet. Einrichtung,Änderungen etc.

## Teil C: Tags und Versionen

Ein Image-Name besteht aus Name und Tag, getrennt durch einen Doppelpunkt: `nginx:1.27`. Lässt man den Tag weg, nimmt Docker automatisch `latest`.

1. Öffne auf Docker Hub beim nginx-Image den Reiter „Tags“. Notiere drei Tags.
2. Lade drei Varianten herunter und vergleiche sie:

   ```bash
   docker pull nginx:1.27
   docker pull nginx:1.27-alpine
   docker pull nginx:latest
   docker images nginx
   ```

3. Welche Variante ist am kleinsten? Was bedeutet „alpine“? Zusatzfrage: Warum kann ich nicht immer Alpine "Mini Linux" nehmen, ist doch viel kleiner..

nginx:1.27-alpine ist die kleinste Variante. 
Alpine ist eine besonders kleine Linux-Distribution die nur das nötigste enthält

zusatz:
Nicht alle Programme sind mit Alpine kompatible
Einige Werkzeuge/Bibliotheken fehlen standardmäßig


4. Eine Versionsnummer wie `1.27.3` hat drei Teile. Was könnten die bedeuten?

1 = Hauptversion - Große und grundlegende Änderungen

27 = Nebenversion - Neue Funktionen und Erweiterungen 

3 = Korrekturversion - Fehlerbehebung und Sicherheitsupdates

5. Ein Kollege schreibt in alle Anleitungen nur `nginx` ohne Tag. Welches Problem bekommt er in einem Jahr?

Docker verwendet automatisch den Tag latest. Dieser kann in einem Jahr auf eine andere Version verweisen.
Dadurch kann die Anleitung später nicht mehr funktionieren, weil Funktionen/Konfigurationen inkompatibel werden.

## Teil D: Der erste Test

```bash
docker run hello-world
```

1. Lies die Ausgabe in Ruhe. Docker erklärt darin selbst, welche vier Schritte passiert sind. Schreib sie in eigenen Worten auf.
2. Führ den Befehl noch einmal aus. Was fehlt diesmal in der Ausgabe und warum?
3. Läuft der Container noch? Prüfe es:

   ```bash
   docker ps
   docker ps -a
   ```

   Was ist der Unterschied zwischen den beiden Befehlen?

## Teil E: Der erste Webserver

```bash
docker run -d --name web -p 8080:80 nginx:1.27
```

1. Öffne die Seite über den Reiter „Ports“ im Browser.
2. Spiel den Lebenszyklus durch und prüfe nach jedem Schritt mit `docker ps -a` und im Browser, was sich ändert:

   ```bash
   docker stop web
   docker start web
   docker rm web
   ```

   Warum klappt `docker rm web` nicht, solange der Container läuft? Wie geht es trotzdem?

3. Zeichne den Lebenszyklus eines Containers als einfaches Bild: erstellt, läuft, gestoppt, gelöscht.

## Teil F: Begriffe zuordnen

Ordne zu: Image, Container, Registry, Docker Engine, Tag.

| Beschreibung | Begriff |
|---|---|
| Vorlage, aus der Container gestartet werden | |
| Laufende Instanz einer Vorlage | |
| Server, auf dem Vorlagen gespeichert werden, zum Beispiel Docker Hub | |
| Programm auf dem Rechner, das Container startet und verwaltet | |
| Versionsbezeichnung hinter dem Doppelpunkt | |
