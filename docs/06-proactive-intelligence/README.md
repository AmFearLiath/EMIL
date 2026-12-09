# 06 – Proaktive Intelligenz

Dieses Kapitel beschreibt, wie EMIL relevante Situationen erkennt, Bewohner rechtzeitig informiert, Vorschläge macht und ausdrücklich delegierte Aufgaben selbstständig ausführt.

Proaktivität ist eine kontrollierte Fähigkeit der EMIL-Plattform. Sie entsteht aus freigegebenem Kontext, autorisierten Datenquellen, klaren Regeln und begrenzten Handlungsmöglichkeiten. Sie ist keine freie Eigeninitiative eines Sprachmodells.

## 1. Leitprinzip: Mitdenken, ohne die Kontrolle zu übernehmen

EMIL soll nicht nur auf einzelne Befehle reagieren. Er soll – wenn Bewohner dies erlauben – Zusammenhänge über Zeit erkennen und auf relevante Veränderungen aufmerksam machen.

Dabei gelten folgende Grundsätze:
- Proaktivität ist standardmäßig zurückhaltend und wird schrittweise freigegeben.
- Jede Überwachung benötigt einen klaren Zweck und eine autorisierte Datenquelle.
- Beobachten, informieren, vorschlagen und handeln sind unterschiedliche Berechtigungen.
- Eine Erlaubnis gilt nur für den beschriebenen Umfang, nicht pauschal für ähnliche Aufgaben.
- Unklare Anweisungen führen zu einer Rückfrage, nicht zu einer weitreichenden Interpretation.
- Autonomie ist je Aufgabenbereich, Haushalt und – soweit sinnvoll – Bewohner konfigurierbar.
- Kritische Aktionen benötigen unabhängig von der Autonomiestufe zusätzliche Schutzmechanismen.
- Jede aktive Delegation ist sichtbar, nachvollziehbar, begrenzt und widerrufbar.
- EMIL muss erklären können, warum er tätig geworden ist und auf welcher Freigabe dies beruht.
- Bewohner können proaktive Hinweise reduzieren, pausieren oder vollständig deaktivieren.

**EMIL soll aufmerksam sein, nicht aufdringlich. Selbstständigkeit ist eine erteilte Befugnis, kein Eigenrecht der KI.**

## 2. Was bedeutet proaktive Intelligenz?

Proaktive Intelligenz besteht aus mehreren getrennten Fähigkeiten:

### 2.1 Erkennen
EMIL verarbeitet freigegebene Ereignisse, Messwerte, Zeitpläne und Aufgabenstände und erkennt relevante Veränderungen oder Abweichungen.

### 2.2 Einordnen
EMIL bewertet, ob ein Ereignis für den Haushalt oder einen bestimmten Bewohner relevant ist. Dabei berücksichtigt er Aktualität, Datenqualität, Kontext und mögliche Fehlalarme.

### 2.3 Informieren
EMIL weist auf einen Zustand hin, ohne bereits eine Handlung vorzunehmen.

### 2.4 Vorschlagen
EMIL empfiehlt eine mögliche Maßnahme. Die Entscheidung bleibt beim Bewohner.

### 2.5 Delegiert handeln
EMIL führt eine vorher ausdrücklich freigegebene Routine innerhalb festgelegter Grenzen aus.

### 2.6 Nachverfolgen
EMIL überprüft, ob eine delegierte Aufgabe erfolgreich war, ob eine Ausnahme eingetreten ist und ob ein Bewohner informiert werden muss.

Diese Fähigkeiten dürfen nicht zu einer einzigen allgemeinen „Autonomie“-Berechtigung zusammengefasst werden.

## 3. Autonomiestufen

Als verständliches Benutzermodell werden fünf Stufen vorgeschlagen. Sie sind zunächst ein Konzept und noch keine bestätigten Produkt- oder API-Entscheidungen.

