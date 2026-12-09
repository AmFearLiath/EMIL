# 01 – Produktvision und Anforderungen

## 1. Produktdefinition

EMIL ist eine zentrale, adaptive Haushaltsintelligenz. EMIL erfasst und verknüpft – stets im Rahmen ausdrücklich erteilter Berechtigungen – Informationen über den Haushalt, seine Bewohner, Räume, Geräte, Dienste, Ereignisse und Aufgaben.

EMIL beinhaltet einen gemeinsamen persönlichen KI-Assistenten für den Haushalt. Dieser Assistent ist die natürliche, dialogorientierte und personalisierbare Schnittstelle zur Haushaltsintelligenz.

Die Plattform und der persönliche Assistent sind bewusst nicht dasselbe:

- **EMIL als Plattform:** Haushaltskontext, Gedächtnis, Berechtigungen, Planung, Koordination, KI-Routing, Skills und Integrationen.
- **Persönlicher Hausassistent:** Eine gemeinsame Identität für den Haushalt mit konfigurierbarem Namen, Stimme, Erscheinungsbild und Charakter. Über ihn interagieren die Bewohner mit EMIL.
- **Bewohnerprofile:** Individuelle Identitäten, Rollen, Einstellungen, Berechtigungen und persönliche Informationsbereiche. Der gemeinsame Assistent passt seinen Kontext und seine Antworten an den jeweiligen Bewohner an.

Ein gemeinsamer Assistent bedeutet ausdrücklich nicht, dass alle Bewohner dieselben Informationen sehen oder dieselben Aktionen ausführen dürfen.

## 2. Produktziel

EMIL soll den Alltag erleichtern, indem es Informationen verständlich macht, Abläufe organisiert, wiederkehrende Aufgaben übernimmt und innerhalb klar definierter Grenzen proaktiv handelt.

EMIL soll nicht bloß Befehle entgegennehmen. Es soll relevante Zusammenhänge erkennen und Aufgaben über längere Zeiträume verfolgen können. Proaktive Tätigkeiten müssen für Bewohner nachvollziehbar, steuerbar und widerrufbar sein.

## 3. Zielgruppen

- Private Haushalte mit unterschiedlichen Bewohner- und Berechtigungsmodellen.
- Unternehmen und gewerblich genutzte Umgebungen mit geeigneten Rollen- und Verwaltungsmodellen.

Die konkreten Produktvarianten und Unterschiede zwischen privaten und gewerblichen Installationen sind noch auszuarbeiten.

## 4. Interaktions- und Bewohnermodell

### Ein gemeinsamer Hausassistent
- Ein Haushalt besitzt zunächst einen gemeinsamen persönlichen Hausassistenten mit einer einheitlichen, konfigurierbaren Identität und Persönlichkeit.
- Die Bewohner sprechen über unterschiedliche Kanäle mit derselben Assistenteninstanz, beispielsweise über Sprachsatelliten, Smartphone, PC oder Display.
- Der Assistent kann Bewohner individuell ansprechen und deren freigegebene Einstellungen und Präferenzen berücksichtigen.

### Individuelle Bewohnerkontexte
- EMIL muss erkennen beziehungsweise feststellen können, welcher Bewohner eine Anfrage stellt.
- Jeder Bewohner erhält ein eigenes Profil mit individuellen Rechten und Einstellungen.
- Private Informationen, persönliche Gespräche und persönliche Aufgaben dürfen nicht automatisch zu gemeinsamem Haushaltswissen werden.
- Gemeinsame Haushaltsinformationen und persönliche Datenbereiche müssen getrennt verwaltet werden.
- Unsichere Identitätserkennung darf nicht zu Zugriff auf geschützte Informationen oder kritischen Aktionen führen. Bei Bedarf ist eine zusätzliche Authentifizierung erforderlich.

### Gäste und temporäre Nutzer
- Gäste erhalten standardmäßig keinen Zugriff auf persönliche Bewohnerdaten.
- Temporäre Zugänge müssen ausdrücklich erteilt, eingeschränkt und wieder entzogen werden können.
- Umfang und Dauer von Gastberechtigungen sind konfigurierbar.

## 5. Kernfähigkeiten

### Kontext und Verständnis
- Haushaltsstruktur mit Bewohnern, Räumen, Geräten und Diensten abbilden.
- Informationen aus freigegebenen Quellen zusammenführen.
- Situationen und Beziehungen zwischen Ereignissen erkennen.
- Unsicherheiten kenntlich machen und bei Bedarf nachfragen.

### Persönlicher Assistent
- Natürliche Sprach- und Textinteraktion ermöglichen.
- Name, Stimme, Avatar und Persönlichkeit konfigurierbar machen.
- Unterschiedliche Interaktionskanäle unterstützen.
- Gemeinsame Assistentenidentität mit individuellen Bewohnerkontexten verbinden.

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

## 6. Nicht-Ziele

- EMIL ist keine bloße Kopie eines Sprachassistenten.
- EMIL ist keine reine Chat-Oberfläche.
- EMIL ist nicht mit Home Assistant gleichzusetzen.
- EMIL soll keine pauschale Cloud-Pflicht voraussetzen.
- EMIL soll keine unkontrollierte oder nicht nachvollziehbare Autonomie erhalten.

## 7. Qualitätsanforderungen

- Datenschutz und Datensparsamkeit.
- Verständliche und nachvollziehbare Aktionen.
- Verlässliche Rechteprüfung.
- Modularität und Austauschbarkeit.
- Ausfallsicherheit und kontrolliertes Degradieren bei nicht verfügbaren Modellen oder Integrationen.
- Barrierearme, natürliche Interaktion.
- Wartbarkeit, Testbarkeit und sichere Aktualisierbarkeit.

## 8. Offene Produktfragen

1. Wie wird die Identität eines sprechenden Bewohners zuverlässig festgestellt?
2. Welche Informationen dürfen zum gemeinsamen Haushaltswissen gehören und welche müssen strikt privat bleiben?
3. Welche Fähigkeiten gehören zum EMIL-Kern und welche werden als Skills bereitgestellt?
4. Welche Aufgaben darf EMIL dauerhaft beobachten, und welche nur auf ausdrücklichen Auftrag?
5. Wie werden Vorschläge, Rückfragen, Delegationen und abgeschlossene Aufgaben sichtbar gemacht?
6. Welche Funktionen müssen bei Ausfall von Internet, Cloud-Modell oder einzelner Integration weiterlaufen?
