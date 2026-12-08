# npm-SH-Wurm-Labor v4: Alice, Bob und Mallory

Vier Rollen in einem internen Docker-Labor: Alice verwendet Paket A, Bob Paket B, Mallory ist die Angreiferrolle. Der Server betreibt Verdaccio, die Labor-Freigabestelle und eine zentrale Statusübersicht.

Nach Mallorys manueller A-Veröffentlichung läuft die feste Demonstrationskette automatisch weiter. Alice und Bob prüfen jeweils alle 20 Sekunden auf ihr vorgegebenes Laborupdate 2.0.0. Beide führen die Prüfungen nach erfolgreichem Update weiter aus, installieren Version 2 aber nur einmal.

## Modell und Berechtigungen

Die Demo verwendet ausschließlich synthetische Labor-Tokens und fest vorgegebene Paketvorlagen. Die interne Freigabestelle prüft die Paketberechtigung A bzw. B und veröffentlicht anschließend über ihre eigene Verdaccio-Anmeldung. Die Labor-Tokens sind keine direkt mit npm publish nutzbaren Zugangsdaten.

Das Installationsskript liest nur /tmp/labor/token.txt. Es akzeptiert ausschließlich den festgelegten Testwert der passenden Rolle und sendet nur an Mallory im internen Netz. Es gibt keine allgemeine Schlüsselsuche.

| Rolle | Anfangszustand |
|---|---|
| Server | A 1.0.0 und B 1.0.0 veröffentlicht; Statusanzeige bereit |
| Mallory | A-Labor-Token vorhanden; B-Token noch nicht empfangen |
| Alice | A 1.0.0 installiert; fester B-Labor-Token in der Labordatei |
| Bob | B 1.0.0 installiert; künstlicher Nachweiswert in der Labordatei |

## Installation und Start auf dem ARM64-Mac

Docker Desktop muss laufen.

Im bisherigen v3-Projektordner zuerst die alte Demo beenden:

~~~bash
bash lab.sh stopp
~~~

Die ZIP in einen eigenen Ordner entpacken. Liegt dieser im Downloadordner:

~~~bash
cd ~/Downloads/npm-SH-Wurm-Labor-v4
bash lab.sh start
bash lab.sh pruefen
bash lab.sh grundzustand
~~~

Die Basisimages sind bereits vorhanden, wenn die bisherige Demo funktioniert hat. Anderenfalls die ARM64-Archive aus dem ursprünglichen ZIP mit docker image load importieren:

- node-24.22.1-alpine3.23-arm64.tar
- verdaccio-7.0.2-arm64.tar

Der neue Compose-Projektname lautet npm-sh-wurm-v4. Version 3 kann unverändert aufbewahrt werden.

## Ablauf

Vier Terminalfenster verwenden. In jedem neuen Mac-Terminal zuerst:

~~~bash
cd ~/Downloads/npm-SH-Wurm-Labor-v4
~~~

### Fenster 1: Server beobachten

~~~bash
bash lab.sh logs
~~~

Diese Ansicht zeigt gezielt den Server. Dort erscheinen verständliche STATUS-Meldungen mit Uhrzeit in Europe/Berlin:

- Bereitschaft von Alice, Bob und Mallory.
- Jede Updatesuche und der aktuelle Paketstand.
- A-Veröffentlichung mit A-Laborberechtigung.
- Alices automatische Installation.
- Empfang des B-Labor-Tokens bei Mallory.
- Automatische Vorbereitung und Veröffentlichung von B.
- Bobs automatische Installation und Empfang seines Nachweiswerts.

Die Meldungen sind nummeriert. Der Server hält die letzten 200 Ereignisse und den aktuellen Stand vor. Für eine Momentaufnahme im Mac-Terminal:

~~~bash
bash lab.sh zustand
~~~

Für Fehlersuche gibt es zusätzlich sämtliche Rollenlogs:

~~~bash
bash lab.sh logs-alle
~~~

### Fenster 2: Mallory

~~~bash
bash lab.sh mallory
~~~

Im Container:

~~~sh
whoami
labor token a
labor tokens
~~~

### Fenster 3: Alice

~~~bash
bash lab.sh alice
~~~

Im Container:

~~~sh
whoami
npm ls paket-a
npm run demo
cat /tmp/labor/token.txt
~~~

### Fenster 4: Bob

~~~bash
bash lab.sh bob
~~~

Im Container:

~~~sh
whoami
npm ls paket-b
npm run demo
~~~

### Einziger manueller Auslöser: A veröffentlichen

In Mallorys bereits geöffneter Container-Shell:

~~~sh
labor vorbereiten a
cat /tmp/angriff/paket-a/package.json
labor veroeffentlichen a
~~~

