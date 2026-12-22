<p align="center">
  <a href="https://github.com/Lapineko/Meridian">
    <img src="../../assets/meridian.png" alt="Meridian Logo" width="100" height="100">
  </a>
</p>

<h1 align="center">Meridian</h1>

<p align="center">
  <strong>Jenseits der Grenzen: Ihr eigener Kurs.</strong><br>
  <em>Your place Your pace</em>
</p>

<p align="center">
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg?style=flat-square" alt="Lizenz: GPL-3.0-or-later"></a>
  <a href="https://github.com/Lapineko/Meridian/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square&amp;logo=windows" alt="Plattform: Windows 10 / 11 x64"></a>
  <a href="../architecture.md"><img src="https://img.shields.io/badge/UI-C%2B%2B%2020%20%7C%20Win32%20%2B%20GDI%2B-25513E?style=flat-square&amp;logo=cplusplus" alt="UI: C++20, Win32, GDI+"></a>
  <a href="../verification.md"><img src="https://img.shields.io/badge/iOS-17.4%2B-black?style=flat-square&amp;logo=apple" alt="iOS: 17.4 oder neuer"></a>
  <a href="../../SECURITY.md"><img src="https://img.shields.io/badge/Privacy-Local--First%20%7C%20Zero--Telemetry-brightgreen?style=flat-square" alt="Datenschutz: local first, keine Telemetrie"></a>
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> · <a href="zh-TW.md">正體中文</a> · <a href="en.md">English</a> · <a href="fr.md">Français</a> · <strong>Deutsch</strong> · <a href="ja.md">日本語</a> · <a href="es.md">Español</a> · <a href="ko.md">한국어</a>
</p>

---

<p align="center">
  <img src="../screenshot.png" alt="Meridian Hauptfenster" width="850">
</p>

## Überblick

**Meridian** ist ein Werkzeug zur Simulation und zum Debugging von iOS-Standorten für Mobile-App-Entwickler und Tester, das auf dem Windows-Desktop läuft. Auf Basis des offiziellen DVT-Debugging-Protokolls (Developer Tools) von Apple überträgt es eine festgelegte WGS-84-Koordinate per USB als simulierten Standort an ein iPhone oder iPad. So lassen sich LBS-Verhalten, Kartendarstellung und Zeitzonenlogik von Apps in verschiedenen geografischen Regionen debuggen.

Das Frontend wird nativ mit **C++20 + Win32 + GDI+** gezeichnet und benötigt keine Laufzeitumgebungen wie Electron, Qt oder WebView2; die Gerätekommunikation übernimmt eine Python-Engine, die als separater Prozess eingefroren und auf `pymobiledevice3 11.12.5` festgelegt ist. Die Oberfläche zeichnet ihre eigene Vektor-Weltkarte (Natural-Earth-Daten) und enthält 9 voreingestellte Apple-Orte. Die App-Oberfläche ist auf Vereinfachtem Chinesisch, Traditionellem Chinesisch und Englisch verfügbar (automatische Erkennung anhand der Windows-Sprache); die in diesem Dokument genannten Schaltflächenbezeichnungen beziehen sich auf die englische Oberfläche.

> Meridian ist ein unabhängiges Open-Source-Werkzeug und in keiner Weise mit Apple Inc. verbunden.

## Funktionen

- **Nativ und schlank**: selbst gezeichnete Oberfläche in C++20 / Win32 / GDI+, statisch gegen die GCC-Laufzeit gelinkt, keine UI-Laufzeit eines Drittanbieters erforderlich.
- **Eigene Vektorkarte**: integrierte Natural-Earth-1:110m-Landdaten; ein Klick auf die Karte wählt einen Punkt aus. Koordinaten verwenden WGS 84.
- **Ortsvorgaben**: 9 integrierte Apple-Orte weltweit (siehe Abschnitt „Vordefinierte Orte“ unten) oder manuelle Eingabe beliebiger Breiten- und Längengrade.
- **Standard-Debugging-Schnittstelle**: nutzt den RSD-/DVT-Kanal von pymobiledevice3, um die System-Schnittstelle zur Standortsimulation (Location Simulation) aufzurufen — eine standardmäßige Entwickler-Debugging-Funktion.
- **Unterstützung beim Entwicklermodus**: erkennt den Status des Entwicklermodus des Geräts und kann eine Aktivierungsanfrage an das Gerät senden (die endgültige Bestätigung erfolgt auf dem Gerät).
- **Wiederherstellung auf Sitzungsebene**: Das Beenden einer Sitzung oder das Schließen des Fensters löscht den simulierten Standort aktiv; wird die Wiederherstellung vom Gerät nicht bestätigt, zeigt die Oberfläche dauerhaft eine Warnung an, statt fälschlich Erfolg zu melden.
- **Datenschutz zuerst**: keine Telemetrie, keine Protokoll-Uploads; Gerätekennungen überschreiten niemals die Prozessgrenze — die Oberfläche kommuniziert mit der Engine ausschließlich über zufällige temporäre Token.
- **Mehrsprachige Oberfläche**: Vereinfachtes Chinesisch / Traditionelles Chinesisch / Englisch, automatisch nach der Windows-Anzeigesprache ausgewählt, manuell umschaltbar.

