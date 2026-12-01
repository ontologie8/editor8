# Auto-Ontology: Quelle prüfen und Vorschläge bewerten

Anleitung ist direkt als Bereich der Auto-Ontology-App erreichbar. Sie erklärt Zweck, Speicherorte, Bedienfolge und den aktuell noch fehlenden Übernahmeweg in die Quelle auf Deutsch und Englisch.

Quelle liest E8RDF01. Vorschläge, Berichte und Entscheidungen werden in E8ONTO01 gespeichert. Unter Quelle eine Ressource öffnen und ihre vorhandene Beschreibung prüfen. Beschreibung vorschlagen erstellt mit dem aktiven KI-Modell einen getrennten Entwurf.

Prüfung hat eine eigene Befundliste. Nach Auswahl erscheinen eine verständliche Einordnung und der nächste Schritt. Lange technische Kennungen und Originalmeldungen stehen nur unter Technische Details. Ein Datentypbefund an einer Prüfregel kann durch die Datenabbildung entstehen und rechtfertigt keine ungeprüfte Änderung der Regel.

Unter Vorschläge zeigt die App den gespeicherten Entwurf automatisch an. Vorher und Nachher vergleichen, die Entscheidung begründen und zur Fachprüfung annehmen oder ablehnen. Der nächste Schritt und der Speicherstatus stehen unmittelbar am Vorschlag. Diese Entscheidung allein ändert E8RDF01 nicht.

Ein JSON-Export gehört nicht mehr zum Arbeitsablauf. Der Vorschlag bleibt mit seiner Entscheidung in Oracle gespeichert; der Nutzer soll keine Datei übertragen.

Vereinbarte Zielarchitektur seit 10.11.2026: Oracle führt den Regel- und Versionsbestand. Auto-Ontology soll einen getrennten Kandidaten gegen den bisherigen Stand prüfen und Verbesserungen kontrolliert als neue Oracle-Revision übernehmen. pc-setup muss diese aktivierte Revision über MCP liefern. GitLab entfällt aus diesem Ablauf. Der zentrale Oracle-Übernahmevertrag wurde an den pc-setup-Chat übergeben; bis zur technischen Anbindung bleibt die Quellübernahme in dieser App offen.

Erfolgsmeldungen stehen kompakt in der Statusleiste. Prüfbericht aktuell – Quelle unverändert bedeutet, dass der vorhandene Bericht weiterhin zum unveränderten Quellstand passt. Es ist weder eine neue Prüfung noch eine Änderung der Quelldaten.

## Vorgehen

1. Anleitung öffnen und Zweck sowie die beiden Speicherorte lesen.
2. Unter Quelle die betroffene Ressource öffnen.
3. Unter Prüfung einen Befund auswählen und seine Einordnung lesen; technische Details bei Bedarf öffnen.
4. Unter Quelle eine Beschreibung vorschlagen lassen.
5. Unter Vorschläge Vorher/Nachher vergleichen, die Entscheidung begründen und speichern.
6. Den nächsten Schritt und den Status der Quellübernahme lesen. Keine JSON-Datei übertragen.

## Referenz

| Begriff oder Meldung | Erläuterung |
| --- | --- |
| Quelle | Unveränderter RDF-Bestand; getrennt vom Anwendungsspeicher. |
| Anwendungsspeicher | Prüfberichte, Entwürfe und begründete Entscheidungen in Oracle. |
| Automatische Prüfung | Neue Quellstände werden alle fünf Minuten geprüft; unveränderte Berichte wiederverwendet. |
| Modellgrenze | Das lokale Modell liefert einen Entwurf. Fachliche Qualität und Verbesserung müssen geprüft werden. |
| Technische Prüfbausteine anzeigen | Blendet unbenannte RDF-/SHACL-Bausteine zusätzlich ein. Normale Ressourcen bleiben anhand ihrer Bezeichnung auffindbar. |

[Zur Übersicht](../../docs/product/README.md) · [Training](../../training/README.md)
