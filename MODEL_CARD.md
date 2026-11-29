# Model Card — Credit Scoring (German Credit)

Stand: 25.11.2026 · Lernprojekt von Alp Dalkilic · Notebooks: [`notebooks/credid_scoring_v1.ipynb`](./notebooks/credid_scoring_v1.ipynb), [`notebooks/NN_exercise.ipynb`](./notebooks/NN_exercise.ipynb)

Eine model card ist der Beipackzettel eines Modells: wofür es gebaut wurde, womit es gelernt hat, wie gut es ist und wofür man es nicht verwenden darf.

## 1 · Model

Logistic regression (scikit-learn, `LogisticRegression(max_iter=1000)`), 62 parameters. Sie schätzt für einen Kreditantrag die probability of default. Ob daraus eine Ablehnung wird, entscheidet eine threshold, die nicht Teil des Modells ist.

## 2 · Intended use und out-of-scope use

**Intended use:** zeigen, wie ein Antragsscoring von den Rohdaten bis zur evaluation in Euro aufgebaut wird.

**Out-of-scope use:** nicht für echte Kreditentscheidungen; nicht für andere Länder, Zeiträume oder Produkte als im dataset; keine Wirtschaftlichkeitsrechnung für ein Portfolio.

## 3 · Data

German Credit (OpenML „credit-g", Version 1): 1 000 **vergebene** Konsumentenkredite, Deutschland, 1990er, 20 features, default rate 30 %. Training set 700 Kredite, test set 300 Kredite, gleiche default rate in beiden (stratified train-test split). Abgelehnte Anträge und das Einkommen fehlen im dataset.

## 4 · Preprocessing (gehört zum Modell)

Kategorien werden per one-hot encoding in dummy columns umgewandelt (aus 20 features werden 61 Spalten); die 7 numeric columns werden standardisiert, und zwar nur mit mean und standard deviation aus dem training set. Ohne dieselbe Spaltenreihenfolge und dieselbe standardization läuft das Modell fehlerfrei und liefert Unsinn.

## 5 · Evaluation auf dem test set (300 Kredite, 90 defaults, threshold 0,5)

| Metric | Wert | Lesart |
| --- | --- | --- |
| Accuracy | 235 von 300 = 78 % | baseline „alle genehmigen": 70 % |
| Recall | 48 von 90 = 53 % | 42 defaults werden übersehen (false negatives) |
| Precision | 48 von 71 = 68 % | zwei von drei Warnungen stimmen |
| False positives | 23 von 210 | zu Unrecht abgelehnte gute Kunden, kosten entgangenen Ertrag |
| Vermiedener Verlust | 203 221 von 342 124 EUR = 59 % weniger | gegenüber der baseline „alle genehmigen" |
| Brier score | 0,157 | ohne Modell (immer 30 % vorhersagen): 0,21 |

Annahme hinter den Euro-Werten: Verlust je default = 85 % des Kreditbetrags (recovery rate 15 %), default am ersten Tag, keine Tilgung.

**Calibration auf dem test set** (300 Kredite nach predicted probability sortiert, 5 Gruppen zu je 60):

| Gruppe | Mean predicted probability | Actual default rate | Abweichung |
| --- | --- | --- | --- |
| 1 | 4,0 % | 8,3 % | −4,4 Punkte |
| 2 | 11,8 % | 10,0 % | +1,8 Punkte |
| 3 | 23,4 % | 23,3 % | +0,1 Punkte |
| 4 | 42,9 % | 38,3 % | +4,6 Punkte |
| 5 | 69,2 % | 70,0 % | −0,8 Punkte |

In einer Gruppe von 60 macht ein einzelner Kredit 1,7 Prozentpunkte aus. Die Tabelle zeigt keine grobe miscalibration, erlaubt aber keine feinere Aussage.

## 6 · Model selection

| Modell | Parameters | Accuracy training set | Accuracy test set |
| --- | --- | --- | --- |
| Baseline „alle genehmigen" (kein Modell) | 0 | — | 70 % |
| Logistic regression | 62 | 79 % | 78 % |
| Neural network 61 → 4 → 1 | 253 | 88 % | 71 % |

Das neural network hat das training set im Wesentlichen auswendig gelernt (overfitting). Die logistic regression verliert vom training set zum test set nur rund einen Punkt, ist auf neuen Daten genauer, und ihre weights lassen sich je feature nachvollziehen.

## 7 · Limitations

1. **Nicht repräsentativ:** default rate 30 % statt eines niedrigen einstelligen Werts in echten Portfolios.
2. **Calibration gilt nur innerhalb des dataset:** Auf dem test set weichen predicted probability und actual default rate höchstens 4,6 Prozentpunkte ab (Abschnitt 5). Die Werte sind aber auf eine default rate von 30 % geeicht. In einem Portfolio mit niedrigerer default rate überschätzen sie das Risiko systematisch (Beispiel 3 %: aus 40 % werden rund 5 %) und müssen vor jeder Verwendung umgerechnet oder an echten Daten neu kalibriert werden.
3. **Selection bias:** Das dataset enthält nur vergebene Kredite. „Kein Girokonto" und „kritische Kredithistorie" erscheinen als sicher, weil solche Kunden streng geprüft wurden. Das Modell beschreibt die alte Kreditpolitik, nicht das Risiko des features.
4. **Kleines test set:** Bei 90 defaults verschiebt ein einzelner Fall den recall um gut einen Prozentpunkt.
5. **Wirtschaftlichkeit:** Bei 5 % Marge und 85 % Verlust im default trägt sich ein Kredit nur bis etwa 11 % probability of default. Bei 30 % ist jedes Portfolio negativ; die Euro-Rechnung zeigt die Mechanik, keine Wirtschaftlichkeit.
6. **Personal features:** siehe Abschnitt 8.

## 8 · Regulatorische Einordnung nach dem EU AI Act

| Punkt | Eintrag |
| --- | --- |
| Geltung heute | Lernprojekt auf einem öffentlichen Übungs-dataset. Nicht in Verkehr gebracht, nicht in Betrieb genommen. Forschung, Tests und Entwicklung vor dem Einsatz sind vom EU AI Act ausgenommen (Artikel 2 Absatz 8). |
| Intended purpose | Veranschaulichung eines Vorgehens. Ausdrücklich nicht für echte Kreditentscheidungen bestimmt. |
| Risk level bei echtem Einsatz | High-risk AI system, weil die Kreditwürdigkeitsprüfung natürlicher Personen ausdrücklich in Annex III genannt ist (Nummer 5 Buchstabe b, über Artikel 6 Absatz 2). Die Ausnahme nach Artikel 6 Absatz 3 greift nicht, weil das Modell ein profiling vornimmt. |
| Rollen bei echtem Einsatz | Provider: wer das Modell unter eigenem Namen in Betrieb nimmt, bei Eigenentwicklung die Bank. Deployer: die einsetzende Bank. |
| Lücken zu den provider obligations | Altes dataset, heute nicht mehr repräsentativ · kein bias audit (Prüfung auf Benachteiligung) · kein logging · human oversight nicht gestaltet · kein risk management und quality management system · kein conformity assessment. Vorhanden: intended use und limitations beschrieben, accuracy gemessen, Ergebnisse reproduzierbar. |
| Deployer obligations | Nutzung nach Anleitung, human oversight durch geschulte Personen mit Befugnis zum Übersteuern, Information der Antragsteller, fundamental rights impact assessment vor dem ersten Einsatz, Erläuterung auf Verlangen. |
| Personal features | Das Modell verwendet persönliche features aus dem dataset: Alter, Geschlecht und Familienstand (eine kombinierte Spalte), Zahl der Unterhaltsberechtigten und die Angabe „ausländischer Arbeitnehmer". Alle gehen in die probability of default ein. Am stärksten wirkt „ausländischer Arbeitnehmer" (weight +0,65, eines der größeren im Modell, gestützt auf nur 37 Vergleichsfälle); Geschlecht und Familienstand verschieben den Score um bis zu 0,7 zwischen zwei Gruppen. Vor einem echten Einsatz wäre rechtlich zu prüfen, ob diese features verwendet werden dürfen. Ob das Modell Gruppen im Ergebnis unterschiedlich behandelt, ist nicht untersucht; dafür fehlt der Vergleich von Ablehnungs- und Fehlerquoten je Gruppe. |
| Frist | Pflichten für high-risk AI systems nach Annex III ab 02.12.2027 (nach dem Digital Omnibus). |
| Stand der Einordnung | 25.11.2026. Fachliche Einordnung, keine Rechtsberatung. |

**Vor einem echten Einsatz außerdem:** eigene, aktuelle Portfoliodaten einschließlich abgelehnter Anträge · independent validation · monitoring in production · menschliche Letztentscheidung mit begründbarer Ablehnung.

## 9 · Reproducibility

[`requirements.txt`](./requirements.txt) · train-test split mit `random_state=42` · neural network mit `tf.keras.utils.set_random_seed(42)` · Notebooks `credid_scoring_v1.ipynb` und `NN_exercise.ipynb`.
