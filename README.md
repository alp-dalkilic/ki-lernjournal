# ki-lernjournal

**Öffentliches Lernjournal auf dem Weg zur KI-Expertise — dokumentiert seit 11.05.2026.**

> **Aktueller Stand (19.11.2026, Lerntag 80):** Das Fundament steht (Python, linear algebra, Andrew Ng Course 1). Zurzeit arbeite ich an neural networks (Andrew Ng Course 2) und habe mein erstes durchgängiges Projekt abgeschlossen: ein credit scoring model von den Rohdaten bis zur evaluation in Euro. Als Nächstes folgt ein RAG-Prototyp. Details weiter unten.

## Wer schreibt das hier

Ich bin Alp Dalkilic, Jahrgang 1971, Ex-Vorstand (CFO,CDO,Dep.CEO) im Banking. Mein Hauptprojekt ist die Beratung kleiner und mittelgroßer Unternehmen auf der Grundlage fundierter Expertise zu KI-Systemen, primär im Financial-Services-Sektor, aber auch industrieübergreifend. Dafür baue ich seit Mai 2026 substanzielles KI-Handwerk auf — nicht als Marketing-Label, sondern als belastbare Grundlage.

## Warum öffentlich

Öffentlich zu lernen ist die härteste Form von Commitment.

Das Repo ist außerdem ein Angebot: Wer ähnliche Wege geht, findet hier Notebooks, Notizen, Fehler und Kurs-Korrekturen. Wer konkrete Kooperationen sucht (Banking × KI), findet Kontakt.

## Projekt: Credit-Scoring (Oktober–November 2026)

Mein erstes Projekt vom Rohdatensatz bis zur evaluation. Es ist ein **Lernprojekt** auf einem öffentlichen Übungsdatensatz und nicht für echte Kreditentscheidungen bestimmt.

**Worum es geht:** Ein Modell schätzt für einen Kreditantrag die probability of default. Ich habe es zweimal gebaut, einmal mit einer selbst geschriebenen logistic regression und einmal mit scikit-learn, und danach mit einem kleinen neural network verglichen.