| Stufe | Bezeichnung | Erlaubtes Verhalten |
|---|---|---|
| 0 | Reaktiv | EMIL reagiert nur auf direkte Anfragen und Aufträge |
| 1 | Aufmerksam | EMIL darf freigegebene Zustände beobachten und relevante Auffälligkeiten melden |
| 2 | Beratend | EMIL darf zusätzlich Vorschläge und Handlungsempfehlungen machen |
| 3 | Delegiert | EMIL darf ausdrücklich freigegebene Routinen innerhalb definierter Grenzen selbst ausführen |
| 4 | Erweitert delegiert | EMIL darf innerhalb eines eng definierten Aufgabenbereichs Abläufe koordinieren, Ausnahmen behandeln und Folgeaktionen ausführen |

Stufe 4 ist keine allgemeine Vollmacht. Sie gilt ausschließlich für konkret definierte Aufgaben, Bedingungen, Systeme und Aktionsgrenzen. Es gibt keine Autonomiestufe, die Identitätsprüfung, Datenschutzregeln, Sicherheitsrichtlinien oder kritische Bestätigungen außer Kraft setzt.

### Autonomie getrennt nach Aufgabenbereich

Ein Haushalt kann beispielsweise festlegen:
- Energieverbrauch: Stufe 2;
- Raumklima: Stufe 3 für freigegebene Komfortregeln;
- Beleuchtung: Stufe 3 innerhalb bestimmter Räume und Zeitfenster;
- Einkaufsvorschläge: Stufe 2, aber keine Bestellung;
- Zutritt und Türsteuerung: keine selbstständige Freigabe;
- Sicherheits- und Alarmfunktionen: ausschließlich nach gesondertem Sicherheitskonzept.

Die Beispiele sind Veranschaulichungen, keine voreingestellten Produktberechtigungen.

## 4. Delegation: Aus einer Aussage wird eine kontrollierte Befugnis

Natürliche Anweisungen wie „Darum musst du dich künftig selbst kümmern“ sollen verstanden werden. EMIL darf daraus jedoch nicht direkt eine unbegrenzte Dauerberechtigung ableiten.

Eine Delegation muss in eine strukturierte Regel überführt werden.

### 4.1 Bestandteile einer Delegation

Jede Delegation beschreibt mindestens:

- **Aufgabe:** Was soll EMIL übernehmen?
- **Zweck:** Welches Ergebnis soll erreicht werden?
- **Geltungsbereich:** Haushalt, Bewohner, Räume, Geräte oder Dienste.
- **Datenquellen:** Welche Informationen darf EMIL dafür verwenden?
- **Auslöser:** Welches Ereignis oder welche Bedingung startet den Vorgang?
- **Bedingungen:** Wann darf EMIL handeln und wann nicht?
- **Aktionen:** Welche konkreten Handlungen sind erlaubt?
- **Grenzen:** Welche Werte, Häufigkeiten, Kosten oder Auswirkungen sind maximal zulässig?
- **Ausnahmen:** In welchen Fällen muss EMIL stoppen oder nachfragen?
- **Bestätigung:** Welche Schritte benötigen eine erneute Freigabe?
- **Benachrichtigung:** Wen informiert EMIL, über welchen Kanal und wann?
- **Gültigkeit:** Ab wann und bis wann gilt die Regel?
- **Widerruf:** Wie kann die Delegation pausiert oder beendet werden?

### 4.2 Ablauf der Einrichtung

1. EMIL erkennt eine mögliche Delegationsanweisung.
2. EMIL formuliert die verstandene Aufgabe in normaler Sprache.
3. Fehlende Angaben und mögliche Auswirkungen werden geklärt.
4. EMIL schlägt einen konkreten Umfang und passende Grenzen vor.
5. Die berechtigte Person prüft die Zusammenfassung.
6. Die Person bestätigt die Delegation ausdrücklich.
7. EMIL legt eine versionierte, maschinenlesbare Regel an.
8. Die Policy-Schicht prüft bei jeder Ausführung erneut, ob die Delegation gültig ist.
9. EMIL protokolliert Ausführung, Ergebnis und gegebenenfalls Abweichungen.