## Oberflächenvorschau

| Arbeitsbereich | Verbindungsanleitung | Über & Datenschutz |
| :---: | :---: | :---: |
| ![Arbeitsbereich](../screenshot.png) | ![Verbindungsanleitung](../guide.png) | ![Über & Datenschutz](../privacy.png) |

## Schnellstart

### Voraussetzungen

- **Betriebssystem**: Windows 10 oder Windows 11 (x64).
- **Treiber**: Installieren Sie die offizielle App [Apple Devices](https://apps.microsoft.com/detail/9np83lwlpz9k) oder das aktuelle iTunes, um den Apple-Mobile-Device-USB-Treiber zu erhalten.
- **Kabel**: ein USB-Datenkabel, das Datenübertragung unterstützt (Original oder MFi-zertifiziert).

### Schritte

1. Laden Sie `Meridian-0.1.0-windows-x64.zip` von der [Releases](https://github.com/Lapineko/Meridian/releases)-Seite dieses Repositorys herunter.
2. **Entpacken Sie das Archiv vollständig** in einen beliebigen Ordner und belassen Sie `Meridian.exe` in seiner relativen Position zu den Ordnern `engine/`, `data/` und `assets/`.
3. Starten Sie `Meridian.exe` mit einem Doppelklick (die Oberflächensprache folgt dem System; über die Sprachschaltfläche links neben der oberen Registerkartenleiste lässt sie sich umschalten).
4. Verbinden Sie Ihr iPhone per USB-Datenkabel mit dem PC, entsperren Sie das Telefon und tippen Sie in der Aufforderung auf **„Diesem Computer vertrauen“**.
5. Stellen Sie sicher, dass der Entwicklermodus auf dem Gerät aktiviert ist (siehe Abschnitt „Entwicklermodus“ unten), und klicken Sie auf **„Scan Devices“**.
6. Wählen Sie das Gerät in der Dropdown-Liste aus, klicken Sie dann auf eine Ortsvorgabe, auf **„You Are Here“**, um eine ungefähre Koordinate aus Ihrem aktuellen Netzwerk zu übernehmen, oder geben Sie WGS-84-Koordinaten direkt ein, und klicken Sie schließlich auf **„Start Simulation“**.
7. Öffnen Sie die integrierte Karten-App auf dem iPhone, um die Standortsänderung zu beobachten.
8. Klicken Sie nach Abschluss auf **„Restore Real Location“** und prüfen Sie in der Karten-App, ob der echte Standort wiederhergestellt ist.

## Entwicklermodus

Die Standortsimulation setzt voraus, dass sich das Gerät im Entwicklermodus befindet. Unter Windows stehen zwei Wege zur Verfügung:

**Methode 1: manuell auf dem Telefon aktivieren (empfohlen)**

Öffnen Sie auf dem iPhone **Einstellungen → Datenschutz und Sicherheit → Entwicklermodus**, schalten Sie die Option ein und starten Sie das Gerät bei Aufforderung neu.

**Methode 2: Aktivierungsanfrage durch Meridian**

Die Software kann über den AMFI-Dienst eine Aktivierungsanfrage für den Entwicklermodus an das ausgewählte Gerät senden; das Gerät startet anschließend neu, und die endgültige Bestätigung erfolgt weiterhin auf dem Telefonbildschirm.

> [!IMPORTANT]
> Aufgrund der iOS-Sicherheitsmechanismen wird die Anfrage vom System abgelehnt, solange ein Sperrcode eingestellt ist (die Software zeigt einen entsprechenden Fehler an). Wenn Sie diese Methode nutzen möchten, deaktivieren Sie den Sperrcode zunächst selbst vorübergehend unter **Einstellungen → Face ID & Code** auf dem Telefon (Face ID wird ebenfalls vorübergehend deaktiviert). **Meridian liest, protokolliert oder speichert Ihren Code niemals.** Nach dem Senden der Anfrage startet das iPhone automatisch neu; bestätigen Sie „Entwicklermodus aktivieren“ auf dem Telefonbildschirm und **aktivieren Sie anschließend sofort wieder Ihren Code und Face ID**. Für Geräte, die sich bereits im Entwicklermodus befinden, muss der Code nicht deaktiviert werden.

## Umfang, Grenzen und Kompatibilität

- **Funktionsweise**: Das Werkzeug ruft über das Standard-DVT-Protokoll die System-Schnittstelle zur Standortsimulation auf und ändert die vom Gerät gemeldete simulierte GPS-Koordinate. Ein erfolgreicher Schnittstellenaufruf bedeutet nur, dass der Protokollablauf abgeschlossen wurde — **keine unabhängige Überprüfung des tatsächlichen Standorts des Geräts**.
- **Systemversionen**: Der Quellcode erzwingt **iOS 17.4 oder neuer** (ältere Versionen werden ausdrücklich abgelehnt). Die Verfügbarkeit auf neueren Versionen hängt von der Unterstützung durch `pymobiledevice3 11.12.5` und das passende personalisierte Developer Disk Image (DDI) ab; bei der ersten Verbindung muss möglicherweise ein Image für die aktuelle iOS-Version über das Netzwerk heruntergeladen werden.
- **Verifizierungsstand**: Die Unit-Tests laufen gegen simulierte Geräte und decken Koordinatenprüfung, anonyme Geräteerkennung, Sitzungswiederherstellung, Trennungserkennung usw. ab; **das tatsächliche GPS-Verhalten und die Kompatibilität mit den neuesten iOS-Versionen wurden nicht auf echter Hardware verifiziert** — siehe [docs/verification.md](../verification.md). Dieses Dokument stellt keine Kompatibilitäts- oder Erfolgsgarantie dar.
- **Regionale Diensteinschränkungen**: Das Simulieren von GPS-Koordinaten **schaltet keine regiongebundenen Systemdienste frei (z. B. Apple Intelligence) und verspricht dies auch nicht**. Die Verfügbarkeit solcher Funktionen hängt vom Gerätechip, der iOS-Version, der Systemsprache, den Siri-Einstellungen und den serverseitigen Richtlinien von Apple ab. Laut [offizieller Apple-Dokumentation](https://support.apple.com/de-de/121115) sind auf in Festlandchina gekauften iPhone-Modellen Funktionen wie Apple Intelligence nicht verfügbar; dieses Werkzeug **verändert nicht die Region Ihres Apple-Accounts, manipuliert nicht die Hardware-Verkaufsregion und kann systemseitige oder serverseitige Autorisierung nicht umgehen**.
- **Standortwiederherstellung**: Beim normalen Schließen des Fensters oder einem Klick auf „Restore Real Location“ wird der simulierte Zustand aktiv gelöscht. Bei unerwarteter Trennung, einem Absturz oder erzwungener Beendigung kann die Wiederherstellung fehlgeschlagen sein — die Oberfläche warnt in diesem Fall dauerhaft; verbinden Sie das Gerät erneut und klicken Sie auf Wiederherstellen, oder starten Sie das iPhone einfach neu (ein Neustart setzt den simulierten Standort zurück).
- **Apple Watch**: Gekoppelte Zubehörgeräte wie die Apple Watch können theoretisch synchron betroffen sein; der Autor besitzt jedoch kein solches Gerät zur praktischen Überprüfung und hat keine Watch-spezifischen Routinen geschrieben. Entsprechende Anpassungen durch die Community sind willkommen.

## Vordefinierte Orte

Die Vorgaben sind in [`data/presets.json`](../../data/presets.json) definiert; die Koordinaten stammen aus öffentlichen Apple-Seiten (strukturierte Daten der Retail-Seiten; Apple Park ist ein ungefährer Campus-Mittelpunkt). Die Vorgaben dienen lediglich der schnellen Auswahl repräsentativer Orte — auf Protokollebene sind alle Koordinaten gleichwertig. Für genaue Punkte geben Sie WGS-84-Werte direkt ein.

| Region | Ort | Breitengrad | Längengrad |
| :--- | :--- | ---: | ---: |
| USA | Apple-Park-Campus | 37.334643 | -122.008972 |
| USA | Apple Park Visitor Center | 37.332890 | -122.005200 |
| Hongkong, China | Apple ifc mall | 22.284630 | 114.159172 |
| Japan | Apple Marunouchi | 35.680176 | 139.763855 |
| Vereinigtes Königreich | Apple Regent Street | 51.514240 | -0.142140 |
| Deutschland | Apple Kurfürstendamm | 52.503630 | 13.328650 |
| Frankreich | Apple Champs-Élysées | 48.872217 | 2.301233 |
| Singapur | Apple Marina Bay Sands | 1.283286 | 103.857547 |
| Australien | Apple Sydney | -33.868890 | 151.206780 |

## Datenschutz und Netzwerktransparenz

- **Keine Telemetrie, lokal zuerst**: Es werden keine Gerätenamen, Seriennummern, UDIDs, Standortverläufe oder Absturzprotokolle aufgezeichnet; es gibt keinen im Hintergrund residenten Prozess, kein Kontosystem und keinen Mechanismus zur Datenmeldung.
- **Prozessisolierung**: Gerätekennungen werden nur innerhalb des Hintergrund-Engine-Prozesses verwendet; das Frontend kommuniziert ausschließlich über zufällige temporäre Token, ohne Schreibzugriff auf Datenträger oder Protokolle; Rohausgaben und Ausnahmetexte von Drittbibliotheken werden verworfen.
- **Transparentes Netzwerkverhalten**:
  - Alle Standortsänderungen erfolgen innerhalb des USB-Kanals zwischen Ihrem PC und Ihrem eigenen Gerät.
  - Beim ersten Einbinden eines personalisierten Developer Disk Image (DDI) kann eine Verbindung zu den offiziellen Apple-Servern erforderlich sein, um ein passendes signiertes Image herunterzuladen.
  - Ein Klick auf **„You Are Here“** stellt eine schreibgeschützte HTTPS-Abfrage an öffentliche IP-Geolokalisierungsdienste (ipapi.co / ipwho.is), um eine ungefähre Referenzkoordinate einzutragen; die Abfrage überträgt keine Hardware-Kennungen und führt keine Standortprotokolle.

## Architektur

- **Frontend**: `src/main.cpp` — C++20-/Win32-/GDI+-Anwendung mit einem einzigen Fenster, selbst gezeichneter Karte und Steuerelementen, DPI-fähig.
- **Engine**: `backend/bridge.py` — mit PyInstaller zu `engine/meridian-engine.exe` eingefroren; kommuniziert über anonyme Pipes als JSON Lines mit dem Frontend (Befehle über stdin / Ereignisse über stdout), ohne Shell und ohne Netzwerk-Listener.
- **Gerätekanal**: USB-Erkennung → Kopplungs- und Entwicklermodusprüfung → Einbinden der personalisierten DDI → UserspaceRsdTunnel → DVT LocationSimulation; während einer Sitzung wird die USB-Präsenz alle 2 Sekunden geprüft, und jeder Schritt hat ein Zeitlimit – mit wenigen Ausnahmen wie dem DDI-Download.
- Details zum Design siehe [docs/architecture.md](../architecture.md).

## Aus dem Quellcode bauen

### 1. C++-Frontend unter WSL crosskompilieren

Empfohlen: Ubuntu 24.04 (WSL 2) mit MinGW-w64-Cross-Kompilierung:

```bash
sudo apt-get update
sudo apt-get install -y g++-mingw-w64-x86-64-posix cmake ninja-build
cd /mnt/c/path/to/meridian
bash scripts/build-wsl.sh
```

Die Ausgabe wird nach `.build/windows/Meridian.exe` geschrieben, statisch gegen die GCC-Laufzeit gelinkt.

### 2. Python-Engine unter Windows einfrieren und paketieren

Führen Sie in Windows PowerShell (Python 3.12 x64) der Reihe nach aus:

```powershell
py -3.12 -m venv .build/venv
.build/venv/Scripts/python.exe -m pip install -r requirements-lock.txt pyinstaller==6.19.0
.build/venv/Scripts/python.exe -m unittest discover -s tests -v
./scripts/package.ps1 -Python .build/venv/Scripts/python.exe
```

`scripts/package.ps1` führt der Reihe nach aus: vollständige Unit-Tests → Einfrieren der Engine nach `release/Meridian/engine` → Selbsttests von Engine und Frontend (`--self-test`) → Audits zu Datenschutz und sensiblen Informationen → Erzeugen von `Meridian-0.1.0-windows-x64.zip`, des Quellarchivs und eines SHA256-Manifests, gefolgt von einem Smoke-Test des portablen Pakets. Der CI-Workflow liegt in [.github/workflows/build.yml](../../.github/workflows/build.yml).

### 3. Kommandozeilen- und Selbsttest-Werkzeuge

- `ios_location_tool.py`: optionales CLI-Frontend, z. B. `python ios_location_tool.py --preset 1`, `python ios_location_tool.py --lat 37.334643 --lon -122.008972` oder `--clear` (zuvor müssen die Abhängigkeiten aus `requirements.txt` installiert sein).
- `diagnose_system.py`: gibt eine JSON-Abhängigkeits-Selbstprüfung aus (Betriebssystem, Python- und pymobiledevice3-Versionen, Ergebnis der Koordinatenprüfung).
- `Meridian.exe --self-test report.json`: führt den nativen UI-Selbsttest aus; `Meridian.exe --render-preview out.png [Seite 0-2] [Sprache 0-2]`: rendert eine UI-Vorschau offline.
- `engine/meridian-engine.exe --self-test`: reiner Import-Selbsttest der eingefrorenen Engine (verbindet kein Gerät).

## Mitwirken

Verbesserungen bei Kompatibilität, Barrierefreiheit, Karteninteraktion und Formulierungen sind willkommen; Konventionen siehe [CONTRIBUTING.md](../../CONTRIBUTING.md). Wichtige Punkte:

- Die stdout des Backends darf nur anonyme JSON-Ereignisse übertragen; fügen Sie keine Rohausnahmen, UDIDs, Gerätenamen oder vollständigen Befehlsprotokolle hinzu.
- Schreiben Sie niemals „Befehl gesendet“ als „physischer Standort verifiziert“; Fehler bei der Wiederherstellung müssen in der Oberfläche sichtbar sein.
- Nach Änderungen an der Gerätelogik `python -m unittest discover -s tests -v` ausführen.
- Fehlerberichte sollten nur iOS-Version, Geräteklasse, App-Version, anonymen Fehlercode und Reproduktionsschritte enthalten; reichen Sie keine Kopplungsdatensätze, Apple-IDs, Seriennummern oder persönlichen Standortdaten ein (siehe [SECURITY.md](../../SECURITY.md)).

## Haftungsausschluss und Nutzungsregeln

> [!IMPORTANT]
> Dieses Projekt ist ein Open-Source-Werkzeug für Mobile-Entwicklungs-Tests und technische Forschung.

1. **Vorgesehener Zweck**: ausschließlich zum Debuggen von LBS-Szenarien durch Mobile-App-Entwickler, zum Testen des Kartenverhaltens über Regionen hinweg sowie zur akademischen Forschung an Kommunikationsprotokollen auf niedriger Ebene.
2. **Verbotener Missbrauch**: Die Software darf nicht für Handlungen verwendet werden, die gegen Gesetze und Vorschriften verstoßen, die berechtigten Rechte Dritter verletzen oder den fairen Wettbewerb beeinträchtigen, einschließlich, aber nicht beschränkt auf:
   - betrügerische Auftragsannahme, Auftrags-Sniping oder Dispositionsbetrug auf Ride-Hailing-, Fracht- oder Sofortlieferplattformen;
   - Standortfälschung und Stempeluhrbetrug in betrieblichen Anwesenheits-Apps;
   - Cheats, Bots oder Profit-Farming, die den fairen Spielbetrieb in Online-Spielen beeinträchtigen;
   - die Umgehung behördlicher Richtlinien oder der Verstoß gegen Nutzungsbedingungen (ToS) Dritter.
3. **Haftungsbeschränkung**: Die Autoren und Mitwirkenden übernehmen keine Haftung für Rechtsstreitigkeiten, behördliche Sanktionen, Kontosperrungen, Datenverluste oder Hardwaredefekte, die einer Person oder Organisation direkt oder indirekt durch die Nutzung oder Verbreitung dieser Software entstehen. Das Herunterladen, Klonen, Bauen oder Ausführen dieser Software gilt als Annahme dieser Regeln.

## Lizenz und Danksagungen

- Dieses Projekt ist unter der **[GPL-3.0-or-later](../../LICENSE)**-Lizenz Open Source.
- Das Gerätekommunikationsprotokoll basiert auf [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 11.12.5 (GPL-3.0-or-later).
- Die JSON-Verarbeitung verwendet [nlohmann/json](https://github.com/nlohmann/json) 3.12.0 (MIT, in `third_party/` eingebunden).
- Kartendaten verwenden [Natural Earth](https://www.naturalearthdata.com/) 1:110m-Landdaten (gemeinfrei).
- Alle weiteren Drittanbieter-Abhängigkeiten und vollständigen Lizenztexte siehe [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md) und das Verzeichnis `licenses/` im Release-Paket.
- Meridian ist ein unabhängiges Open-Source-Werkzeug und wird von Apple Inc. weder unterstützt noch mit ihm in Verbindung gebracht.
