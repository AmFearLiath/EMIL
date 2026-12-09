# 01 – Produktvision und Anforderungen

## 1. Produktdefinition

EMIL ist eine zentrale, adaptive Haushaltsintelligenz. EMIL erfasst und verknüpft – stets im Rahmen ausdrücklich erteilter Berechtigungen – Informationen über den Haushalt, seine Bewohner, Räume, Geräte, Dienste, Ereignisse und Aufgaben.

EMIL beinhaltet einen persönlichen KI-Assistenten für den Haushalt. Dieser Assistent ist die natürliche, dialogorientierte und personalisierbare Schnittstelle zur Haushaltsintelligenz.

Die Plattform und der persönliche Assistent sind bewusst nicht dasselbe:

- **EMIL als Plattform:** Haushaltskontext, Gedächtnis, Berechtigungen, Planung, Koordination, KI-Routing, Skills und Integrationen.
- **Persönlicher Assistent:** Identität, Name, Stimme, Erscheinungsbild, Persönlichkeit und Dialog mit den Bewohnern.

## 2. Produktziel

EMIL soll den Alltag erleichtern, indem es Informationen verständlich macht, Abläufe organisiert, wiederkehrende Aufgaben übernimmt und innerhalb klar definierter Grenzen proaktiv handelt.

EMIL soll nicht bloß Befehle entgegennehmen. Es soll relevante Zusammenhänge erkennen und Aufgaben über längere Zeiträume verfolgen können. Proaktive Tätigkeiten müssen für Bewohner nachvollziehbar, steuerbar und widerrufbar sein.

## 3. Zielgruppen

- Private Haushalte mit unterschiedlichen Bewohner- und Berechtigungsmodellen.
- Unternehmen und gewerblich genutzte Umgebungen mit geeigneten Rollen- und Verwaltungsmodellen.

Die konkreten Produktvarianten und Unterschiede zwischen privaten und gewerblichen Installationen sind noch auszuarbeiten.

## 4. Kernfähigkeiten

### Kontext und Verständnis
- Haushaltsstruktur mit Bewohnern, Räumen, Geräten und Diensten abbilden.
- Informationen aus freigegebenen Quellen zusammenführen.
- Situationen und Beziehungen zwischen Ereignissen erkennen.
- Unsicherheiten kenntlich machen und bei Bedarf nachfragen.

### Persönlicher Assistent
- Natürliche Sprach- und Textinteraktion ermöglichen.
- Name, Stimme, Avatar und Persönlichkeit konfigurierbar machen.
- Unterschiedliche Interaktionskanäle unterstützen.
- Zuordnung zu Haushalt und Bewohnern konzeptionell ausarbeiten.

### Organisation und Aufgaben
- Erinnerungen, Termine und Aufgaben verwalten.
- Wiederkehrende Abläufe unterstützen.
- Delegierte Aufgaben über längere Zeit verfolgen.
- Bei relevanten Änderungen oder Problemen nach festgelegten Regeln informieren.

### Proaktive Unterstützung
- Auffälligkeiten erkennen und verständlich erklären.
- Vorschläge zur Verbesserung von Abläufen machen.
- Freigegebene Routineaufgaben selbstständig ausführen.
- Häufigkeit, Ruhezeiten, Autonomie und Benachrichtigung je Aufgabenbereich steuerbar machen.

### Erweiterbarkeit
- Skills und Integrationen modular ergänzen.
- Integrationen unabhängig voneinander aktivieren, konfigurieren und widerrufen.
- Home Assistant als eine mögliche Integration anbinden, ohne davon abhängig zu sein.

## 5. Nicht-Ziele

- EMIL ist keine bloße Kopie eines Sprachassistenten.
- EMIL ist keine reine Chat-Oberfläche.
- EMIL ist nicht mit Home Assistant gleichzusetzen.
- EMIL soll keine pauschale Cloud-Pflicht voraussetzen.
- EMIL soll keine unkontrollierte oder nicht nachvollziehbare Autonomie erhalten.

## 6. Qualitätsanforderungen

- Datenschutz und Datensparsamkeit.
- Verständliche und nachvollziehbare Aktionen.
- Verlässliche Rechteprüfung.
- Modularität und Austauschbarkeit.
- Ausfallsicherheit und kontrolliertes Degradieren bei nicht verfügbaren Modellen oder Integrationen.
- Barrierearme, natürliche Interaktion.
- Wartbarkeit, Testbarkeit und sichere Aktualisierbarkeit.

## 7. Offene Produktfragen

1. Ist der persönliche Assistent ein gemeinsames Haushaltsprofil oder kann jeder Bewohner einen eigenen Assistenten erhalten?
2. Wie interagieren Bewohner mit demselben Assistenten, ohne Identität und persönliche Daten zu vermischen?
3. Welche Fähigkeiten gehören zum EMIL-Kern und welche werden als Skills bereitgestellt?
4. Welche Aufgaben darf EMIL dauerhaft beobachten, und welche nur auf ausdrücklichen Auftrag?
5. Wie werden Vorschläge, Rückfragen, Delegationen und abgeschlossene Aufgaben sichtbar gemacht?
6. Welche Funktionen müssen bei Ausfall von Internet, Cloud-Modell oder einzelner Integration weiterlaufen?