**Daten:** German Credit (OpenML „credit-g"): 1.000 vergebene Konsumentenkredite, 20 features, default rate 30 %. Training set 700 Kredite, test set 300 Kredite.

**Ergebnis auf dem test set (300 Kredite, davon 90 defaults):**

| Modell | Accuracy training set | Accuracy test set |
|---|---|---|
| Baseline „alle genehmigen" (kein Modell) | — | 70 % |
| Logistic regression (scikit-learn) | 79 % | 78 % |
| Neural network 61 → 4 → 1 (TensorFlow) | 88 % | 71 % |

- Die logistic regression erkennt 48 der 90 defaults (recall 53 %) und lehnt 23 von 210 guten Kunden zu Unrecht ab (false positives).
- Das neural network hat das training set weitgehend auswendig gelernt (overfitting) und ist auf neuen Daten kaum besser als die baseline. Die logistic regression bleibt das Modell der Wahl, auch weil sich ihre weights je feature nachvollziehen lassen.

**Was ich dabei gelernt habe:**

- Die Reihenfolge ist zwingend: erst der train-test split, dann alles Weitere nur aus dem training set ableiten. Sonst sieht das Modell das test set (data leakage).
- Der Datensatz enthält nur vergebene Kredite. Features wie „kein Girokonto" wirken deshalb sicher, weil solche Kunden damals streng geprüft wurden (selection bias). Das Modell beschreibt die alte Kreditpolitik, nicht das Risiko des features.
- Die accuracy sagt wenig, solange man sie nicht in Euro übersetzt und gegen die baseline „alle genehmigen" stellt.

**Limitations:** Der Datensatz ist nicht repräsentativ (default rate 30 %), die calibration der predicted probabilities gilt nur innerhalb des Datensatzes und lässt sich nicht direkt auf ein Portfolio mit niedrigerer default rate übertragen, das test set ist klein, und eine fairness-Prüfung (bias audit) einzelner Gruppen hat nicht stattgefunden.

**Regulatorische Einordnung:** Bei einem Einsatz in der Kreditvergabe an Privatkunden wäre ein solches Modell ein high-risk AI system nach dem EU AI Act (Annex III Nummer 5 Buchstabe b). Für ein Lernprojekt gelten diese Pflichten nicht; die Lücken zu den dort verlangten Anforderungen stehen in der [Model Card](./projekte/credit_scoring/MODEL_CARD.md), Abschnitt 8.

**Dateien:** [`projekte/credit_scoring/credit_scoring_v1.ipynb`](./projekte/credit_scoring/credit_scoring_v1.ipynb) (Daten, preprocessing, beide logistic regressions, evaluation) · [`projekte/credit_scoring/NN_exercise.ipynb`](./projekte/credit_scoring/NN_exercise.ipynb) (neural network) · [`requirements.txt`](./requirements.txt). Der train-test split nutzt `random_state=42`, das neural network den seed 42.

## Was hier liegt

- `notebooks/` — Jupyter-Notebooks aus Übungen, Kursen und Projekten: Python-Grundlagen, NumPy, linear algebra bis zur PCA von Hand, Pandas, eigene classes, logistic regression, scikit-learn, TensorFlow.
- `projekte/` — durchgängige Projekte, je Projekt ein eigener Ordner: `credit_scoring/` (credit scoring model und neural network) und `rag_ki_verordnung/` (RAG-Prototyp zur KI-Verordnung).
- `Pythons/` — Python-Skripte aus der Anfangsphase (*Automate the Boring Stuff*).
- `data/` — kleine Beispiel-Datensätze für Übungen (große Dateien via `.gitignore` ausgeschlossen).
- `requirements.txt` — die verwendeten Pakete.

## Der Weg bisher

- **Mai–Oktober 2026: Fundament.** Python (*Automate the Boring Stuff*, Kaggle Learn), linear algebra mit einer PCA, die ich Schritt für Schritt selbst programmiert habe, danach Andrew Ng Machine Learning Specialization, Course 1 (Supervised ML), abgeschlossen am 08.10.2026.
- **Oktober 2026: Werkzeuge und erstes Projekt.** Pandas, eigene classes nach dem Muster von scikit-learn (`fit`, `transform`, `predict`), dann das Credit-Scoring-Projekt.
- **November 2026: Neural networks.** Andrew Ng Course 2, Wochen 1 und 2 abgeschlossen; das eigene neural network in NumPy und TensorFlow nachgebaut. Dazu der Einstieg in large language models: wie ein LLM funktioniert.

## Wie es weitergeht

Den ursprünglichen 18-Monats-Plan habe ich nach der Fundament-Phase ersetzt. Ich plane jetzt in Abschnitten von drei Monaten und richte den nächsten Abschnitt an dem aus, was im vorigen wirklich getragen hat. Im laufenden Abschnitt (bis Mitte Januar 2027) stehen an:

- Andrew Ng Course 2 abschließen (model evaluation, regularization, decision trees).
- Ein RAG-Prototyp (retrieval-augmented generation): ein LLM beantwortet queries zu einem Gesetzestext und nennt die source.
- Was zwischen Prototyp und production liegt: monitoring, testing, security, cost.

## Mein Lernsystem

Aus dem Lernen ist über die Monate ein eigenes System geworden: geplant, gemessen und jede Woche nachgeschärft. Ich habe es zusammen mit meinem KI-Assistenten (Claude) entwickelt. Wer aus der Banksteuerung kommt, erkennt das Muster: Planung, Messung, Abweichungsanalyse, Maßnahme.

**1 · Planung in vier Ebenen**

Richtung (was ich am Ende können will) → Abschnitt von drei Monaten → Wochenskizze → Tagesplan. Geplant wird in Dauern statt Uhrzeiten und nach gemessener Geschwindigkeit, nicht nach Stoffumfang. An jeder Abschnittsgrenze sortiere ich neu, und einmal im Quartal prüfe ich, ob die Inhalte noch dem Stand der Technik entsprechen.

**2 · Feste Lernmethoden**

| Methode | Was ich tue |
|---|---|
| Denkmodell vor Werkzeug | Bevor ich eine Bibliothek oder ein Verfahren benutze, arbeite ich eine kurze Unterlage durch, die die Logik an einem Mini-Beispiel Schritt für Schritt vorrechnet. |
| Zerlegung vor dem Bau | Bevor ich Code schreibe, zerlege ich die Aufgabe auf Deutsch in Schritte. Erst dann lasse ich mir den passenden Befehl zeigen und prüfe, was er mit meinen Daten macht. Die Zerlegungen stehen als Textzellen in den Notebooks. |
| Abruf ohne Vorlage | Regelmäßig und am Ende jedes Kurses schreibe ich aus dem Kopf auf, was sitzt. Was fehlt, wird gezielt nachgearbeitet. |
| Erklären ohne Fachwörter | Am Ende eines Themas erkläre ich es schriftlich einem gedachten Kollegen ohne Vorkenntnisse. |
| Karteikarten | Eine kleine Portion je Lerntag. |

**3 · Tages- und Wochenrhythmus**

Ich arbeite in einem festen Rhythmus: Montag bis Donnerstag sind Stoff- und Projekttage, der Freitag ist Puffer- und Meta-Tag. Jeder Lerntag beginnt mit einem Plan mit Pausen und endet mit einem kurzen Rückblick: erster Eindruck, Selbsteinschätzung von 1 bis 10 und die gemessene Netto-Stoffzeit. Gesteuert wird nach dieser Netto-Zeit und nach dem, was im Abruf ohne Vorlage tatsächlich sitzt, nicht nach abgesessenen Stunden.

**4 · Regeln für die Zusammenarbeit mit der KI und ein Fehlerprotokoll**

Für den Assistenten gelten vier Grundregeln: nichts annehmen, was sich prüfen oder fragen lässt · jede Nachricht ist ohne Vorgeschichte verständlich · vollständig liefern · erst die Kernaussage, dann am eigenen Beispiel vorführen. Jede Antwort, die ich beanstanden muss, wird am Tagesende notiert und einer Fehlerart zugeordnet. Damit liegen am Ende der Woche Daten vor und keine Eindrücke.

**5 · Der Meta-Tag: So lernt das System**

Jeden Freitag steht das System selbst auf dem Prüfstand, höchstens zwei Stunden lang:

- **Auswerten:** Ein Wochenrückblick liegt vorbereitet vor. Die Beanstandungen der Woche werden je Fehlerart gezählt, die Stoffzeit mit dem Plan verglichen.
- **Entscheiden:** Was wirkt nicht und fällt weg, was fehlt und kommt dazu? Höchstens eine Regel pro Woche wird geändert, und jede Änderung bekommt einen Prüftermin, an dem ihre Wirkung an Zahlen gemessen wird.
- **Nachziehen:** Die Entscheidung wandert in die Arbeitsregeln und in die Skizze der nächsten Woche.

So wird das System mit jeder Woche besser, ohne zu wuchern: Regeln, die ihre Wirkung nicht belegen, werden wieder gestrichen. Dieselbe Schleife aus Messen, Entscheiden und Nachprüfen braucht jede Organisation, die KI einsetzt, nur in größerem Maßstab.

**Wo was liegt:** Notion ist die Steuerzentrale: das Lernjournal mit einer Zeile je Lerntag, die Wochenskizzen, eine einzige Aufgabenliste und die Arbeitsregeln. Unterlagen und Referenzen liegen in einem privaten Arbeitsordner mit täglicher Sicherung. Hier im Repo liegt der ausführbare Teil.

## Kadenz & Transparenz

Der Fokus liegt auf Substanz statt Sichtbarkeit: Die LinkedIn-Lernlog-Reihe pausiert, neue Commits erscheinen laufend hier.

## Kontakt

- LinkedIn: to come
- Website: to come
- E-Mail: to come

## Lizenz

[MIT License](./LICENSE). Notebooks, Notizen und Code sind frei verwendbar; PDFs von Dritten sind nicht im Repo.
