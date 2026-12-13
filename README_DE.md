# Kontextangereicherte Suche: Kantinenmenüs und Hochwasserschutzpläne

**[English](README.md) | [简体中文](README_CN.md) | [Deutsch](README_DE.md)**

Dieses Projekt überträgt [Anthropics Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval) auf chinesischsprachige Dokumente. Es vergleicht eine hybride Baseline aus Vektorsuche und BM25 mit einer Variante, die Textabschnitte vor der Indexierung um generierten Kontext ergänzt (CR). Ein Wissensgraph und Cross-Encoder-Reranking wurden in separaten Versuchen untersucht.

## Versuche und Ergebnisse

| Phase | Material | Beobachtung |
| --- | --- | --- |
| 1 | Kantinenmenüs mit Gerichten, Preisen und Verkaufsständen | Generierter Kontext half in einem dokumentierten Fall bei der Namensauflösung; in einem anderen Fall fehlten Informationen. Da mehrere Einstellungen gleichzeitig variierten, lässt sich der Beitrag einzelner Komponenten nicht isolieren. |
| 2 | Chinesische Hochwasserschutzpläne | Die mittleren Retrieval-Scores lagen bei 0,493 (Baseline) und 0,495 (CR). Daraus lässt sich keine Aussage über gleiche Retrieval-Qualität ableiten. Die untersuchte Graph-Variante lieferte häufig Überschriften oder Einträge aus dem Inhaltsverzeichnis. |
| 3 | Dieselben Hochwasserschutzpläne, 30 Fragen | Die Baseline erzielte 23/30 und CR 24/30 Top-1-Treffer nach einem Schlüsselwortkriterium. Beide trafen bei 22 Fragen und verfehlten das Kriterium bei fünf. Zwei Baseline-Fehlschläge wurden mit CR zu Treffern; in einem Fall war es umgekehrt. |

Der Netto-Unterschied in Phase 3 beträgt einen Treffer. Das Kriterium verlangt mindestens die Hälfte der vorgegebenen Schlüsselwörter in den ersten 500 Zeichen des bestplatzierten Fundstücks. Die Antworten wurden nicht manuell bewertet. Bei 19 Fragen stieg der interne Retrieval-Score, bei elf blieb er unverändert. Das ist eine andere Messgröße als die Zahl korrekter Treffer. Der historische Reranking-Versuch prüfte Schlüsselworttreffer in den zusammengefügten Top-3-Ergebnissen. Diese Werte sind nicht mit dem Top-1-Kriterium vergleichbar. Die Scores des Retrievers und des Cross-Encoders liegen zudem auf unterschiedlichen Skalen; aus ihrer Differenz lässt sich kein Leistungsgewinn ableiten.

## Einstieg

1. Klone das Repository, lege eine Python-3.11-Umgebung an und installiere die Pakete aus [requirements.txt](requirements.txt), wie im [englischen Schnellstart](README.md#-quick-start) beschrieben.
2. Für die lokalen LLM-Schritte wird Ollama verwendet. Die Hauptdokumentation beschreibt die Modellkonfiguration; prüfe die Einstellungen des jeweiligen Skripts vor dem Start.
3. Konfiguriere für einen Versuch mit Kantinendaten die Eingabe, Ausgabe und Sammlung anhand der [Datenhinweise](data/README.md#使用说明). Starte den Indexaufbau vom Repository-Stamm mit `python -m scripts.create_save_db` Das [historische Diagnoseskript](scripts/test_ab_simple.py) ruft im als hybrid bezeichneten Zweig BM25-Kandidaten ab, verwendet die zusammengeführten Kandidaten aber nicht für die Antwort. Beide Zweige antworten über die Vektorsuche. Vergleiche damit weder Genauigkeit noch Laufzeit hybrider Suche.

4. `python scripts/analyze_experiment_validity.py` beschreibt die [Retriever-Scores aus dem älteren Test mit zehn Fragen](results/phase3_baseline_vs_cr.json), nicht den separat archivierten 30-Fragen-Lauf. Der erweiterte Runner überschreibt beim Start im Repository-Stamm zwei archivierte Berichte; siehe [Datenhinweise](data/README.md).

## Grenzen der Reproduzierbarkeit

Die ursprünglichen Hochwasserschutzdokumente sind nicht öffentlich verfügbar. Die veröffentlichten Skripte und Resultate ermöglichen eine Prüfung der dokumentierten Auswertung, aber keine unabhängige Wiederholung der ursprünglichen Versuche aus diesem Repository allein. Mit einem neuen Korpus musst du die Vektor- und BM25-Indizes für Baseline und CR neu aufbauen, für die Graph-Variante gegebenenfalls einen neuen Wissensgraphen erstellen und Fragen und Relevanzurteile für diese Dokumente festlegen. Ein bloßer Austausch der PDFs genügt nicht. Ergebnisse mit anderen Dokumenten sind ein neuer Versuch, keine Reproduktion der veröffentlichten Zahlen.

## Berichte und Lizenz

- [Kantinenvergleich](results/archive_old_experiments/summary_table.csv)
- [Explorativer Vergleich mit Hochwasserschutzplänen](results/PHASE_1_SUMMARY.md) (im Archiv als „Phase 1“ bezeichnet, aber nicht mit dem Kantinenversuch identisch)
- [Einzelergebnisse für die 30 Fragen aus Phase 3](results/phase3_enhanced_data.json)
- [Historischer Reranking-Versuch und seine Grenzen](results/phase3_reranker_ablation_report.md)
- Das historische Manuskript als PDF in `docs/` bleibt unverändert. Für Skalenvergleiche und Signifikanz gelten die korrigierten Hinweise auf dieser Seite.
- [MIT-Lizenz für den Code](LICENSE)
