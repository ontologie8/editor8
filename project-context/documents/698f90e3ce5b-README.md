# editor8: lokale RDF-Pflege

Quelle: [knowledge.ttl](8210fd540cf7-knowledge.ttl). Feste Ansichten: output-paths.json (historical local source: `output-paths.json`). Ursprüngliche Prüfsummen: migration-baseline.json (historical local source: `migration-baseline.json`).

Mit der geprüften gebündelten Python-Laufzeit `scripts/rdf_project.py validate`, `preview`, dann `apply` ausführen. Die erste Validierung meldet noch ausstehende Ansichten. Nach der Übernahme erneut validieren und die Vorschau auf ausstehende Änderungen prüfen. Der optionale Editor mit `serve --port 8784` bindet nur an Loopback und speichert Entwürfe; aktive Regeln werden ausdrücklich über Turtle und Apply geändert.

Gemeinsame Engine, Editor, vorhandene Laufzeit und Sicherungen der Originaldateien liegen zentral im lokalen pc-setup-Projekt. project.json (historical local source: `project.json`) enthält relative Pfade und SHA-256-Bindungen der Engine. Beim Start laufen weder Installation noch Netzwerkzugriff. Dies ist eine lokale Workspace-Abhängigkeit, kein portables Veröffentlichungspaket.

Nativer Code, fachliches Turtle/JSON, BPMN, private Laufzeitdaten, Binärdateien, historische Nachweise und bestehende Generatoren behalten ihre eigene Pflegequelle. Generierte Produkthandbücher und archivierte Recherche sind ausgenommen. Veröffentlichung benötigt einen gesonderten Auftrag.