Eine mündliche Aussage kann eine Delegation anstoßen. Bei relevanten oder sensiblen Berechtigungen muss die Bestätigung über einen dafür zugelassenen Interaktions- und Authentifizierungspfad erfolgen.

### 4.3 Beispiel

Bewohner: „EMIL, kümmere dich künftig selbst um die Beleuchtung im Wohnzimmer am Abend.“

EMIL sollte nicht einfach eine allgemeine Lichtsteuerung aktivieren. Er könnte stattdessen klären:

- In welchem Zeitfenster gilt „am Abend“?
- Welche Lampen oder Lichtgruppen sind umfasst?
- Welche Helligkeits- und Farbgrenzen gelten?
- Soll EMIL nur einschalten und dimmen oder auch ausschalten?
- Was passiert, wenn Gäste anwesend sind?
- Gibt es Ruhezeiten oder Ausnahmen?
- Soll EMIL Änderungen melden oder nur bei Problemen informieren?

Erst nach der Bestätigung entsteht eine begrenzte Routine.

## 5. Regel- und Aufgabenmodell

Proaktive Tätigkeiten werden als verwaltete Regeln und Aufgaben modelliert.

### Regel

Eine Regel beschreibt eine dauerhafte oder zeitlich begrenzte Vereinbarung:
- Auslöser und Bedingungen;
- erlaubte Aktionen;
- Grenzen und Ausnahmen;
- Geltungsbereich;
- Verantwortlicher und Freigabe;
- Status und Version.

### Aufgabe

Eine Aufgabe ist eine konkrete Ausführung oder ein Vorgang:
- Bezug zur auslösenden Regel;
- Start- und Endzeit;
- verwendete Datenquellen;
- ausgeführte Schritte;
- Ergebnis und Fehler;
- erforderliche Rückfragen;
- Benachrichtigungsstatus.

### Regelzustände

Vorgeschlagene Zustände:
- Entwurf;
- Bestätigung ausstehend;
- Aktiv;
- Pausiert;
- Blockiert;
- Abgelaufen;
- Widerrufen;
- Fehlerhaft.

Eine Änderung an Umfang, Datenquelle oder Aktionsrechten erzeugt eine neue Regelversion und kann eine erneute Bestätigung erfordern.

## 6. Ereignisse, Auslöser und Überwachung

EMIL kann proaktive Vorgänge durch unterschiedliche Auslöser starten:

- Zeit- und Kalenderereignisse;
- Zustandsänderungen von Geräten;
- Messwertänderungen;
- wiederkehrende Aufgaben;
- Fristen und ausstehende Rückmeldungen;
- Statusänderungen in freigegebenen Diensten;
- vom Bewohner ausdrücklich angeforderte Beobachtung;
- Fehler oder Ausfälle einer Integration.

### Ereignisverarbeitung

Ein Ereignis wird nicht automatisch zu einer Aktion.

1. Quelle und technische Integrität prüfen.
2. Haushalt und betroffene Ressourcen bestimmen.
3. Ereignis normalisieren und zeitlich einordnen.
4. Gültige Regeln für diesen Bereich suchen.
5. Berechtigungen und Regelbedingungen prüfen.
6. Relevanz und mögliche Auswirkungen bewerten.
7. Entscheiden: ignorieren, beobachten, informieren, vorschlagen oder delegiert handeln.
8. Ergebnis und gegebenenfalls Folgeaufgaben protokollieren.

### Datenqualität und Fehlalarme

EMIL muss berücksichtigen:
- Sensorwerte können fehlerhaft oder veraltet sein.
- Integrationen können ausfallen oder falsche Zustände melden.
- Mehrere Ereignisse können dieselbe Ursache haben.
- Ein einmaliger Ausreißer ist nicht zwingend ein Problem.
- Bei widersprüchlichen Daten darf EMIL keine weitreichende Aktion auf unsicherer Grundlage ausführen.

