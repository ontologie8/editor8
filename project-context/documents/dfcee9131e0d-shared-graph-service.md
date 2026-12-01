# Gemeinsamer Graphdienst für Editor und Codex

Stand: 03.11.2026. Auftrag: gemeinsame Graphanbindung einschließlich Rückgabe, Freigabe und nachvollziehbarer konkurrierender Änderungen. Code: AGPL-3.0-or-later.

Der gemeinsame Entwicklungs- und Releaseablauf wird ausschließlich im [führenden SDLC-Vertrag von ontologie8/schema](C:/of/srv/github/ofunk/ontologie8/schema/docs/de/architektur/gemeinsamer-sdlc.md) gepflegt. Dessen Change-/Manifestdatensatz unterscheidet vorbereitete Komponenten von veröffentlichter, scan-verifizierter, aktivierter und gemeinsam abgenommener Lieferung. Dieses Dokument bleibt der komponentenspezifische Betriebs- und Nachweisstand.

## Entscheidung vor Code

Der vorhandene HTTP-Autorendienst bleibt die gemeinsame fachliche Schreibstelle. Ein zusätzlicher MCP-Adapter verwendet exakt diese API. Die bestehende Oxigraph-Instanz wird ausschließlich über HTTP angesprochen. Ihre Datenbankdateien und die aktiven pc-setup-Regelgraphen werden nicht direkt geöffnet oder verändert.

Oxigraph erhält getrennte, eindeutig dem Editor zugeordnete Namensräume je Arbeitsraum. Dort liegen unveränderliche Revisionsdaten, native RDF-Graphen und der atomar fortgeschriebene Arbeitsraumkopf. Die bisherige SQLite-Arbeitsdatenbank wird zur wiederherstellbaren lokalen Projektion. Paketprüfung, dokumentierte Owner-Freigabe, Lifecycle und Konfliktbehandlung bleiben erhalten. Lokale Dateizugriffsfreigaben und kurzlebige Vorschaupläne bleiben gerätegebunden; Endpunktzugänge bleiben im getrennten geschützten Setup.

Die Projektion umfasst die vorhandenen Anwendungsdatensätze einschließlich exakter RDF-Terme und Lexikalwerte. Neben nativen RDF-Datasets werden ihre Repräsentations- und Workflowmetadaten für eine verlustfreie Rekonstruktion erhalten. Veröffentlichte Revisionsdaten sind unveränderlich. Änderungen werden vor Veröffentlichung in eigenen Graphen bereitgestellt; ein bedingter SPARQL-Update veröffentlicht nur bei unverändertem Ausgangskopf. Eine verlorene Antwort wird durch Rücklesen der konkreten Commitkennung geklärt. Nach einem lokalen Projektionsfehler wird aus Oxigraph rekonstruiert. Bei Ausfall des gebundenen Graphspeichers gibt es keinen stillen Wechsel auf SQLite.

Alternativen: Ein direkter zweiter Store-Prozess am Datenverzeichnis scheidet aus. Ein bloßer periodischer Export erzeugt zwei voneinander abweichende Schreibstände. Das vollständige Neuschreiben aller Formular-, Paket- und Freigabefunktionen gegen SPARQL würde die bereits geprüften Fachabläufe unnötig ersetzen. Gewählt wird deshalb eine gemeinsame Commitgrenze mit wiederherstellbarer SQL-Projektion und nativen RDF-Revisionen.

## Quellenhoheit und pc-setup

Die aktive pc-setup-Autorität bleibt an ihren vorhandenen Freigabe- und Aktivierungsbeleg gebunden. Der Editor bekommt einen ausdrücklich konfigurierten Rückgabeweg in den Entwicklungsbereich. Rückgabe prüft Modell-/Paketbindung, vollständigen RDF-Vergleich, unveränderte Ausgangsdatei und die pc-setup-Validierung. Aktive Dateien werden nicht als Bearbeitungsziel angeboten. Aktivierung verwendet ausschließlich den bestehenden Release-Controller und einen dort bereits genehmigten Commit; die Graphanbindung umgeht keine GitLab-main-Freigabe. Eine neue fachliche Freigabe wird nicht aus einem Techniktest abgeleitet.

## Abnahmekriterien

