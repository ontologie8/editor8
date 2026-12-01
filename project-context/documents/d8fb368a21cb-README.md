<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# editor8

<!-- human-editor:start -->
## Human Editor auf SharePoint

VERIFIED am 30.10.2026: Der [Human Editor in SaC8](https://funktion8.sharepoint.com/sites/SaC8/SitePages/Editor8.aspx) läuft als App-Version 0.3.0.0. Die beauftragte Migration ist für den bestätigten SaC8-Modellbestand umgesetzt und im Zielhost geprüft: Modellbaum und Graph, strukturierte Felder, neue Begriffe, tatsächlicher Graph-/Feldvergleich, getrennte Speicherung und Wiederöffnung eigener Entwürfe sowie vorhandenes Handbuch und Training. RDF und JSON müssen zur normalen Pflege nicht als Quelltext eingegeben werden.

42 JavaScript-Modul-/Speicherprüfungen, 64 Python-Tests und 56 Browserprüfungen bestanden. Der echte SaC8-Lauf hat zwei ausdrücklich künstliche, getrennte Vorschläge gespeichert und erneut gelesen; beide Ausgangsdateien blieben bytegleich. Nachweis: Prüfbericht 0.3.0.0 (historical local source: `artifacts/sharepoint-host-20261030/0.3.0.0/pruefbericht.json`). Die Prüfung verwendet das ausdrücklich zugelassene funktion8-Betreiberkonto und erteilt keine Fachfreigabe.

GitHub-GitOps bleibt ausgeschaltet. Vollständige semantische Modellprüfung und Übernahme folgen dem Verfahren des Modellbestands. TeamsTab wird vom Paket unterstützt; ein editor8-Tab und dessen Teams-Prüfung sind noch nicht eingerichtet. Die Belege zu 0.2.0 bleiben der historische technische Pilot.
<!-- human-editor:end -->

## Aktueller Scope: SharePoint und Teams (30.10.2026)

SharePoint Online ist die Zielplattform für Hosting und Modellablage. GitOps auf GitHub ist kein Projektziel mehr. SaC8 unter `https://funktion8.sharepoint.com/sites/SaC8` ist der bestätigte erste Arbeitsraum. `ontologie8/schema` bleibt führend für Schema-, Modul- und Paketdefinitionen; editor8 führt die Bearbeitungsoberfläche. Akten- und Instanzdaten bleiben in den nutzenden Anwendungen.

Der Editor wird als SPFx-Webpart für SharePoint und optional als Teams-Tab vorbereitet. Der bisherige Python-Server läuft nicht in SharePoint; seine erforderlichen Funktionen müssen in den Browser portiert oder als gesonderter Dienst geplant werden. Die bisherige Azure-/GitHub-Implementierung ist ein erhaltener Übergangsstand. Ihre PR-, Commit- und Anmeldeabläufe sind keine Abnahmebedingungen des neuen Ziels. Fachprüfung, App-Zulassung und Datenrechte bleiben getrennt.

[Migration, Kontokontext und Skills](b5c341272f49-sharepoint-migration.md) · [SPFx-Human-Editor 0.3.0](c1ce612c06d4-README.md) · aktueller Prüfbericht (historical local source: `artifacts/sharepoint-host-20261030/0.3.0.0/pruefbericht.json`).

## Verbindlicher lokaler Projektbetrieb (17.10.2026)

Der aktuelle Projektordner unter `C:\of\srv` ist der maßgebliche Arbeitsstand. Entwicklung, Prüfung und lokale Bereitstellung benötigen weder Git noch ein `.git`-Verzeichnis. Der Projektstamm liegt außerhalb von OneDrive; automatische Cloud-Synchronisierung und OneDrive-Dateiversionen sind für neue Änderungen nicht eingerichtet. Eine unabhängige Sicherung und Wiederherstellbarkeit sind noch nicht nachgewiesen.

Gespeicherte Ergebnisse und passende lokale Prüfungen schließen lokale Arbeit vollständig ab. Commit, Branch, Push, Pull Request, Remote-Parität, CI und Cloud-Deployment sind keine allgemeine Abschlussbedingung. GitHub/GitLab-Zugänge bleiben benutzerbezogen erhalten; Fetch, Pull, Push, PR/MR und Veröffentlichung erfolgen ausschließlich auf ausdrücklichen Auftrag. Bei einer beauftragten Veröffentlichung gelten zusätzlich die jeweiligen Sicherheits-, Fach-, Lizenz- und Providerprüfungen.

Diese Betriebsregel ersetzt frühere GitOps-, GitHub-first-, Commit-/Push- und obligatorische Hosting-Vorgaben in diesem Projekt. Historische Git-Hashes, Quellen-URLs und befristete Release-Nachweise bleiben Herkunftsnachweise; sie sind keine Voraussetzung für normale lokale Entwicklung. Fachliche und rechtliche Freigaben bleiben erhalten. Vorhandene Release-/Cloudwerkzeuge sind optionale Veröffentlichungspfade; ihre Git-gebundenen Sicherheitsprüfungen dürfen nicht als lokale Entwicklungsfreigabe umgangen werden.

Editor für Schemadefinitionen und versionierte Fachmodelle; Zielbetrieb auf SharePoint Online mit optionalem Teams-Tab.

**Software und Daten sind getrennt:** Dieses Repository enthält den Editor. [notariat8/ontology](https://github.com/notariat8/ontology) pflegt die Notar-Fachmodelle; [NaC](https://github.com/notariat8/NaC) pflegt die führenden Prozessabläufe. Der aktuelle Datenadapter unterstützt das NaC-RDF-Schema; weitere Schemata benötigen eigene Adapter. Die 20-Fall-Grenze liegt im Notardatensatz, nicht im Editor-Code.

## Bedienung

Für **Ontologiepfleger und Notare** stehen das [Produkthandbuch](../../docs/product/README.md) und der [Grundkurs](../../training/README.md) bereit, im Editor unter **Hilfe**. Sie erklären die Pflege der ausgewählten Fachmodelle. Fachliche Nutzer benötigen keine Programmierkenntnisse und wirken über die Modellpflege nicht an diesem Software-Repository mit.

Die Desktop-Oberfläche folgt der freigegebenen Office-Struktur: außen **Verstehen, Bearbeiten, Prüfen**, daneben das Datenprojekt mit seinem Baum und in der Mitte der Arbeitsbereich. Beim Bearbeiten bleibt der Graph sichtbar; Details und Formular stehen rechts. **Datei, Startseite, Ansicht und Hilfe** liegen oben. Das Menüband lässt sich mit seinem Pfeil oder **Strg+F1** einklappen und durch Anklicken einer Registerkarte vorübergehend öffnen. Das Hamburger-Menü schaltet den Datenbaum unabhängig davon um.

**Öffnen, Speichern und Drucken** stehen unter Datei. Speichern zeigt zunächst den Vergleich und verlangt die Bestätigung der Änderung im Datenentwurf. Die allgemeine Hilfe steht oben; das Fragezeichen am ausgewählten Baustein erläutert dessen Kontext. Menüs und Datenprojekt-Auswahl bleiben erreichbar, während Baum und Arbeitsinhalt bei Bedarf innerhalb ihrer Bereiche scrollen. [DESIGN.md](../../DESIGN.md) hält die Maße und Microsoft-Referenzen fest.

## Editorentwicklung und Betrieb

Die folgenden technischen Abschnitte richten sich an den Verantwortlichen dieses Software-Repositories. Die [Entwickler- und Betriebsdokumentation](../../docs/development/README.md) bündelt Konfiguration, Hosting, Tests und die Pflege der Hilfetexte. Fachmodelle und ihre Zuständigkeiten verbleiben in den getrennten Datenrepositories.

### Lokal starten

Python 3.12 oder neuer und ein separater lokaler Datenprojektordner werden benötigt. Git ist nicht erforderlich.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:EDITOR8_DATA_ROOT = 'C:\of\srv\github\ofunk\notariat8\ontology'
pwsh -NoProfile -File .\scripts\Start-LocalEditor.ps1
```

Der Server öffnet `http://127.0.0.1:8765/`. Er liest und bearbeitet ausschließlich den ausdrücklich angegebenen Datenprojekt. Lokale Änderungen werden nach Vorschau und Bestätigung direkt als Dateien gespeichert. „Zur Prüfung einreichen“ führt die Datenvalidatoren aus und speichert einen lokalen JSON-Prüfnachweis unter `local-reviews/`; notarielle Fachfreigabe bleibt ausstehend. Für diesen lokalen Datenprojektordner außerhalb von OneDrive ist keine aktuelle OneDrive-Dateiversionierung eingerichtet; ein unabhängiger Sicherungs- und Wiederherstellungsweg ist noch nicht nachgewiesen. Es erfolgen keine automatischen Git-/GitHub-Aktionen. Die Cloudvariante benötigt auf Nutzergeräten weder Python noch Git.

### Bisheriger Azure-/GitHub-Betrieb (Übergangsstand)

Die App zeigt den ausgelieferten Softwarecommit als „Editor-Release“ mit einem direkten GitHub-Link. Die Liste auswählbarer Datenziele liegt in `config/data-repositories.json`. [Datenrepositories und Benutzer](../../docs/data-repositories-and-users.md) beschreibt Auswahl, Nutzerzulassung und notarielle Rollen.

```powershell
python scripts/cloud_editor.py
```

Der Container startet diesen Server. `GITHUB_REPOSITORY` bezeichnet das Datenprojekt, etwa `notariat8/ontology`, niemals `ontologie8/editor8`. Die GitHub-App-Registrierung gehört dem Editorbetreiber `ontologie8`; die Installation für Datenrechte bleibt beim jeweiligen Datenbetreiber. [App-Eigentum und Dateninstallation](../../docs/github-app-ownership.md) beschreibt die bestätigte Trennung und Betriebshelfer. GitHub-App-Zugang, erlaubte Nutzer, Reviewer und HTTPS-Ursprung werden im Host konfiguriert. [Datenvertrag](../../docs/data-contract.md), [Betrieb](../../docs/editor-hosting.md), [Produktstand](../../docs/editor-produktstand.md) und [Migration](../../docs/migration.md) erklären Voraussetzungen und Prüfgrenzen. Secrets ausschließlich im Host speichern.

### Software prüfen

Handbuch und Training werden mit der Software gepflegt. Die [Pflegeanleitung](../../docs/development/README.md#produkthilfe-und-training-pflegen) beschreibt ihre Quellen und Generierung; die Browserprüfung kontrolliert alle 18 Folien, Lernfragen und die künstliche Speicherübung.

```powershell
python -m unittest discover -s tests -q
python scripts/build_learning.py --check
node --check editor/app.js
node --check editor/learning/app.js
npm ci
npx playwright install chromium --only-shell
npm run test:browser
```

Diese Tests verwenden ausschließlich synthetische Beispiele und einen lokalen GitHub-Ersatz. Zusätzlich kann der bestehende 20-Fall-Regressionssatz mit einem getrennten Datenprojekt ausgeführt werden:

```powershell
$env:EDITOR8_DATA_ROOT = '<separater-ontology-checkout>'
python -m unittest discover -s tests/integration -q
$env:NAC_TEST_PYTHON = (Resolve-Path .\.venv\Scripts\python.exe).Path
npm run test:integration:browser
```

Die Integration verändert keine echten GitHub-Daten. Der bisherige CI-Ablauf gehört zum optionalen Veröffentlichungsbetrieb; [Datenintegration in CI](../../docs/editor-integration-ci.md) beschreibt die getrennten Checkouts und die Wiederholung mit vollständigen Editor-/Datencommits. Ein produktiver OAuth-/Schreib-/PR-Durchlauf und die notarielle Fachprüfung sind eigene Abnahmen.

## Lizenz

Code: AGPL-3.0-or-later; Dokumentation: CC-BY-4.0. Siehe [Lizenzzuordnung](../../LICENSES/README.md) und [Herkunft](../../NOTICE). Keine Aktenwerte, privaten Fachmodelle oder Zugangsdaten sind im Softwareprojekt enthalten.

Copyright (c) 2026 funktion8 / ofunk. Based on NaC: Notariat as Code by funktion8 / ofunk ([Originalprojekt](https://github.com/notariat8/NaC)). [Autoren](../../AUTHORS.md), [Markenregeln](../../TRADEMARK.md), [Mitwirken](../../CONTRIBUTING.md), [Verhaltensregeln](../../CODE_OF_CONDUCT.md) und [Sicherheit](../../SECURITY.md) folgen dem NaC-Lizenz- und Projektmodell. Der bisherige Azure-Betrieb wurde unter [www.ontologie8.de](https://www.ontologie8.de) dokumentiert; Domainbetrieb und Anmeldeprüfung beschreibt [HTTPS-Betrieb](../../docs/custom-domain.md).