Für kritische Entscheidungen sind Mindestanforderungen an Aktualität, Plausibilität und Bestätigung der Datenquelle festzulegen.

## 7. Benachrichtigungen und Aufmerksamkeit

Proaktive Intelligenz darf nicht zu einer permanenten Unterbrechung werden.

Konfigurierbare Parameter:
- bevorzugter Kanal;
- Dringlichkeit und Priorität;
- Ruhezeiten;
- maximale Häufigkeit;
- Zusammenfassung ähnlicher Hinweise;
- Wiederholungsintervall;
- Eskalationsweg;
- Empfänger und Sichtbarkeit;
- Verhalten bei Nichtbeachtung.

### Prioritätsmodell

| Priorität | Bedeutung | Beispielverhalten |
|---|---|---|
| Informativ | Kein unmittelbarer Handlungsbedarf | In einer Tagesübersicht anzeigen |
| Normal | Relevanter Hinweis | Bei passender Gelegenheit informieren |
| Wichtig | Zeitnahe Aufmerksamkeit sinnvoll | Aktive Benachrichtigung gemäß Einstellungen |
| Kritisch | Mögliche Gefahr oder erhebliche Störung | Gesonderter Alarm- und Eskalationspfad |

Die tatsächliche Einstufung kritischer Ereignisse muss durch definierte Regeln und verlässliche technische Signale gestützt werden. Ein Sprachmodell allein darf keine sicherheitskritische Alarmentscheidung treffen.

### Ruhezeiten

- Normale Hinweise werden während Ruhezeiten zurückgestellt oder gesammelt.
- Kritische Meldungen folgen einem separat konfigurierten Sicherheitskonzept.
- Wiederholte Hinweise werden zusammengefasst.
- Ein abgelehnter Vorschlag darf nicht unmittelbar in unveränderter Form erneut erscheinen.
- Bewohner können einzelne Hinweisarten dauerhaft deaktivieren.

## 8. Umgang mit Rückfragen und Nichtreaktion

EMIL muss wissen, wann er selbst entscheiden darf und wann er eine Antwort benötigt.

### Rückfrage erforderlich

- Umfang einer Delegation ist unklar.
- Mehrere mögliche Aktionen haben deutlich unterschiedliche Folgen.
- Eine Grenze oder Ausnahme fehlt.
- Datenlage ist widersprüchlich.
- Eine neue Aktion liegt außerhalb der bestehenden Freigabe.
- Eine Regel ist abgelaufen oder ihre Voraussetzungen haben sich wesentlich geändert.

### Keine Antwort erhalten

Nichtreaktion ist keine Zustimmung.

Je nach Aufgabe:
- Vorgang pausieren;
- ungefährliche Alternative anbieten;
- Hinweis einmalig oder gemäß Regel erneut senden;
- Aufgabe als offen markieren;
- bei festgelegten Eskalationsregeln eine autorisierte Person informieren.

EMIL darf eine ausbleibende Antwort nicht als Erlaubnis interpretieren, den Aktionsumfang zu erweitern.

## 9. Aktionsrisiko und Schutzgrenzen

Autonomie und Risiko müssen getrennt bewertet werden. Auch eine häufig ausgeführte Routine kann plötzlich eine kritische Wirkung haben.

### Vorgeschlagene Risikoklassen

