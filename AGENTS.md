<!-- project-context:ownership:2026-12-01 -->
# Project context ownership

Before substantive work, read [project-context/README.md](project-context/README.md)
and its applicable project rules and imported agent guidance. Shared computer
rules come from the local PC-Setup reader at
`D:/srv/github/ofunk-nvidia/pc-setup/tools/rules.py`, using the actual absolute
project path and verified Python environment. Retain Design8 delegation where
applicable. Maintain project-specific content here, not in PC-Setup.

This handoff replaces earlier Oracle/MCP storage and central-copy instructions
only. Preserve all existing subject-matter, security, Work-only editing,
review and publication requirements below. Drafts remain inactive.
<!-- project-context:ownership:end -->

# editor8: SaaS-Editor

- Dieses Repository enthält Oberfläche, Server, Anmeldung, Datenadapter, Tests und Betrieb des Editors.
- Führende Notar-Fachmodelle liegen ausschließlich in `notariat8/ontology`; NaC bleibt Quelle für Prozessabläufe und Usecase-IDs. Keine Fachmodelle, Aktenwerte oder Secrets hier speichern.
- Datenziele ausdrücklich konfigurieren: `GITHUB_REPOSITORY` für den Cloudbetrieb, `EDITOR8_DATA_ROOT` für lokale Entwicklung. Dieses Software-Repository darf kein Datenziel sein.
- Vier Freigaben getrennt behandeln: Entwicklung des Editors, Nutzung der vom Betreiber bezahlten App, Rechte am jeweiligen Datenrepository und fachliche Freigabe im jeweiligen Datenbestand. Öffentlich lesbarer Quellcode oder ein Entra-Gastkonto allein erteilt keine App-Zulassung, Schreibrechte oder Fachprüferrolle.
- Der NaC-Adapter übernimmt die IDs des Datenkatalogs unverändert. Die 20-Fall-Grenze gehört zum Notardatenprojekt; der Editor hat keine fest codierte Fallanzahl.
- Änderungen an Software und Daten in getrennten Arbeitsverzeichnissen prüfen, committen und synchronisieren. Repositoryübergreifende Arbeit ist erlaubt, wenn der Nutzer sie beauftragt. Nachrichten an andere Codex-Chats benötigen seine ausdrückliche Beauftragung.
- Vor Lieferung: Python-Tests, JavaScript-Syntax und synthetische Browserprüfung. Datenintegration zusätzlich mit einem ausdrücklich angegebenen separaten Checkout testen.
- Bei UI-Arbeit DESIGN.md lesen und beachten. Primär eine bildschirmfüllende Desktop-Arbeitsoberfläche für 27–34 Zoll bei 2K–4K entwickeln; Hauptmenüs und Auswahlfelder bleiben ohne Seitenscrollen erreichbar. Verstehen → Bearbeiten → Prüfen, Microsoft-Office-Menüführung mit einheitlichen deutschen Standardbefehlen (Öffnen, Speichern, Drucken), äußerer Bereichsnavigation, innerem aufklappbarem Baum und kontextbezogener Hilfe mit künstlichen Beispielen sind die Vorgabe. Entwürfe vor der produktiven Übernahme sichtbar prüfen.
- Ein Build ist erst abgeschlossen, wenn das Image erfolgreich auf Azure bereitgestellt ist, die aktive Revision gesund ist und die laufende App die Release-Kennung des erwarteten editor8-Commits ausliefert. Lokaler Build, grüne CI oder ein offener PR allein sind kein Abschluss. Fehlt eine notwendige Berechtigung oder Fähigkeit, den Build ausdrücklich als unvollständig melden und den konkreten Blocker nennen.
- Bestehende globale Windows-Hello- und Authentifizierungsregeln gelten unverändert. App-Rechte, Hosting oder Datenfreigaben nicht aus einem Softwaretest ableiten.
- Code: AGPL-3.0-or-later; übernommene Dokumentation: CC-BY-4.0. Herkunft in NOTICE erhalten.
- Bei Änderungen an Befehlen, Feldern, Rollen oder Speicherabläufen Produkthandbuch (`docs/product/handbook.json`) und betroffene Trainingslektionen (`training/course.json`) im selben Änderungsvorschlag pflegen. Künstliche Beispiele erhalten; `python scripts/build_learning.py` erzeugt Browser- und Markdownfassung, `--check` prüft ihren Gleichstand. Betroffene Übungen im Browser prüfen.
