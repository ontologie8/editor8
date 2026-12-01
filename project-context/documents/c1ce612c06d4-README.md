# editor8 als SharePoint-Webpart

Stand: 30.10.2026 · Code AGPL-3.0-or-later, Produkthilfe CC-BY-4.0.

<!-- human-editor:start -->
## Human Editor auf SharePoint

VERIFIED am 30.10.2026: Der [Human Editor in SaC8](https://funktion8.sharepoint.com/sites/SaC8/SitePages/Editor8.aspx) läuft als App-Version 0.3.0.0. Die beauftragte Migration ist für den bestätigten SaC8-Modellbestand umgesetzt und im Zielhost geprüft: Modellbaum und Graph, strukturierte Felder, neue Begriffe, tatsächlicher Graph-/Feldvergleich, getrennte Speicherung und Wiederöffnung eigener Entwürfe sowie vorhandenes Handbuch und Training. RDF und JSON müssen zur normalen Pflege nicht als Quelltext eingegeben werden.

42 JavaScript-Modul-/Speicherprüfungen, 64 Python-Tests und 56 Browserprüfungen bestanden. Der echte SaC8-Lauf hat zwei ausdrücklich künstliche, getrennte Vorschläge gespeichert und erneut gelesen; beide Ausgangsdateien blieben bytegleich. Nachweis: Prüfbericht 0.3.0.0 (historical local source: `../artifacts/sharepoint-host-20261030/0.3.0.0/pruefbericht.json`). Die Prüfung verwendet das ausdrücklich zugelassene funktion8-Betreiberkonto und erteilt keine Fachfreigabe.

GitHub-GitOps bleibt ausgeschaltet. Vollständige semantische Modellprüfung und Übernahme folgen dem Verfahren des Modellbestands. TeamsTab wird vom Paket unterstützt; ein editor8-Tab und dessen Teams-Prüfung sind noch nicht eingerichtet. Die Belege zu 0.2.0 bleiben der historische technische Pilot.
<!-- human-editor:end -->


Der Host in `spfx/` bindet die vorhandenen Office-Stile und e8-Markenassets in einen isolierten Arbeitsbereich ein. Verstehen, Bearbeiten und Prüfen bleiben die Arbeitsfolge. Der neue Controller arbeitet eigenständig mit RDF-/JSON-Schemadefinitionen; die bisherigen NaC-/GitHub-Serverabläufe sind ein getrennter Übergangsstand.

## Historischer technischer Pilot 0.2.0

- Festes SaC8-Ziel und Tenantprüfung im SPFx-Kontext; keine eigene Anmeldung im Webpart und keine angeforderten zusätzlichen API-Berechtigungen.
- Paketmanifest mit vertrauenswürdig gebundener Byte-Prüfsumme; Artefaktprüfung nach dem bestehenden schema-Vertrag für kanonisches JSON und normalisierten Text. Die aktuelle Paketfamilie wird gegen die Originalartefakte des benachbarten schema-Projekts getestet.
- RDF/Turtle- und JSON-Syntaxprüfung, Textansicht und Strukturübersicht. Python-Dateien werden nur gelesen; synthetische Referenzdatensätze sind nicht bearbeitbar. Es wird kein Paketcode ausgeführt.
- Änderung mit Grund und tatsächlichem Vorher/Nachher-Vergleich. Speichern öffnet die Vorschau; erst Entwurf speichern erzeugt eine eigene Datei `Modelle/editor8-entwurf-<UUID>.json` mit `overwrite=false`.
- Ausgangsfassung vor dem Speichern erneut prüfen, gespeicherte Bytes erneut lesen. Fachfreigabe, vollständige semantische Modulprüfung und Aktivierung bleiben offen. Das Modellpaket wird nicht überschrieben.
- Menüband, Baum, Hilfe, Drucken und Office-Tastaturbefehle im eigenen Arbeitsbereich. Die Styles verändern keine anderen SharePoint-Webparts. Parser-Lizenztexte sind in der Hilfe enthalten.

Der JSON-Prüfer verweigert Zahlen außerhalb des sicheren Ganzzahlbereichs statt eine möglicherweise abweichende Python-Kanonisierung zu behaupten. Der vollständige schema-Modulprüfer bleibt für semantische Paket-/Modul- und Profilprüfungen maßgeblich. Syntax und Hashbindung sind keine Fachfreigabe.

## Human-Editor-Build 0.3.0

```powershell
python scripts/build_learning.py
python scripts/build_learning.py --check
npm run test:human
npm run test:human:browser
pwsh -NoProfile -File scripts/Build-SharePointEditor.ps1 -SkipInstall -ArtifactDirectory artifacts/sharepoint-host-20261030/0.3.0.0
python scripts/Inspect-HumanEditorPackage.py
```

Nach ausdrücklich beauftragter Veröffentlichung verwendet `Upgrade-SaC8HumanEditor.mjs` nur das bestehende SaC8-Produkt und prüft Operator, Site-ID, bisherige Paketbytes, neue Version, Uploadbytes und installierten Webpart. `Test-SaC8HumanEditorLive.mjs` prüft den Human-Editor-Ablauf mit zwei künstlichen Entwürfen. Ein erfolgter Schreibversuch sperrt eine blinde Wiederholung. Die alten Bereitstellungswerkzeuge und Belege bleiben dem ursprünglichen technischen Pilot zugeordnet.

## Ursprünglicher lokaler Build

SPFx 1.24.0, Heft 1.3.2 und TypeScript 5.8.3 sind festgelegt. Die geprüfte Node-24-Laufzeit und vorhandenes npm werden verwendet. Die Abhängigkeiten liegen im temporären Benutzer-Buildordner; projektbezogene Junctions binden sie ein. Es gibt keine globale Installation und kein Git-Erfordernis.

```powershell
pwsh -NoProfile -File scripts/Build-SharePointEditor.ps1
```

Der Build prüft die Vollständigkeit des Lockfiles, erzeugt die gemeinsamen Assets und baut ein Paket mit eingebetteten Client-Assets. Ziel ist `artifacts/sharepoint-host-20261030/editor8-sharepoint.sppkg`. Der aktuelle Build- und Testnachweis gehört in den Prüfbericht dieses Ordners. Ein vorhandenes Paket allein beweist noch keine Installation.

```powershell
npm run test:sharepoint
npm run test:sharepoint:browser
```

Die Browserprüfung verwendet einen rein synthetischen SharePoint-Transport. Sie meldet keine produktive Speicherung oder Tenantfreigabe. Der Originaldatensatz des benachbarten schema-Projekts wird ausschließlich gelesen.

## Bereitstellung und Benutzerkontext

VERIFIED am 30.10.2026: [editor8 · Schemamodelle](https://funktion8.sharepoint.com/sites/SaC8/SitePages/Editor8.aspx) ist als eigene SharePoint-Anwendungsseite veröffentlicht. Damals installierte App-Version: `0.2.0.0`; Seitenversion: `1.0`. Der tatsächliche Browserlauf prüfte RDF-/JSON-Ansicht, Vorschau, Syntaxfehlersperre, genau einen künstlichen Entwurf mit Rücklesen und alle 50 entfernten Artefakthashes. Der Ausgangsinhalt blieb bytegleich.

Ziel ist `https://funktion8.sharepoint.com/sites/SaC8`, Mandant `870c862b-56f7-4c9b-b0d9-f1f7d32c835c`, Betreiberanmeldung `ofunk@funktion8.de`. Die ausdrücklich freigegebene eigene Edge-Sitzung bestätigt den tatsächlichen Benutzer sowie Websitesammlungsadministratorrechte in SaC8 und im bestehenden Tenant-App-Katalog. Die bereits vorhandenen Rechte reichten aus. Der SaC8-Site-App-Katalog wurde aktiviert; das Paket wurde ausschließlich dort aufgenommen, bereitgestellt und installiert. Zusätzliche Verzeichnisrollen oder API-Berechtigungen wurden nicht vergeben.

`scripts/Open-SaC8DeploymentSession.mjs --open` öffnet nach ausdrücklich autorisiertem Anmeldeauftrag das eigene Edge-Profil außerhalb des Projekts. Ohne `--open` startet es keine Anmeldung. Es kopiert keine normalen Browserprofile, Cookies oder Tokens. Die weiteren Skripte verwenden ausschließlich diese bestätigte Sitzung; Bereitstellungswerkzeuge benötigen einen passenden Veröffentlichungsauftrag und sind keine lokalen Testbefehle.

| Werkzeug | Wirkung im freigegebenen Ziel |
| --- | --- |
| `scripts/Deploy-SaC8Editor.mjs inspect` | Benutzer, Site-ID, Katalogrechte und entfernte Manifestbytes lesen. |
| `scripts/Deploy-SaC8Editor.mjs enable-catalog` | Bei bestätigtem Bedarf ausschließlich den SaC8-Site-App-Katalog aktivieren. |
| `scripts/Deploy-SaC8Editor.mjs deploy` | Geprüftes Paket mit `overwrite=false` hochladen, Uploadbytes prüfen, bereitstellen und installieren. Keine automatische Ersetzung vorhandener Apps. |
| `scripts/Publish-SaC8EditorPage.mjs` | Eigene Editor8-Seite anlegen und veröffentlichen. Eine bestehende Seite benötigt den passenden eigenen Bereitstellungsbeleg. |
| `scripts/Test-SaC8EditorLive.mjs` | Tatsächlicher UI-/Schreibtest mit genau einem künstlichen Entwurf. Ein vorhandener Schreibversuch im Beleg sperrt einen blinden Wiederholungslauf. |
| `scripts/Inspect-SaC8EditorLive.mjs` | Alle 50 entfernten Artefakte und JSON-/Fehlersperre ohne weitere Speicherung prüfen. |

Die konkreten Belege liegen unter `artifacts/sharepoint-host-20261030/`; Screenshots unter `artifacts/browser/sharepoint-host/`. Der künstliche Entwurf `editor8-entwurf-371d3b6b-fe84-44f7-9626-6462a031b708.json` bleibt als gekennzeichneter Prüfnachweis in Modelle. Die Inhaltsantwort hatte keinen ETag-Header; dieser Live-Lauf belegt Bytegleichheit vor/nach dem Speichern, keinen produktiven ETag-Konflikt. Die Browsermeldungen `undefined` ohne Stack/Quelle sind im Prüfbericht festgehalten; sie verhinderten die Funktionsprüfungen nicht.

Der installierte Katalogeintrag bestätigt `SupportsTeamsTabs=true`; das Manifest enthält SharePointWebPart, SharePointFullPage und TeamsTab. Ein editor8-Teams-Tab wurde noch nicht angelegt oder im Teams-Host geprüft. Vollständige semantische Modell-/Modulprüfung, Wiederherstellung und Fachabnahme bleiben eigene Abnahmen. Der frühere Azure-/GitHub-Betrieb bleibt als Übergangsstand bestehen.

[Führender Migrationsplan](b5c341272f49-sharepoint-migration.md) · [Microsoft: Site-App-Katalog](https://learn.microsoft.com/en-us/sharepoint/dev/general-development/site-collection-app-catalog) · [Microsoft: SPFx-Kompatibilität](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/compatibility)