| Klasse | Beschreibung | Grundverhalten |
|---|---|---|
| R0 – Rein informativ | Lesen und Anzeigen freigegebener Informationen | Im Berechtigungskontext möglich |
| R1 – Geringe Auswirkung | Reversible Komfortänderung mit begrenzter Wirkung | Delegation mit klaren Grenzen möglich |
| R2 – Spürbare Auswirkung | Relevante Änderung von Komfort, Ressourcen oder Abläufen | Explizite Delegation und nachvollziehbare Regeln |
| R3 – Hohe Auswirkung | Finanzielle, sicherheitsrelevante oder schwer umkehrbare Folgen | Zusätzliche Bestätigung und gegebenenfalls starke Authentifizierung |
| R4 – Kritisch | Zutritt, Gefahrenabwehr, Schutzfunktionen oder andere besonders kritische Vorgänge | Separates Sicherheitskonzept; keine allgemeine autonome Freigabe |

Die endgültige Risikoeinstufung ist fachlich pro Aktion und Integration festzulegen. Eine einfache Einteilung nach Gerätetyp reicht nicht aus.

### Unveränderliche Schutzgrenzen

Keine Autonomiestufe darf:
- Benutzerrechte erweitern;
- neue Personen authentifizieren oder freischalten;
- Sicherheits- oder Datenschutzrichtlinien ändern;
- Skills selbstständig installieren oder aktivieren;
- Geheimnisse oder Zugangsdaten offenlegen;
- kritische Schutzfunktionen deaktivieren;
- Bestätigungs- oder Authentifizierungsanforderungen umgehen;
- außerhalb des freigegebenen Haushalts- oder Mandantenbereichs handeln.

## 10. Stoppen, Pausieren und Widerrufen

Bewohner müssen jederzeit die Kontrolle zurückerlangen können.

Mögliche Steuerbefehle:
- „Stopp, sofort.“
- „Pausiere diese Aufgabe.“
- „Kümmere dich darum heute nicht.“
- „Diese Regel soll nicht mehr gelten.“
- „Zeig mir, was du aktuell selbstständig erledigst.“

### Anforderungen

- Ein Stop-Befehl unterbricht laufende, noch abbrechbare Aktionen.
- Bereits ausgelöste externe Vorgänge werden nicht als rückgängig gemacht dargestellt.
- Eine pausierte Regel startet nicht selbstständig wieder.
- Ein Widerruf entzieht zukünftige Ausführungsrechte.
- Bereits geplante Folgeaktionen werden neu geprüft und gegebenenfalls verworfen.
- Der Status wird auf allen verbundenen Clients konsistent angezeigt.
- Bei sicherheitskritischen Vorgängen muss EMIL erklären, welche Wirkung bereits eingetreten ist und welche Schritte nicht mehr rückgängig gemacht werden können.

## 11. Transparenz und Nachvollziehbarkeit

EMIL benötigt eine zentrale Übersicht für aktive proaktive Tätigkeiten.

Bewohner sollen erkennen können:
- welche Regeln aktiv sind;
- wer sie erstellt und bestätigt hat;
- welche Datenquellen verwendet werden;
- welche Aktionen erlaubt sind;
- wann die Regel zuletzt ausgeführt wurde;
- welche Ergebnisse und Fehler aufgetreten sind;
- welche Grenzen und Ausnahmen gelten;
- wann die Regel abläuft;
- wie sie pausiert oder widerrufen werden kann.

### Erklärung einer Aktion

Nach einer selbstständigen Aktion soll EMIL auf Nachfrage verständlich erklären:
- welches Ereignis den Vorgang ausgelöst hat;
- welche Regel angewendet wurde;
- welche Berechtigung die Ausführung erlaubt hat;
- welche Daten verwendet wurden;
- was konkret ausgeführt wurde;
- welches Ergebnis festgestellt wurde.

Die Erklärung muss auf tatsächlichen Ereignis- und Auditdaten beruhen, nicht auf einer nachträglich erfundenen Begründung des Sprachmodells.

## 12. Technische Architektur

Proaktive Intelligenz wird als kontrollierte Verarbeitungskette innerhalb von EMIL Core umgesetzt.

### Logische Komponenten