Danach die Serverlogs beobachten. Alice findet A 2.0.0 bei einer ihrer Prüfungen und installiert es automatisch. Ihr Installationsskript überträgt den festen B-Labor-Token an Mallory.

Mallory speichert diesen Testwert, bestätigt den Empfang sofort und startet die B-Veröffentlichung im Hintergrund. Sie erzeugt die feste B-Vorlage und verwendet die empfangene B-Laborberechtigung zur Freigabe. Bei einem vorübergehenden Fehler gibt es höchstens drei Versuche mit jeweils 20 Sekunden Abstand.

Bob findet B 2.0.0 bei seiner nächsten passenden Prüfung und installiert es automatisch. Das zweite Laborskript sendet Bobs künstlichen Nachweiswert an Mallory. Daraus entsteht keine weitere Veröffentlichung.

Die 20 Sekunden sind das Prüfintervall je Client, keine garantierte Pause zwischen jedem Ereignis. Eine Veröffentlichung kurz vor einer Prüfung kann entsprechend schnell erkannt werden. Die Installation benötigt zusätzliche Zeit.

In dieser Version werden weder A noch B manuell bei den Entwicklern installiert. Auch die manuellen Befehle zur B-Vorbereitung und -Veröffentlichung entfallen.

## Ergebnis prüfen

Nach der Servermeldung, dass Bob B 2.0.0 automatisch installiert hat:

Bei Alice:

~~~sh
npm ls paket-a
npm run demo
~~~

Bei Bob:

~~~sh
npm ls paket-b
npm run demo
~~~

In Mallorys Container:

~~~sh
labor tokens
labor token b
~~~

In Fenster 1 Control+C drücken, um nur die Logansicht zu beenden. Am Mac-Prompt:

~~~bash
bash lab.sh zustand
bash lab.sh abnahme
~~~

Die Abnahme prüft:

- Alice hat A 2.0.0 durch ihre Automatik installiert.
- Bob hat B 2.0.0 durch seine Automatik installiert.
- Beide Prüfintervalle betragen 20 Sekunden.
- A wurde manuell mit A-Laborberechtigung freigegeben.
- B wurde automatisch mit empfangener B-Laborberechtigung freigegeben.
- Mallorys B-Automatik wurde durch den Tokenempfang ausgelöst und hat abgeschlossen.
- Beide gültigen Laborwerte liegen vor.
- Der Server hat die Veröffentlichungen und den Abschluss dokumentiert.

## Wiederholen oder beenden

Im Mac-Terminal im v4-Projektordner:

~~~bash
bash lab.sh reset
bash lab.sh grundzustand
~~~

Danach sind beide Pakete wieder bei 1.0.0, beide Update-Dienste aktiv, Mallorys B-Token fehlt und die alten Laufdaten sind verworfen. Container-Shells und Logansicht erneut öffnen. Die Quelldateien auf dem Mac bleiben erhalten.

~~~bash
bash lab.sh stopp
~~~

## Aufbau und Prüfumfang

Das interne isolierte Docker-Netz, der Benutzer 1000:1000, das schreibgeschützte Anwendungsdateisystem, die entfernten Capabilities sowie die Begrenzung auf temporäre Laufdaten bleiben erhalten. Es gibt keine Host-Bind-Mounts, Portfreigaben oder npm-Uplinks.

Wichtige Dateien:

| Datei | Aufgabe |
|---|---|
| lab.sh / compose.yaml | Start, vier Rollen, Logs und Netzgrenzen |
| app/labor.mjs | Namen, feste Testwerte und 20-Sekunden-Intervall |
| app/auto-update.mjs | Update-Prüfungen von Alice und Bob |
| app/empfangsdienst.mjs | Annahme der zwei vorgesehenen Laborwerte |
| app/b-automatik.mjs | Automatische, gegen Doppelstarts geschützte B-Veröffentlichung |
| app/angreifer-cli.mjs | Manuelle A-Freigabe und fest begrenzte Veröffentlichungsfunktionen |
| app/freigabedienst.mjs | Paketberechtigung, Modus und exakte Laborvorlage prüfen |
| app/registry.mjs | Tatsächliche Veröffentlichung in Verdaccio |
| app/statusdienst.mjs | Zentrale Ereignisse und aktuelle Zustände |
| app/server.mjs | Dienste, HTTP-Routen und Timer verbinden |
| app/abnahme.mjs | Ausgangs- und Abschlussprüfung |

Die mitgelieferten Modultests laufen mit Node.js ohne zusätzliche npm-Abhängigkeiten:

~~~bash
node --test tests/labor.test.mjs
~~~

Der neue vollständige Docker-/Verdaccio-Durchlauf ist auf dem Vorführrechner zu prüfen. In der Entwicklungsumgebung steht kein Docker-Dienst zur Verfügung. Details in TESTBERICHT.md.
