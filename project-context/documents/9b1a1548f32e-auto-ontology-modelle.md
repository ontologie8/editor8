# Auto-Ontology: KI-Modelle auswählen

KI-Modelle hat eine gemeinsame Modellübersicht. Für Auto-Ontology zeigt die bereits dokumentierten Kandidaten. Gesamter Katalog öffnet alle Katalogeinträge des gespeicherten NVIDIA-Zugangs innerhalb derselben Oberfläche.

Links grenzt Hersteller die Auswahl ein. Modelle suchen findet Namen, Hersteller und technische Kennungen. Aufgabe trennt Text und Reasoning, Embeddings, Reranking, Bild und Video, Sprache und Audio sowie weitere Einträge. Sortierung bietet Hersteller und Modell, Modellname oder Prüfstatus. Die Aufgaben-Zuordnung dient der Katalogorientierung und ist kein bestandener Funktionstest.

Mehrere Zugänge mit demselben Modellnamen stehen in einer gemeinsamen Modellzeile. Die Spalte Zugänge nennt ihre Anzahl. Rechts wählt Zugang auswählen die konkrete Bereitstellung. Unterschiedliche Modellversionen bleiben getrennt. Die unveränderte technische Kennung ist bei Bedarf aufklappbar.

Die rechte Setcard zeigt den gewählten Zugang, Dokumentations- und Prüfstand sowie vorhandene Kostenangaben. Noch nicht bewertet ist von einer dokumentierten Setcard und einem bestandenen RDF-Test zu unterscheiden. Fehlende Angaben werden nicht aus einem Modellnamen als bestätigte Fähigkeiten oder Preise abgeleitet.

Modell aktivieren prüft den gewählten Zugang bei Bedarf zuerst mit künstlichen RDF-Testdaten und speichert ihn nur nach bestandenem Funktionstest in Oracle. Aktiv für Vorschläge und die Statusleiste zeigen anschließend das tatsächlich wirksame Modell. Das Öffnen einer Setcard allein verändert die aktive Auswahl nicht.

Katalog neu laden, Verbindung prüfen und Verbindung einrichten stehen oben in der Modellansicht. Die Quellenbefehle gehören zum Bereich Quelle. Die tatsächlich geladene Version steht im Kopf und in der unteren Statusleiste. Web und Teams-App verwenden dieselbe Oberfläche.

Oben wählt Sprache / Language zwischen Deutsch und English. Ohne gespeicherte Auswahl startet die Oberfläche auf Deutsch. Die Sprache bleibt in diesem Browser gespeichert; RDF-Werte, Modellkennungen und Quelltexte werden nicht übersetzt.

NVIDIA Inference verwendet das vom Betreiber eingerichtete Budget von 1.000 USD pro Monat. Das NVIDIA-Schlüssellimit wurde darauf begrenzt. Die kostenlose OCI-Umgebung ist davon unabhängig.

## Vorgehen

1. KI-Modelle öffnen und den Umfang Für Auto-Ontology oder Gesamter Katalog wählen.
2. Hersteller und Aufgabe eingrenzen oder nach einem Modell suchen.
3. Die gewünschte Sortierung wählen.
4. Ein Modell aus der Übersicht öffnen.
5. Bei mehreren Zugängen die konkrete Bereitstellung auswählen und die Setcard lesen.
6. Modell aktivieren wählen. Ein erforderlicher RDF-Funktionstest läuft automatisch vor dem Speichern.
7. Aktiv für Vorschläge und die Statusleiste kontrollieren; die Auswahl bleibt nach Katalog neu laden erhalten.

## Referenz

| Begriff oder Meldung | Erläuterung |
| --- | --- |
| Modell | Gemeinsame Zeile für denselben Modellnamen und Hersteller. |
| Zugang | Konkrete Katalogkennung einer Bereitstellung; wird unverändert verwendet. |
| Setcard vorhanden | Dokumentation vorhanden, kein automatischer Nachweis des konkreten Endpunkts. |
| RDF-Test bestanden | Begrenzter Funktionstest des ausgewählten Zugangs. |
| Aktiv für Vorschläge | Wirksame Auswahl für neue Beschreibungsvorschläge. |

[Zur Übersicht](../../docs/product/README.md) · [Training](../../training/README.md)