1. **Event Ingestion:** Nimmt Ereignisse aus autorisierten Quellen entgegen.
2. **Event Normalizer:** Vereinheitlicht Formate, Zeitbezug und Quellenmetadaten.
3. **Rule Engine:** Prüft aktive Regeln und Bedingungen.
4. **Context Evaluator:** Ergänzt zulässigen Kontext und bewertet Datenqualität.
5. **Policy and Risk Gate:** Prüft Berechtigungen, Risiko und notwendige Bestätigung.
6. **Task Orchestrator:** Erstellt und verfolgt konkrete Aufgaben.
7. **Action Dispatcher:** Übergibt freigegebene Aktionen an Skills und Integrationen.
8. **Notification Manager:** Steuert Kanäle, Ruhezeiten, Häufigkeit und Eskalationen.
9. **Delegation Manager:** Verwaltet Freigaben, Versionen, Ablauf und Widerruf.
10. **Audit and History:** Dokumentiert Regelentscheidungen und Ausführungen datensparsam.

### Grober Ablauf

~~~mermaid
flowchart TD
    A[Autorisierte Ereignisquelle] --> B[Event Ingestion und Normalisierung]
    B --> C[Aktive Regeln ermitteln]
    C --> D[Kontext und Datenqualität prüfen]
    D --> E[Policy- und Risikoprüfung]
    E --> F{Erlaubte Reaktion?}
    F -->|Ignorieren| G[Beobachtung beenden]
    F -->|Hinweis| H[Benachrichtigung]
    F -->|Vorschlag| I[Bewohner um Entscheidung bitten]
    F -->|Delegierte Aktion| J[Action Dispatcher]
    F -->|Unklar / nicht erlaubt| K[Stoppen oder Rückfrage]
    J --> L[Ergebnis prüfen]
    L --> M[Aufgabe und Audit aktualisieren]
    H --> M
    I --> M
    K --> M
~~~

Die Rule Engine darf keine beliebigen Modelltexte als ausführbare Regeln interpretieren. Regeln müssen validiert, versioniert und in einem kontrollierten Format gespeichert sein.

## 13. Zusammenspiel mit den übrigen EMIL-Komponenten

- **Conversation Orchestrator:** Nimmt natürliche Delegationsanweisungen entgegen und klärt Rückfragen.
- **Memory Services:** Stellen freigegebene Präferenzen, bestätigte Routinen und relevante Ereignisse bereit.
- **Policy Layer:** Prüft bei jeder Ausführung Identität, Datenzugriff und Aktionsrechte.
- **AI Router:** Kann bei Bedarf Analyse oder Erklärung unterstützen, besitzt aber keine Aktionsvollmacht.
- **Skills und Integrationen:** Führen ausschließlich autorisierte, validierte Aktionen aus.
- **Benutzeroberfläche:** Zeigt Regeln, Status, Bestätigungen, Ergebnisse und Widerrufsmöglichkeiten.
- **Audit:** Dokumentiert Entscheidungen und Ergebnisse nachvollziehbar.

Proaktive Intelligenz ist damit eine Koordinationsfähigkeit von EMIL. Sie ersetzt weder die Integrationen noch deren eigene Sicherheitsmechanismen.

## 14. Vorschlag für den ersten Prototyp

Der erste Prototyp soll den Weg von einem Ereignis bis zu einer kontrollierten Reaktion zeigen. Er soll noch keine riskanten Smart-Home-Aktionen ausführen.

Umfang:
1. Eine einfache, autorisierte Ereignisquelle anbinden.
2. Eine Regel mit Auslöser, Bedingung und Gültigkeit anlegen.
3. Eine natürliche Delegationsanweisung in eine strukturierte Regel überführen.
4. Regelumfang verständlich anzeigen und ausdrücklich bestätigen lassen.
5. Eine harmlose Testaktion oder Simulation ausführen.
6. Eine Regel pausieren und widerrufen können.
7. Ruhezeiten und Benachrichtigungshäufigkeit berücksichtigen.
8. Eine Aufgabe mit Status und Ergebnis verfolgen.
9. Nachweisen, dass Nichtreaktion keine Zustimmung darstellt.
10. Nachweisen, dass eine Regel außerhalb ihres Geltungsbereichs keine Aktion auslösen kann.