- GG-01: Bestehende Arbeitsräume lassen sich mit konsistenter Sicherung und Vergleich an die laufende Oxigraph-Instanz binden. Modelle, Revisionen, Pakete und RDF-Nachweise bleiben gleich.
- GG-02: Speichern veröffentlicht einen atomaren Graphstand. Eine veraltete Ausgangsfassung wird als Konflikt zurückgewiesen. Nicht veröffentlichte Vorbereitungsgraphen werden nie als aktueller Stand ausgegeben.
- GG-03: Eine neue lokale Projektion lässt sich aus dem Graphdienst rekonstruieren. Ausfall und unklarer Schreibausgang werden ausdrücklich gemeldet; keine verdeckte Offline-Fortschreibung.
- GG-04: Editor und MCP lesen dieselbe Modellrevision und dieselben Hashes. MCP-Schreiben benutzt dieselbe Prüfung und Revisionssperre. Geschützte Lifecycle-Daten und Rollen lassen sich dabei nicht umgehen.
- GG-05: Ein unabhängiger Prüf-/Übernahmeablauf wird anschließend über MCP als übernommene unveränderliche Paketfassung gelesen. Eigene Beiträge können nicht selbst freigegeben werden.
- GG-06: Der konfigurierte Rückgabeweg prüft Ausgangshash, Modellbindung, Zielbereich und Syntax/Schema. Ein inzwischen geändertes Ziel wird nicht überschrieben. Rückgabe und aktive Veröffentlichung sind unterschiedliche, sichtbare Zustände.
- GG-07: pc-setup-Aktivierung verwendet den vorhandenen genehmigten Releasepfad, liest danach die aktive MCP-Fassung zurück und bewahrt den genauen Versionsbezug. Ein unfreigegebener Stand wird abgewiesen.
- GG-08: Datenhaltung, Verbindung, Rückgabe, Fehler und aktueller Speicherstand sind im Editor bedienbar und dokumentiert. Technische Endpunktverwaltung bleibt außerhalb von Bronze.
- GG-09: Synthetische Tests prüfen konkurrierende Clients, Backend-Ausfall, Projektionswiederaufbau, Rollen, RDF-/Blank-Node-Erhaltung und Editor→Freigabe→MCP. Die bestehende pc-setup-Datenkopie wird getrennt und ohne unfreigegebene Regelaktivierung angebunden.

## Plan und Review

1. Graphspeicher und Projektion mit atomarem Kopf und Wiederherstellung implementieren.
2. Bestehenden Autorendienst anbinden, Status/Migration und Revisionsbelege ergänzen.
3. MCP-Zugang über dieselbe API ergänzen; vorhandenes SDK ohne neue Installation verwenden.
4. Rückgabe und vorhandenen pc-setup-Releasepfad verbinden, Zustände und Konflikte sichtbar machen.
5. Handbuch und Training pflegen, synthetisch und an getrennten tatsächlichen Arbeitsdaten prüfen, dann lokal laden.

Interner Designreview: Maßgeblich ist ein veröffentlichter Oxigraph-Kopf. SQL-Projektion und vorbereitete Graphen dürfen keine zweite Freigabequelle werden. Paketautoren und Prüferrollen bleiben serverseitig geprüft. Die bestehende Regelinstanz darf weder durch fremde Graphnamen noch durch einen eigenen Datenbankprozess beeinträchtigt werden. Eine technische Migration ändert keine Fachfreigabe. Die Live-Regelauswahl bleibt über den bestehenden MCP-Regeldienst erreichbar.

