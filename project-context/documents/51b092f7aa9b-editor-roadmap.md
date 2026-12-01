<!-- Generated from rdf/knowledge.ttl; edit RDF, not this file. -->
# Roadmap für editor8

<!-- human-editor:start -->
## Human Editor auf SharePoint

VERIFIED am 30.10.2026: Der [Human Editor in SaC8](https://funktion8.sharepoint.com/sites/SaC8/SitePages/Editor8.aspx) läuft als App-Version 0.3.0.0. Die beauftragte Migration ist für den bestätigten SaC8-Modellbestand umgesetzt und im Zielhost geprüft: Modellbaum und Graph, strukturierte Felder, neue Begriffe, tatsächlicher Graph-/Feldvergleich, getrennte Speicherung und Wiederöffnung eigener Entwürfe sowie vorhandenes Handbuch und Training. RDF und JSON müssen zur normalen Pflege nicht als Quelltext eingegeben werden.

42 JavaScript-Modul-/Speicherprüfungen, 64 Python-Tests und 56 Browserprüfungen bestanden. Der echte SaC8-Lauf hat zwei ausdrücklich künstliche, getrennte Vorschläge gespeichert und erneut gelesen; beide Ausgangsdateien blieben bytegleich. Nachweis: Prüfbericht 0.3.0.0 (historical local source: `../artifacts/sharepoint-host-20261030/0.3.0.0/pruefbericht.json`). Die Prüfung verwendet das ausdrücklich zugelassene funktion8-Betreiberkonto und erteilt keine Fachfreigabe.

GitHub-GitOps bleibt ausgeschaltet. Vollständige semantische Modellprüfung und Übernahme folgen dem Verfahren des Modellbestands. TeamsTab wird vom Paket unterstützt; ein editor8-Tab und dessen Teams-Prüfung sind noch nicht eingerichtet. Die Belege zu 0.2.0 bleiben der historische technische Pilot.
<!-- human-editor:end -->

**Scopewechsel vom 30.10.2026:** SharePoint Online/SPFx ist das Hostingziel, SaC8 der erste bestätigte Arbeitsraum; Teams erhält später denselben Editor als Tab. GitHub-GitOps, Daten-PRs und Azure-Auslieferung gehören zum bisherigen Übergangsstand. Sie sind keine Ziele oder Pflichtabnahmen der neuen Roadmap. Fachmodelle, Schemadefinitionen und Prüfungen bleiben getrennt von Aktenwerten. Die älteren Abschnitte unten dokumentieren die Herkunft.

## Aktuelle Reihenfolge

1. Bestätigten funktion8-Kontext, SaC8-Site und Bibliotheken binden; bisherige Anmelde-/Betriebsannahmen ausdrücklich ablösen. Live-Zielprüfung, gebundenes Manifest und alle 50 entfernten Artefakte sind geprüft.
2. SaC8-Paket lesen und Schemaanschluss verifizieren. Erster unabhängiger Lesekern vorhanden; vollständige Vertrags-/Hashprüfung bleibt beim schema-Modulprüfer.
3. SPFx-Host 0.2.0 und vorhandene Office-Stile sind implementiert; lokale Paketierung und tatsächliche Prüfungen im Host-Prüfbericht binden. SharePoint-Sitzung, Site-/Katalogadministrator und bestehende Rechte sind bestätigt; der SaC8-Site-App-Katalog ist aktiviert.
4. Getrennter Entwurf mit tatsächlichem Vorher/Nachher-Vergleich, Bytebindung, ETag-Vergleich und Inhaltsnachprüfung ist implementiert. Ein echter Browserlauf hat Vorschau, künstlichen Entwurf und Inhaltsrücklesen bestätigt. Der vollständige semantische Modulvertrag bleibt offen. Keine automatische Fachfreigabe.
5. SharePoint-Installation 0.2.0.0, veröffentlichte App-Seite und Browserweg sind nachgewiesen; Teams-Tab mit demselben Datenziel bleibt der nächste begrenzte Schritt. Fachabnahme und belastbarer Freigabeprozess bleiben eigenständig.

[Umsetzung und Grenzen](b5c341272f49-sharepoint-migration.md).

**Schema und Bearbeitungshilfen, 13.10.2026:** Der bestätigte Umfang ist die Pflege von Schemadefinitionen und Fachmodellen; Datensätze bleiben in den nutzenden Anwendungen. Das führende Projekt `ontologie8/schema` verwendet JSON Schema 2020-12. Das aktuelle Paket ergänzt den bestehenden NaC-Adapter um Feld-, Typ- und Beziehungshinweise sowie eine deutsche Verbindungsvorschau. Der JSON-/Paketadapter und die geführte Pflege von Schemadefinitionen sind noch offen. [Eigenständige Funktionen und schema-Anschluss](../../docs/development/eigenstaendige-funktionen.md) nennt den geprüften Quellstand, die Akzeptanzbedingungen und Folgepakete. Diese Umsetzungserklärung ersetzt keinen Azure-Auslieferungsnachweis.

**IAM-Aktualisierung, 07.10.2026:** Der beauftragte Entra/GitHub-Weg ist implementiert und synthetisch prüfbar. Benutzer und Bestandsrollen liegen im neuen Betriebsmodus außerhalb des Images. Einrichtung der Cloudrichtlinien, bestätigte Gastadressen, produktive Aktivierung und reale Anmeldung sind noch offen; [IAM-Implementierung](../../docs/iam-implementation.md) führt den konkreten Umfang und die Abnahme. Die folgenden älteren Planungsabsätze bleiben als Herkunft erhalten.

Stand: 06.10.2026. editor8 pflegt Software, Oberfläche, Anmeldung, Datenadapter und Betrieb. Fachmodelle liegen im ausdrücklich gewählten Datenrepository. Die 20 kanonischen Vorgangsarten gehören zu `notariat8/ontology`; der Editor übernimmt die Fallanzahl aus dem jeweiligen Katalog.

Herkunft: Die ursprüngliche Planung wurde aus dem ontology-Editorzweig übernommen. Historische Nachweise dieses Zweigs sind keine Deploymentbestätigung für editor8. Der heutige Stand und verbleibende Abnahmen sind hier getrennt aufgeführt.

## Nachgewiesener Stand

Die Office-Oberfläche wurde mit [editor8 PR #4](https://github.com/ontologie8/editor8/pull/4) ausgeliefert. Der Softwarecommit `eceae59c0b62a258a5b496e88a9e17eff56a1122` wurde auf Azure als aktive gesunde Revision geprüft; Release-Kennung und ausgelieferte HTML-, CSS- und JavaScript-Dateien stimmten überein. Das ist der belegte Ausgangsstand dieser Aktualisierung. Die laufende Kennung steht unter `/api/release`; spätere Builds benötigen einen eigenen Nachweis.

Umgesetzt sind Verstehen → Bearbeiten → Prüfen, äußere Bereichsnavigation, innerer Datenbaum, Graph mit rechter Detail-/Bearbeitungsfläche, einklappbares Office-Menüband, deutsche Standardbefehle, allgemeine und kontextbezogene Hilfe, Drucken, Repository-Auswahl und Release-Anzeige. [DESIGN.md](../../DESIGN.md) ist die verbindliche UI-Vorgabe.

Die Software-CI prüft Python, JavaScript, synthetische Browserwege und den Container. OAuth-Prüfungen verwenden künstliche Codes und Provider-Antworten; sie prüfen Browserbindung, Wiederverwendung, Fehlerdiagnose und die Sitzungserstellung. Die Datenintegration umfasst 48 Python- und fünf Browserprüfungen gegen den getrennten Notardatensatz. Der regelmäßige Workflow liegt ausschließlich im separaten Datenrepository; genaue Revisionspaare und Wiederholung beschreibt [Datenintegration in CI](../../docs/editor-integration-ci.md).

Der [Trainingsbereich](../../training/README.md) enthält sechs Lektionen mit 18 Browserfolien, Lernfragen und einer rein künstlichen Speicherübung. Das [Produkthandbuch](../../docs/product/README.md) beschreibt neun Themen von Einstieg bis Fehlerbehandlung. JSON-Quellen erzeugen Browser- und Markdownfassung gemeinsam; CI prüft ihren Gleichstand. Training und Handbuch gehören zur Pflege jedes geänderten Produktablaufs. Die produktive Zwei-Personen-Abnahme bleibt offen.

GitHub bleibt die versionierte Datenquelle. Turtle ist Pflegequelle, Mermaid wird daraus erzeugt. Die App speichert keine realen Aktenwerte. NaC bleibt Quelle der Prozessabläufe. Technische Prüfung und notarielle Fachfreigabe sind getrennte Nachweise.

## Reihenfolge und offene Abnahmen

| Paket | Bereits umgesetzt | Verbleibende Arbeit |
| --- | --- | --- |
| **P0 – Produktweg absichern** | Wiederholbare Software-/Browser-CI, getrennte Datenintegration, Azure-Auslieferung mit Release- und Assetprüfung | Echte angemeldete fachlich sinnvolle Änderung über Azure bis zum Daten-PR; Zwei-Personen-Abnahme auf Nutzerwunsch bis zur Nachfrage am 01.12.2026 zurückgestellt |
| **P0 – Benutzerverwaltung entkoppeln** | GitHub-Anmeldung und Datenrechte, getrennte fachliche Rollen; externe App-Autorisierung ermöglicht | Statische Nutzer- und Rollenlisten aus Azure beziehungsweise dem Image ablösen. Benutzerverwaltung ohne Build oder Container-Revision; Anbieterentscheidung und Migration gemäß [IAM-Zielbild](../../docs/iam-zielbild.md) |
| **P0 – Betreiber und Dateninstallation trennen** | Bestehende App nach `ontologie8` übertragen; Name, Homepage, unveränderte Identität und fortbestehende Installation in `notariat8` geprüft; Betriebshelfer korrigiert; Nutzer-Screenshot belegt den geöffneten Editor als `ofunk` mit geladenen Notar-Fachmodellen nach der Übertragung | Genaue Installationsauswahl zusätzlich prüfen; aktuelle Nachweise unter [App-Eigentum und Dateninstallation](../../docs/github-app-ownership.md) |
| **P1 – Bedienqualität und Wartbarkeit** | Office-Struktur, kompakte Desktopmaße, fachliche Hilfe, Hover-/Fokushinweise und Kontextmenüs; eigene Interaktions- und Wiederaufnahmeschicht; offene Modelleingaben und Begründungen nach Neuladen oder erneuter Anmeldung prüfen und wieder aufnehmen | Übrige `app.js` in klare Zustände und Ansichten ordnen; weitere Fehler und leere Ansichten prüfen; abschließende Bedienabnahme |
| **P2 – Änderungsfolgen sichtbar machen** | Text und grafischer Vorher/Nachher-Vergleich aus tatsächlichen RDF-Differenzen für Fallmodelle und gemeinsame Begriffe, einschließlich direktem Umfeld und Prüfkorb | Darstellung großer Änderungsumfänge und fachliche Verständlichkeit gemeinsam abnehmen; technische Verwendung bleibt von tatsächlicher Aktennutzung getrennt |
| **P3 – Rückfragen am Gegenstand** | Prüfkorb, begründete Änderungswünsche und commitgebundene Freigabe | Direkt zum betroffenen Baustein oder zur Beziehung springen; Rückfragen mit stabilen Kennungen und geprüftem Stand verbinden |
| **P4 – Geführte deutsche Formulierungen** | Strukturierte Felder, Erläuterungen aus dem ausgewählten Vokabular und deutsche Verbindungsvorschau mit Duplikaterkennung | Fachlich freigegebene Anzeigenamen; Anschluss an veröffentlichte schema-Definitionen |
| **P5 – SHACL pflegen** | Als spätere Prüfschicht geplant | Regelkatalog und Shapes-Vertrag entscheiden; Regeln im Datenrepository versionieren und Befunde im Editor erklären |

### P0: echter Schreib- und Prüfweg

Der Live-Nachweis braucht eine konkrete, fachlich sinnvolle Korrektur. Eine Person meldet sich an, erstellt einen Entwurf, bearbeitet und bestätigt den Vergleich, speichert und reicht einen tatsächlichen PR im Datenrepository ein. Der Nachweis nennt Datenbasis, erwartete und tatsächliche Dateien, Commit und PR. Erfundenen Testinhalt nicht nach Daten-`main` übernehmen.

`hheise-ch` und `jjwarzecha` sind im Datenziel als notarielle Reviewer eingetragen. Die reale Prüfung einer Änderung einer anderen Person, die Freigabe auf dem aktuellen Commit und der anschließende manuelle Merge-Weg bleiben nachzuweisen. Die Registrierung ist keine bereits durchgeführte Abnahme. [Issue #7](https://github.com/notariat8/ontology/issues/7) bleibt eine optionale technische Erzwingung des Freigabeschritts.

**Nutzerentscheidung vom 06.10.2026:** Aktuell arbeitet nur der Nutzer selbst mit. Die reale Zwei-Personen-Abnahme ist deshalb zurückgestellt und blockiert die beauftragte Softwareentwicklung nicht. Am 01.12.2026 wird einmal nach einer zweiten tatsächlichen Person gefragt. Zwei Konten derselben Person ersetzen diese Abnahme nicht; fachliche Freigaberegeln bleiben bestehen.

### P1: Zustände und Bedienung

Der Speicherablauf hat einen eigenen Zustand für Vorschau und laufende Anfrage. Wiederholtes Speichern erzeugt keine parallelen Anfragen; bestätigt wird die zuvor geprüfte Fassung. Fehler bleiben im Vorschaufenster sichtbar, offene Eingaben erhalten. Abmelden fragt vor dem Verwerfen. Langsame Fallantworten dürfen eine spätere Auswahl oder neue Eingaben nicht ersetzen. Synthetische Browserprüfungen decken diese Verzögerungs-, Fehler- und Abbruchwege ab. Die vollständige Aufteilung von `app.js` und die abschließende Bedienabnahme bleiben offen.

Alle Vorgangsarten des angegebenen Datenkatalogs müssen funktional gleich bleiben. Tastatur-/Fokusprüfungen und sichtbare Zustände für Lesen, ungespeicherte Änderung, Entwurf, Einreichen und Fehler ergänzen. Primär ist die bildschirmfüllende Desktop-App bei 27–34 Zoll und 2K–4K; Windows-Skalierung und reduzierte Browserhöhe sind zu berücksichtigen. Mobil ist sekundär. Dieser Umbau verändert keine Fachmodelle.

### P2: Graphvergleich

Umgesetzt ist der Vergleich tatsächlicher RDF-Differenzen zwischen gespeicherter und vorgeschlagener Fassung. Fallmodelle und gemeinsame Begriffe zeigen hinzugefügte, entfernte und geänderte Bausteine sowie hinzugefügte oder entfernte Beziehungen mit dem direkten Umfeld. Beide Ansichten verwenden gleiche Positionen und stabile Kennungen. Wörter, Farben und Feldvergleich erklären dieselbe Änderung wie die Textvorschau. Der Prüfkorb nutzt denselben Vergleich. Tests führen die Darstellung auf tatsächliche RDF-Tripel zurück; daraus folgt keine unbelegte fachliche Wirkung oder Aktennutzung.

### P3: Rückfragen und Bezug zum geprüften Stand

Aus dem Prüfkorb zum betroffenen Gegenstand springen. Rückfragen mit stabiler Kennung und Commit an GitHub binden, ohne zweite Kommentardatenbank. Nach späteren Commits muss erkennbar bleiben, welcher Stand gemeint war. App-Rechte und das Verhalten bei neuen Commits prüfen; den Live-Weg mit zwei tatsächlichen Personen nachweisen.

### P4: kontrollierte deutsche Eingabe

Eine Beziehung als deutschen Satz aus vorhandenen Bausteinen und zulässigen Typen bilden. Vor dem Speichern Richtung, Beziehungstyp und genaue Änderung zeigen. Jede Formulierung entspricht genau einer zulässigen RDF-Änderung. Freie Sprache oder KI-Ausgaben schreiben keine ungeprüften Fachmodelle. [Issue #8](https://github.com/notariat8/ontology/issues/8) zu fachlichen Anzeigenamen ist offen und gehört ins Datenprojekt.

### P5: versionierte SHACL-Regeln

Zuerst Strukturregeln und getrennt davon fachliche Regeln festlegen. Shapes im Datenrepository versionieren, gegen dessen Fallmodule ausführen und verständliche Befunde im Editor anzeigen. Kommandozeile und CI müssen gleiche Ergebnisse liefern; jede Regel braucht einen Test und eine Erklärung. Fachregeln benötigen notarielle Prüfung. Ein Shape-Editor folgt erst auf einen geprüften Shapes-Vertrag.

## Historisches nächstes Arbeitspaket (06.–13.10.2026)

Zuerst die Benutzerverwaltung gemäß [IAM-Zielbild](../../docs/iam-zielbild.md) entkoppeln: neue Nutzer und fachliche Rollen ohne Softwareauslieferung oder Container-Revision verwalten. Die vier getrennten Freigabeebenen und Entra-Gruppen für die App-Zulassung sind bestätigt; die externe Anmeldeerfahrung und ihre Implementierung bleiben offen. `notariat8/ontology` ist seit 07.10.2026 öffentlich. Die Hauptzweig-Sperre wird auf Nutzerwunsch erst am 09.10.2026 wieder geprüft; heute keine Schutzregeln oder Tarife ändern. Der [Nutzungsbericht](../../docs/usage-report.md) ist ein eigener Betriebsauftrag; Berichtserstellung und tatsächlicher Mailversand sind getrennt nachzuweisen. Unabhängige P1-Arbeit weiterführen: übrige Ansichten und Fehlerzustände ordnen, große Änderungsvergleiche und die fachliche Bedienung abnehmen. Den echten Schreib-/PR-Weg mit einer sinnvollen Korrektur separat nachweisen; die zurückgestellte Zwei-Personen-Abnahme nicht als Softwareblocker behandeln. Danach P3 mit Rückfragen am Gegenstand konkretisieren. Die [Literatureinordnung](../../docs/research/2026-10-06-editor-scope-semantic-books.md) begrenzt den Produktumfang auf fachliche Modellpflege. Historische Token-Schätzungen sind keine aktuelle Restaufwandsschätzung.

Vor umfangreichen Investitionen in P2–P5 bleibt ein begrenzter Interoperabilitätstest mit Protégé/WebProtégé und gegebenenfalls Fluent Editor sinnvoll: Import, kleine Änderung, Export und Vergleich von RDF-Tripeln, Kennungen, Quellen und Dateigrenzen. Eine Fremdinstallation darf P0/P1 nicht aufhalten. Ein allgemeiner OWL-Reasoner, freie OWL-Axiome und eine zweite dauerhafte Ontologiedatenbank sind ohne belegten Bedarf nicht vorgesehen.