Noch nicht Bestandteil:
- autonome Zutritts- oder Alarmsteuerung;
- Finanztransaktionen oder Bestellungen;
- selbstständige Änderung von Sicherheitskonfigurationen;
- unbegrenzte Agentenschleifen;
- selbstständige Installation oder Aktivierung von Skills;
- unkontrolliertes Lernen neuer Aktionsrechte.

## 15. Abnahmekriterien

Der Prototyp gilt als erfolgreich, wenn:
- eine Regel einen klaren Geltungsbereich und eine verantwortliche Freigabe besitzt;
- eine natürliche Delegationsanweisung nicht ohne Bestätigung aktiviert wird;
- Regelbedingungen deterministisch geprüft werden;
- nur freigegebene Aktionen ausgeführt werden;
- eine Aktion außerhalb des Umfangs blockiert wird;
- Nichtreaktion nicht als Zustimmung zählt;
- Pausieren und Widerrufen zukünftige Ausführungen zuverlässig verhindern;
- Ruhezeiten und Benachrichtigungsgrenzen eingehalten werden;
- Ausführung und Ergebnis nachvollziehbar sind;
- ein Modell weder Regeln noch Rechte eigenständig erweitern kann.

## 16. Technologie-Kandidaten – noch keine Festlegung

| Bereich | Möglicher Ansatz | Zu prüfende Kriterien |
|---|---|---|
| Ereignisverarbeitung | Interne Event-Queue | Reihenfolge, Wiederholung, Ausfallsicherheit |
| Regelwerk | Deklarative, versionierte Regeln | Determinismus, Testbarkeit, sichere Grenzen |
| Zeitplanung | Persistenter Scheduler | Neustartverhalten, Zeitzonen, Sommerzeit |
| Aufgabensteuerung | Task Orchestrator | Status, Abbruch, Idempotenz |
| Benachrichtigung | Zentraler Notification Manager | Kanäle, Ruhezeiten, Deduplizierung |
| Integrationen | Vorhandene Skill-Schnittstellen | Least Privilege, Aktionsvalidierung |
| Audit | Strukturierte Ereignisprotokolle | Datenminimierung, Nachvollziehbarkeit |

Die konkrete Bibliothek oder Plattform wird erst nach einem Machbarkeitstest ausgewählt. Eine autonome Agentenbibliothek ist keine Voraussetzung für proaktive Intelligenz.

## 17. Noch offene Entscheidungen

1. Welche Autonomiestufen sollen in der ersten Produktversion sichtbar sein?
2. Welche Aufgabenbereiche erhalten eigene Autonomieeinstellungen?
3. Welche Aktionen sind grundsätzlich von autonomer Ausführung ausgeschlossen?
4. Welche Risikoklassen und Bestätigungsregeln gelten verbindlich?
5. Wie lange dürfen Delegationen standardmäßig gelten?
6. Welche Regeln müssen regelmäßig erneut bestätigt werden?
7. Wie werden mehrere Bewohner und widersprüchliche Delegationen behandelt?
8. Welche Benachrichtigungskanäle und Eskalationswege werden unterstützt?
9. Welche Ereignisquellen dürfen dauerhaft überwacht werden?
10. Wie werden gewerbliche Delegationen und Verantwortlichkeiten abgebildet?

## 18. Nächster Konzeptschritt

Als nächstes folgt **[Haushalt und Berechtigungen](../07-household-permissions/README.md)**. Dort wird das Rollen-, Identitäts- und Freigabemodell konkretisiert: Haushaltsadministration, Erwachsene, Kinder, Gäste, gewerbliche Nutzer, private Datenbereiche, temporäre Rechte und die Frage, wer welche Delegationen erteilen oder widerrufen darf.