Referenzen: [Oxigraph HTTP API](https://github.com/oxigraph/oxigraph/blob/main/cli/README.md#usage), [Store und Transaktionen](https://docs.rs/oxigraph/latest/oxigraph/store/struct.Store.html), [MCP-Architektur](https://modelcontextprotocol.io/docs/learn/architecture), jeweils am 03.11.2026 geprüft.

## Umsetzung und Betrieb

`workbench_graph.py` veröffentlicht eigene unveränderliche Graphfassungen auf dem vorhandenen HTTP-Server. Der Arbeitsraumkopf wird mit bedingtem SPARQL-Update fortgeschrieben. Metadaten und native RDF-Revisionen werden in begrenzten Vorbereitungspaketen übertragen; ohne veröffentlichten Kopf sind sie kein aktueller Stand. Der veröffentlichte Kopf enthält die Gesamtprüfsumme der Projektionsdatensätze. Eine vorhandene lokale Projektion wird nur bei passender Fassung und Prüfsumme weiterverwendet; sonst wird sie rekonstruiert. Pro lokalem Projektionsordner darf nur ein Autorendienst laufen.

Oxigraph normalisiert die Schreibweise bestimmter typisierter Literale, beispielsweise `"01"^^xsd:integer`. Deshalb bleiben die exakten ursprünglichen Terme zusätzlich als Repräsentationsmetadaten erhalten. Editor, Export und Wiederaufbau verwenden die exakte gespeicherte Darstellung; native SPARQL-Ergebnisse können die semantisch normalisierte Schreibweise zeigen. Anonyme Strukturen der internen Auditprojektion erhalten dokumentierte, arbeitsraumgebundene Ersatz-IRIs und den ursprünglichen Blank-Node-Bezug. Die eigentlichen Modellrevisionen erhalten eigene Blank-Node-Geltungsbereiche.

`authoring.sqlite3` ist nach der ausdrücklichen Bindung eine lokale Projektion der gemeinsamen Anwendungsdaten. Kurzlebige Vorschaupläne und lokale Dateizugriffsfreigaben sind nicht Teil der gemeinsam übertragbaren Schreibrechte. `editor-setup.sqlite3`, API-Schlüssel und Kontorichtlinie werden nicht in den Graphspeicher kopiert. Bei Ausfall bleibt die technische Setup-Oberfläche erreichbar; fachliche Lese- und Schreibversuche verwenden keinen lokalen Ersatzbestand.

Datei → Editor-Setup → Datenhaltung → Graphspeicher anbinden prüft Verbindung und Bestand, zeigt die Anzahl der Modelle, Fassungen und Pakete und erstellt vor der Übernahme eine konsistente SQLite-Sicherung im Arbeitsdatenordner. Eine vorhandene Grapharbeitsraumkennung darf nur mit einer leeren lokalen Projektion verbunden werden. Die Datei `graph-binding.json` im Arbeitsdatenordner enthält ausschließlich die technische Verbindung und Arbeitsraumkennung. Eine Wiederherstellung aus einer Arbeitsraumsicherung bindet nicht stillschweigend den ursprünglichen Graphspeicher und aktiviert keine fremden lokalen Dateirechte.

`mcp/graphs.mjs` verwendet das vorhandene MCP-SDK über einen ausdrücklich konfigurierten `sdkRoot`; es installiert nichts. Seine Konfiguration liegt außerhalb des Softwareprojekts und ordnet lesbare Arbeitsraumnamen den vorhandenen lokalen Autorendiensten zu. Es gibt keine allgemeinen Shell-, SQL- oder SPARQL-Update-Werkzeuge. Lesen, Feldänderung, vollständiger Fachgraphaustausch, Paketvorlage, übernommene Paketfassung, Rückgabe und Aktivierungsstatus laufen durch dieselben HTTP-Routen wie der Editor. Die normale lokale Autorenkennung wird nicht als persönlich angemeldeter unabhängiger Prüfer ausgegeben. Ein rollenpflichtiger Dienst benötigt ausdrücklich konfigurierte Anmeldereferenzen; der Adapter legt keine Konten an und wertet keine unbenannten Zugangsdaten aus.

`graph-service.json` im getrennten Setup-Ordner enthält vom Betreiber eingerichtete Rückgabeziele. Der Browser kann keine beliebigen Dateipfade oder ausführbaren Module als Ziel vorgeben. Für pc-setup ist ausschließlich `rdf/knowledge.ttl` im bestehenden Entwicklungs-Worktree vorgesehen. Quelle und Editorbestand müssen beim Verbinden denselben Fachinhalt haben. Rückgabe ist ausschließlich an eine unabhängig geprüfte, übernommene Paketfassung mit passender Modellbindung möglich. Vergleich, Ausgangshash, Vorschauablauf, Zielbereich, Paketbindung und Prüferbezug werden erneut geprüft. Die Vorher-/Nachherdatei und der Vorgang bleiben im Arbeitsdatenordner erhalten. Ein aktiver Betriebscheckout ist kein Bearbeitungsziel.

Bei dateiführenden Quellen müssen alle schreibenden Clients den gemeinsamen Rückgabe-/Vergleichsweg verwenden. Die Rückgabe verwendet eine kooperative Zielsperre und atomare Dateiersetzung mit erneuter Hashprüfung. Ein beliebiger anderer Prozess, der die Datei außerhalb dieses Dienstes überschreibt oder umbenennt, besitzt keine gemeinsame Datenbanktransaktion; solche externen Dateischreiber müssen über den Quellvergleich integriert werden. Die Grapharbeitsräume selbst verwenden dagegen die atomare Oxigraph-Versionssperre.

Die pc-setup-Brücke validiert den Kandidaten mit der vorhandenen Authority und erzeugt die abgeleiteten Ansichten ausschließlich im Entwicklungsbereich. Aktivieren akzeptiert nur einen bereits durch den vorhandenen Release-Controller genehmigten Commit mit dem genauen zurückgegebenen RDF-Blob. Die Brücke führt keinen Fetch, Push oder eigenständige Freigabe aus. Anschließend wird ein echter MCP-Client am bestehenden Regeldienst verwendet und sowohl Commit als auch Definitionshash zurückgelesen. Nicht bestätigte oder unterbrochene Aktivierungen bleiben Fehler mit erhaltenem Vorgang; ein erfolgreicher Techniktest erzeugt keine Fachfreigabe.

Der Betreiber kann im MCP-Profil den Wiederanlauf eines ausdrücklich benannten lokalen Autorendienstes zulassen. Vor jedem Zugriff prüft der Adapter Dienstidentität, Softwareprojekt und Arbeitsdatenpfad. Nur eine eindeutig verweigerte TCP-Verbindung erlaubt den Start; ein mehrdeutiger Fehler oder ein fremder Dienst am Port erlaubt ihn nicht. Ein Betriebssystem-Lock wird vor der Initialisierung der lokalen Projektion gehalten. Mehrere MCP-Clients verwenden damit denselben Autorendienst. Nach dessen Neustart wird eine ungültig gewordene lokale Sitzung einmal erneuert; eine Rollenverweigerung wird unverändert ausgegeben.

Unter Windows verwendet dieser MCP-Wiederanlauf die vorhandene Projektlaufzeit `.venv/Scripts/pythonw.exe`, damit die beiden lokalen Editor-Webserver kein Terminalfenster öffnen. Der Server unterstützt dabei fehlende Konsolenstreams. Diese Editorprozesse sind vom Windows-Dienst `PcSetupRdfRules` für Oxigraph und die Regelabfrage getrennt; die Korrektur ändert dessen Dienststeuerung nicht.

Die Vorher-/Nachherdateien einer Rückgabe bewahren die genauen Bytes der jeweiligen Hashbelege auch unter Windows. Ein erfolgreich über MCP zurückgelesener Aktivierungsbeleg wird zusätzlich unter `rueckgaben/<Vorgang>/aktivierung.json` erhalten, bevor er im Graphstand abgelegt wird. Dadurch bleibt er bei einem anschließenden Graphausfall verfügbar. Die API meldet einen nicht abgeschlossenen Speicherschritt trotzdem als Fehler.

## Lokale Bereitstellung und Nachweise am 03.11.2026

Beide vorhandenen Dienste wurden mit der Umsetzung geladen. `http://127.0.0.1:18784` verwendet den Arbeitsdatenordner `C:\of\srv\editor8-arbeitsdaten\pc-setup`; `http://127.0.0.1:18780` verwendet `mein-arbeitsraum` daneben. Beide sind über HTTP an den bereits laufenden Oxigraph auf Port 17878 gebunden. Der Regeldienst bleibt auf Port 17879 erreichbar.

Der tatsächliche pc-setup-Bestand wurde nach einer konsistenten Sicherung übernommen: drei Modelle, 39 Revisionen, zwei Pakete und 134.043 Lifecycle-Aussagen. Der Vergleich aller gemeinsamen Anwendungsdatensätze mit dem Ausgangsbestand war identisch. Anschließend wurde das Rückgabeziel für „pc-setup · Entwurf · Bronze“ an `rdf/knowledge.ttl` im vom Regeldienst ausgewiesenen Entwicklungs-Worktree gebunden. Die Quellendateien wurden bei der Migration nicht verändert. Das getrennte Endpunkt-Setup einschließlich der bestehenden NVIDIA-Auswahl blieb erhalten; die Migration führt keinen Modellaufruf aus.

Eine neue, leere Projektion unter dem Nachweisordner wurde ausschließlich aus Oxigraph rekonstruiert. Alle gemeinsamen Datensätze einschließlich Modellfassungen, Paketen, Nachweisen und Rückgabebindung waren identisch. Gerätegebundene Dateifreigaben wurden nicht übertragen. Die Sicherung vor der Graphbindung bleibt im ursprünglichen Arbeitsraum unter `sicherungen/vor-graphbindung-*.sqlite3` erhalten.

Der globale Codex-MCP-Eintrag heißt `editor8-graphs`. Seine Konfiguration liegt unter `C:\of\srv\editor8-arbeitsdaten\.editor8-setup\editor-graph-mcp.json`, die vertrauenswürdigen Rückgabeziele in `graph-service.json` daneben. Keine Zugangsdaten werden in diese Dateien geschrieben. Ein echter SDK-MCP-Client hat die 14 Werkzeuge aufgelistet und die drei tatsächlichen Modellfassungen gelesen. Modellrevision, Inhaltshash und Graphcommit waren jeweils identisch zur Editor-HTTP-API. Bereits laufende Codex-Chats müssen die neue MCP-Konfiguration neu laden, bevor die zusätzlichen Werkzeuge in ihrem nativen Werkzeugkatalog erscheinen.

Die pc-setup-Brücke validierte den vorhandenen Kandidaten erfolgreich einschließlich 271 von 271 benannten und erklärten Ressourcen. Ein nicht genehmigter Commit wurde abgewiesen. Die idempotente Aktivierung des bereits aktiven genehmigten Commits `e39090ab5be5bcc4fa634e4af13c7e6d777c6100` bestätigte über den bestehenden Regel-MCP den Definitionshash `46e6fa09a752bd80a61577cf4794881747fccebb26866395ba5087efea0e5051`. Dies war kein Test einer neuen fachlichen Regelfassung und kein neuer GitLab-Abgleich.

Der tatsächliche Arbeitsraum läuft im vorhandenen lokalen Autorenmodus mit Leser-/Autorenrechten. Seine zwei bestehenden Pakete haben keine unabhängige Übernahme. Technikprüfung und Migration erteilen keine Prüfer-/Übernehmerrolle. Die vollständige Freigabe-/Rückgabekette wurde mit getrennten synthetischen Identitäten geprüft; echte Übernahmen benötigen die dafür eingerichteten persönlichen Identitäten und bei pc-setup zusätzlich den bestehenden genehmigten Release. Vorhandene Bronze-Prüfstände und die Sperre der separat importierten Prüfregeln bleiben erhalten.

Die maschinenlesbaren Nachweise und Edge-Abbildungen liegen außerhalb des Softwareprojekts unter `C:\of\srv\editor8-arbeitsdaten\pc-setup\nachweise\gemeinsamer-graph-20261103`: `migration.json`, `wiederaufbau.json`, `mcp-editor-vergleich.json`, `pc-setup-bruecke.json`, `mcp-wiederanlauf.json` und `edge-pruefung.json`. Die Hashes der Anwendungsprojektion und der ursprünglichen RDF-Dateibytes sind unterschiedliche Belege und dürfen nicht gleichgesetzt werden.

Abschließende Prüfung: 115 Python-Tests bestanden, einschließlich echter isolierter Oxigraph-Arbeitsräume, Versionskonflikt, verlorener Schreibantwort, Projektionsfehler, Ausfall, exakter Literal-/Blank-Node-Erhaltung und dauerhaftem Aktivierungsbeleg nach anschließendem Graph-Schreibfehler. Zusätzlich bestanden vier Rollen-Browsertests, der vollständige Graph-/MCP-/Prüf-/Rückgabe-Browsertest und zwei betroffene Trainingsprüfungen. JavaScript-Syntax und der Gleichstand der generierten Lerninhalte sind geprüft. Der tatsächliche leere Arbeitsraum wurde beendet und durch den konfigurierten MCP-Zugriff wieder gestartet; die Sitzung wurde erneuert und der ursprüngliche Graphcommit blieb gleich.

| Kriterium | Nachweis und Grenze |
| --- | --- |
| GG-01 | Tatsächliche Migration, identische Bestandsprüfsumme und gegen den Ausgangsbestand geprüfte Sicherung. |
| GG-02 | Isolierte echte Oxigraph-Tests und Browserkonflikt mit verworfener veralteter MCP-Schreibung und bewusster Zusammenführung. |
| GG-03 | Vollständiger tatsächlicher Wiederaufbau; Fehler- und Wiederaufnahmefälle in Integrationstests. |
| GG-04 | Drei tatsächliche Modelle mit identischer Revision, Inhaltshash und Graphcommit über HTTP/MCP; geschützte Felder und Rollen zusätzlich synthetisch geprüft. |
| GG-05 | Synthetischer unabhängiger Prüf-/Übernahmeablauf mit anschließendem Lesen der genauen Paketbytes über MCP. Keine neue echte Fachfreigabe. |
| GG-06 | Tatsächliches Ziel an den Entwicklungs-Worktree gebunden und pc-setup-Validator verwendet. Synthetische Rückgabe mit exakten Vorher-/Nachherbelegen und Abweisung einer zwischenzeitlichen externen Dateiänderung. |
| GG-07 | Bestehenden genehmigten Commit idempotent aktiviert und über Regel-MCP zurückgelesen; unfreigegebenen Commit abgewiesen. Neue fachliche Regelaktivierung nicht durchgeführt. |
| GG-08 | Tatsächlicher Edge-Durchlauf mit Setup und Bronze-Modell, keine JavaScript-Fehler und kein Überlauf des Dokuments. Handbuch und betroffene Übungen geprüft. |
| GG-09 | 115 Python-Tests, vier Rollen-Browserprüfungen, ein vollständiger Graph-Browserdurchlauf und zwei Trainings-Browserprüfungen bestanden. Software-Prüfstand und Ergebnisdateien im externen Nachweisordner erhalten. |

## Vorbereitung des authentisierten DB-Transports

Der mit pc-setup abgestimmte Sicherheitsausbau ändert ausschließlich den technischen HTTP-Transport. Die Autoren-, Prüf- und Aktivierungsrechte bleiben im Editorbackend. Ein DB-Transportschlüssel erteilt keine fachliche Freigabe. In dieser Vorbereitung werden keine produktiven Bindungen, Schlüssel, RDF-Inhalte oder Dienste umgestellt.

`Repository.http` unterstützt `authMode: "pc-hmac-v1"` und einen ausdrücklich eingetragenen absoluten `keyPath`. Der vereinbarte pc-setup-Backendpfad ist `C:/of/srv/gitlab/ofunk/pc-setup/apps/rdf-rule-service/state/backend-auth/control-token`. Der Regel-Steuerkanal verwendet dagegen `state/control-token`; dessen Schlüssel wird weder gesucht noch als Ersatz verwendet. Der Betreiber verantwortet die geschützten Windows-Dateirechte. Der Editor liest die registrierte reguläre Datei vor jeder Anfrage erneut; er erzeugt oder rotiert keine Schlüssel und lehnt fehlende, ungültige, verknüpfte oder ausgetauschte Schlüsseldateien ab. Schlüsselwerte werden weder über HTTP übertragen noch in RDF, Meldungen oder öffentliche Speicherbelege geschrieben.

Bestehende `schemaVersion: 1`-Bindungen ohne `authMode` bezeichnen den bisherigen ungeschützten Legacy-Transport. Das erhält bis zur koordinierten Umschaltung ihren bisherigen Betrieb. Neue Legacy-Bindungen benennen diesen Modus ausdrücklich als `legacy-http`. Eine Bindung mit `pc-hmac-v1` wird niemals nach einem Fehler auf Legacy zurückgeschaltet. Unbekannte Modi und ein Schlüsselpfad zusammen mit Legacy werden abgewiesen.

Für die spätere Umschaltung ergänzt der Betreiber in den vorhandenen `graph-binding.json`-Dateien ausschließlich die Transportfelder; Arbeitsraumkennung und URL bleiben erhalten:

```json
{
  "authMode": "pc-hmac-v1",
  "keyPath": "C:/of/srv/gitlab/ofunk/pc-setup/apps/rdf-rule-service/state/backend-auth/control-token"
}
```

Für neue Bindungen darf `graph-service.json` im getrennten Setup-Ordner unter `graphTransports` ein eindeutiges Profil mit `url`, `authMode` und `keyPath` registrieren. Plan und Bindung übernehmen diese Angaben ausschließlich aus dieser Betreiberdatei. Zusätzliche Schlüsselpfade aus Browser-/MCP-Anfragen oder Modellinhalten werden nicht ausgewertet. Ein solches Profil ändert vorhandene Bindungen nicht automatisch. Bestehende `returnTargets` bleiben erhalten.

Der Signaturvertrag entspricht `pc-setup/auth.mjs`: Die Anfrage signiert UTF-8-Bytes aus `pc-request-v1`, HTTP-Methode, genauem Pfad einschließlich Query, Millisekundenzeitpunkt, frischer 32-Byte-Nonce als Hex und SHA-256 des genauen Bodys, durch LF getrennt. Header sind `Authorization: PC-HMAC <Signatur>`, `X-PC-Time` und `X-PC-Nonce`. Die Antwort signiert `pc-response-v1`, dieselbe Nonce, HTTP-Status und SHA-256 der genauen Antwortbytes. Die Signaturprüfung erfolgt vor der JSON-Verarbeitung und auch für HTTP-Fehler sowie leere 204-Antworten. Redirects, fehlende oder falsche Antwortbelege, unvollständige HTTP-Antworten und ungültiges UTF-8 werden abgewiesen. Der lokale Transport verwendet keine Umgebungs-Proxys; Anfragen bleiben an die konfigurierte Loopback-Adresse gebunden.

Anfragen im HMAC-Modus sind auf 64 MiB, Antworten auf 512 MiB begrenzt. Die 2-MiB-Grenze des Regel-Clients wird nicht übernommen, weil der vollständige Editor-Wiederaufbau größere Antworten benötigt. Authentisierungsfehler erzeugen keine lokale Ersatzspeicherung und keinen automatischen Schreibretry. Der bestehende Rückleseweg für einen unklaren Commitausgang bleibt erhalten. Der nächste Aufruf liest nach einer Schlüsselrotation den registrierten Schlüssel neu.

Die vereinbarte CLI-Transporthülle muss alle Zugriffe einschließlich Abfragen, Imports, Updates und Sicherungsbefehlen über dieselbe globale Zugriffsschlange serialisieren. Der nächste Prozess darf erst nach bestätigtem Ende des vorherigen zugreifen. Der rohe `serve`-Prozess darf parallel nicht mehr laufen. Ein Kopf-CAS bleibt ein vollständiger SPARQL-Update; `PUT /store?graph=...` muss weiterhin ersetzen und darf nicht als bloßes Anhängen implementiert werden. `load` ohne `--non-atomic` und ohne `--lenient` ist für atomare Importe vorgesehen. Queuewartezeit und CLI-Laufzeit müssen innerhalb der aufrufenden Clientfristen berücksichtigt werden. Diese Eigenschaften sind erst am gemeinsamen Gateway nachzuweisen; eine reine Authentisierungsmathematik bestätigt weder Lastverhalten noch produktiven Cutover.

Clientnachweis der Vorbereitung: 135 Python-Fälle ausgeführt, davon 125 bestanden und zehn produktive Oxigraph-Integrationstests ausdrücklich ausgelassen. Enthalten sind 20 Transportfälle einschließlich des echten `auth.mjs`, des neuen Gatewayhandlers und der nativen Oxigraph-CLI mit ausschließlich temporärem isoliertem Datenpfad. Dataset-Upload, Kopf-CAS, konkurrierende Modellrevision und Wiederaufbau mit exakten ursprünglichen Termen bestanden. Ein zusätzlicher Regressionstest bestätigt den Ausschluss von Umgebungs-Proxys. Vier lokale Rollen-Browserprüfungen und zwei Trainings-Browserprüfungen bestanden; das Security-Portal wurde dabei nicht verwendet. Der AIVO-Zugriff bleibt Aufgabe des vorhandenen MCP-Zugangs.

Die beiden produktiven `graph-binding.json`-Dateien, ihre Arbeitsraumkennungen, ihre veröffentlichten Graphköpfe und die Betreiberkonfiguration waren im Vorher-/Nachhervergleich identisch. Der Client wurde gegen die pc-setup-Transportquellen des lokalen Commits `acfa9ab168b207e73e4cfc0a587670220d2dbe0d` geprüft. Die genaue Dateiliste, Prüfsummen, Ergebnisdatei und Bestandsbelege stehen in `.runtime/graph-auth-client-readiness.json`. Die produktive Bindung bleibt Legacy, bis die gemeinsame Umschaltung ausdrücklich durchgeführt wird. Die Vorbereitung erteilt keine Freigabe für große Produktivlasten, neue Modellinhalte oder einen anderen aktiven Regelrelease.
