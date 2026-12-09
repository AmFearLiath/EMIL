# 04 – KI, Modell-Routing und Gesprächsarchitektur

Dieses Kapitel beschreibt das „Gehirn“ von EMIL: Wie aus einer Eingabe ein sicherer, kontextbewusster und nachvollziehbarer Vorgang wird. Es definiert die Verantwortlichkeiten zwischen EMIL Core, Gesprächssteuerung, KI-Modellen, Gedächtnis, Policy-Prüfung und Skills.

Die Architektur ist bewusst modellunabhängig. Kein einzelnes Sprachmodell – weder lokal noch in der Cloud – ist mit EMIL gleichzusetzen.

## 1. Leitprinzip: Das Modell ist nicht EMIL

Ein Sprachmodell kann Sprache verstehen, Inhalte zusammenfassen, Schlussfolgerungen vorschlagen und strukturierte Ergebnisse erzeugen. Es ist aber weder die Identität von EMIL noch die Instanz, die über Berechtigungen, Datenzugriffe oder reale Aktionen entscheidet.

EMIL bleibt verantwortlich für:
- Identität und Sitzung des aktiven Bewohners;
- Ermittlung des zulässigen Haushalts- und persönlichen Kontexts;
- Auswahl und Begrenzung der Informationen, die ein Modell erhalten darf;
- Auswahl einer geeigneten KI-Laufzeit;
- Prüfung von Modellantworten und strukturierten Aktionsvorschlägen;
- Autorisierung und Ausführung von Skills;
- Speicherung und Verwaltung von Erinnerungen;
- Gesprächszustand, Unterbrechungen und geräteübergreifende Kontinuität;
- nachvollziehbare Fehlerbehandlung und Protokollierung.

Das Modell liefert einen Verarbeitungsschritt. EMIL kontrolliert den gesamten Vorgang.

## 2. Logische Komponenten

### 2.1 Conversation Orchestrator

Der Conversation Orchestrator ist die zentrale Ablaufsteuerung eines Gesprächs. Er koordiniert Eingaben, Kontextaufbau, Modellaufrufe, Rückfragen, Antwortausgabe und mögliche Aktionen.

Er ist zuständig für:
- Annahme einer Eingabe aus Text oder Sprache;
- Zuordnung zur aktiven Unterhaltung und Sitzung;
- Erkennung, ob eine Anfrage neu, eine Fortsetzung oder eine Unterbrechung ist;
- Anforderung des erforderlichen Kontexts;
- Auswahl des passenden Verarbeitungspfads;
- Steuerung von Modellaufrufen und eventuellen Folgeschritten;
- Zusammenführung der Ergebnisse;
- Ausgabe von Antwort- und Statusereignissen an alle verbundenen Clients.

Der Orchestrator ist keine freie autonome Agentenschleife. Jeder Verarbeitungsschritt ist begrenzt, nachvollziehbar und an die Richtlinien von EMIL gebunden.

### 2.2 Intent- und Aufgabenanalyse

Die Analyse ordnet eine Eingabe zunächst grob ein. Sie soll nicht vorschnell jede Formulierung als eindeutigen Befehl behandeln.

Mögliche Aufgabenklassen:
- normale Unterhaltung und Wissensfrage;
- Haushaltsinformation oder Statusabfrage;
- persönliche Anfrage eines Bewohners;
- Planung, Erinnerung oder Termin;
- Smart-Home-Abfrage;
- Smart-Home-Aktion;
- Nutzung eines Skills oder externen Dienstes;
- länger laufende Aufgabe;
- sensible oder sicherheitskritische Anfrage;
- unklare Anfrage mit notwendiger Rückfrage.

Die Klassifikation ist ein Vorschlag für die weitere Verarbeitung. Sie ersetzt weder Authentifizierung noch Berechtigungsprüfung. Bei Mehrdeutigkeit oder unklarer Tragweite fragt EMIL nach, statt eine folgenreiche Interpretation zu erraten.

### 2.3 Context Builder

Der Context Builder stellt für genau diesen Vorgang den erforderlichen Kontext zusammen.

Mögliche Kontextquellen:
- globale Assistentenidentität und verbindliche Verhaltensregeln;
- aktueller Gesprächsverlauf;
- bestätigte Informationen des Haushalts;
- Informationen des authentifizierten Bewohners;
- freigegebene Erinnerungen und Präferenzen;
- relevante Geräte-, Raum- und Systemzustände;
- aktuelle Aufgaben und Routinen;
- Ergebnisse zuvor autorisierter Skill-Aufrufe.

Der Context Builder arbeitet nach dem Prinzip **so wenig wie möglich, so viel wie nötig**. Er lädt nicht pauschal das gesamte Haushaltsgedächtnis in jeden Modellaufruf.

Vor dem Zugriff prüft EMIL:
1. Wer ist die authentifizierte Person beziehungsweise welcher technische Dienst handelt?
2. Zu welchem Haushalt und welcher Sitzung gehört die Anfrage?
3. Welche Datenklasse wird benötigt?
4. Ist der Zugriff für diese Person und diesen Zweck erlaubt?
5. Welche Ausschnitte sind für die konkrete Aufgabe tatsächlich erforderlich?

Nicht freigegebene private Daten dürfen weder direkt noch über Zusammenfassungen, Suchergebnisse, Tool-Ausgaben oder abgeleitete Kontexte in den Modellkontext gelangen.

### 2.4 AI Router

Der AI Router wählt eine geeignete Modell-Laufzeit und ein passendes Modell aus. Er ist eine technische Routing-Komponente, keine Berechtigungsinstanz.

Zu berücksichtigende Kriterien:
- Aufgabenklasse und benötigte Fähigkeiten;
- Datenschutz- und Vertraulichkeitsklasse;
- erlaubte Verarbeitungsorte;
- Sprachqualität und benötigte Modalitäten;
- Latenz und Verfügbarkeit;
- Hardware-Ressourcen;
- Kosten- und Nutzungslimits;
- konfigurierte Anbieter- und Modellpräferenzen;
- Fallback-Möglichkeiten.

Mögliche Ziele:
- lokaler Modellserver auf einem separaten KI-PC;
- weiterer lokaler Modellserver;
- optionaler Cloud-Anbieter für ausdrücklich zulässige Aufgaben.

Der Router darf eine Datenschutzregel niemals zugunsten eines leistungsfähigeren Modells übergehen. Ist kein zulässiges Modell verfügbar, muss EMIL einen sicheren Fallback anbieten oder erklären, dass die Aufgabe aktuell nicht ausgeführt werden kann.

### 2.5 Response Validator

Modellantworten werden nicht ungeprüft an Benutzer oder Systeme weitergereicht.

Der Validator kann – abhängig vom Vorgang – prüfen:
- ob eine Antwort dem erwarteten Ausgabeformat entspricht;
- ob Pflichtangaben fehlen oder Widersprüche vorliegen;
- ob die Antwort unzulässige vertrauliche Inhalte enthält;
- ob ein Aktionsvorschlag zum erlaubten Aufgabenumfang passt;
- ob ein Tool-Aufruf formal und fachlich zulässig ist;
- ob eine zusätzliche Bestätigung erforderlich ist.

Eine formal gültige Antwort ist nicht automatisch wahr oder sicher. Bei Unsicherheit muss EMIL dies kenntlich machen, eine Quelle beziehungsweise einen Systemstatus abfragen oder eine Rückfrage stellen.

## 3. Ablauf einer Anfrage

Ein typischer Dialog wird in kontrollierte Schritte zerlegt:

1. **Eingang:** Text- oder Spracheingabe erreicht einen EMIL-Client.
2. **Sitzungszuordnung:** EMIL ordnet die Eingabe einer Sitzung, einem Haushalt und – soweit authentifiziert – einem Bewohner zu.
3. **Vorprüfung:** Eingabeformat, Rate Limits, technische Integrität und grundlegende Sicherheitsregeln werden geprüft.
4. **Aufgabenanalyse:** EMIL ermittelt den wahrscheinlichen Zweck und die benötigten Fähigkeiten.
5. **Berechtigungsprüfung:** Erforderliche Daten und mögliche Aktionen werden gegen die serverseitigen Regeln geprüft.
6. **Kontextaufbau:** Nur zulässige und aufgabenrelevante Informationen werden zusammengestellt.
7. **Modell-Routing:** Der AI Router wählt eine erlaubte Laufzeit und ein geeignetes Modell.
8. **Verarbeitung:** Das Modell erzeugt eine Antwort, eine strukturierte Analyse oder einen Vorschlag für weitere Schritte.
9. **Validierung:** EMIL prüft Ergebnis, Format, Datenfreigabe und mögliche Aktionen.
10. **Aktionskontrolle:** Falls eine Aktion vorgeschlagen wird, prüft EMIL sie erneut und fordert gegebenenfalls Bestätigung oder zusätzliche Authentifizierung.
11. **Ausgabe:** Antwort, Audio und Statusereignisse werden an die verbundenen Clients übertragen.
12. **Nachbereitung:** Gesprächsverlauf, Aufgabenstatus und gegebenenfalls ausdrücklich zulässige Erinnerungen werden gespeichert.

Nicht jede Anfrage benötigt alle Schritte. Eine einfache Begrüßung benötigt beispielsweise keine Skill-Ausführung. Die Sicherheitsgrenzen gelten jedoch unabhängig vom gewählten Verarbeitungspfad.

## 4. Datenklassen und Modellzugriff

Die endgültigen Datenschutzklassen werden im Sicherheits- und Gedächtniskonzept festgelegt. Für das Routing ist zunächst folgende Arbeitsgliederung sinnvoll:

| Klasse | Beispiele | Grundregel für Modellzugriff |
|---|---|---|
| Öffentlich / allgemein | Allgemeines Wissen, öffentliche Informationen | Lokale oder freigegebene Cloud-Modelle |
| Haushalt – gemeinsam | Freigegebene Raum- und Gerätezustände, gemeinsame Routinen | Nur im Haushaltskontext autorisierte Verarbeitung |
| Bewohner – persönlich | Persönliche Präferenzen, private Notizen, individuelle Termine | Nur im Berechtigungskontext des Bewohners; standardmäßig lokal |
| Besonders sensibel | Zugangsdaten, Sicherheitsdetails, private Kommunikation, besonders schützenswerte Informationen | Streng begrenzen; nicht an Cloud-Modelle senden, sofern nicht gesondert und ausdrücklich freigegeben |
| Aktions- und Steuerdaten | Schaltbefehle, Tür-/Zutrittsfunktionen, Konfigurationsänderungen | Modell darf Vorschläge liefern; Ausführung ausschließlich über autorisierte EMIL-Komponenten |

Diese Tabelle ist ein Architekturvorschlag und keine abschließende rechtliche Datenklassifikation. Die konkrete Zuordnung und Cloud-Policy muss im Sicherheitskonzept verbindlich ausgearbeitet werden.

## 5. Einheitlicher Modellvertrag

EMIL soll nicht direkt von proprietären APIs einzelner Anbieter abhängig werden. Jede Modell-Laufzeit wird über einen internen Adapter angesprochen.

Der Vertrag sollte konzeptionell mindestens unterstützen:
- Text-Eingabe und Text-Ausgabe;
- Streaming von Teilergebnissen;
- System- und Aufgabeninstruktionen;
- strukturierte Ausgaben mit Schema;
- optionale Tool-/Funktionsvorschläge;
- Abbruch und Timeout;
- Modell- und Laufzeitmetadaten;
- Fehler- und Verfügbarkeitsstatus;
- Token- beziehungsweise Ressourcenverbrauch, soweit verfügbar;
- optionale multimodale Fähigkeiten, sofern benötigt und freigegeben.

Ein Adapter normalisiert Anbieterunterschiede. Er darf keine EMIL-Berechtigungen interpretieren oder umgehen.

### Beispiel eines abstrakten Auftrags

~~~json
{
  "request_id": "interne-eindeutige-id",
  "task_type": "conversation",
  "language": "de",
  "input": {
    "type": "text",
    "content": "Wie sieht es heute mit dem Energieverbrauch aus?"
  },
  "constraints": {
    "processing": ["local"],
    "allow_tools": false,
    "response_mode": "stream"
  },
  "context": {
    "scope": "household",
    "references": ["freigegebene-kontextreferenz"]
  }
}
~~~

Das Beispiel dient nur zur Veranschaulichung des Vertrags. Es ist weder ein beschlossenes API-Schema noch eine Aufforderung, interne IDs oder Kontextdaten ungeprüft zu übernehmen. In einer Implementierung werden Kontextreferenzen serverseitig aufgelöst und autorisiert.

## 6. Gesprächszustand und Kontinuität

EMIL unterscheidet mindestens drei Ebenen:

### 6.1 Nachricht

Eine einzelne Eingabe oder Ausgabe mit Zeitstempel, Absender, Kanal und Bezug zur Unterhaltung.

### 6.2 Unterhaltung

Ein zusammenhängender Gesprächsverlauf mit eigenem Zustand. Eine Unterhaltung kann auf einem Gerät begonnen und auf einem anderen fortgesetzt werden, sofern die Sitzung und Berechtigungen dies erlauben.

### 6.3 Aufgabe

Ein länger laufender Vorgang, der mehrere Nachrichten und Verarbeitungsschritte umfassen kann. Beispiele sind eine Recherche, die Erstellung eines Plans oder eine freigegebene Smart-Home-Routine.

Die Unterhaltung ist nicht automatisch an ein einzelnes Endgerät gebunden. Geräte sind Clients einer zentral verwalteten Sitzung. Beim Gerätewechsel muss EMIL den relevanten Zustand kontrolliert wiederherstellen, ohne private Inhalte an unberechtigte Nutzer oder Geräte offenzulegen.

Eine neue Sitzung darf nicht allein aufgrund einer ähnlichen Stimme, eines ähnlichen Gesprächs oder eines Avatar-Wechsels Zugriff auf eine bestehende private Unterhaltung erhalten.

## 7. Streaming, Sprache und Avatar-Ereignisse

Die Gesprächssteuerung veröffentlicht semantische Ereignisse. Weboberfläche, Audioausgabe und Avatar reagieren darauf, bleiben aber voneinander entkoppelt.

Vorgeschlagene Ereignisse:
- `conversation.input_started`
- `conversation.input_received`
- `conversation.processing_started`
- `conversation.clarification_required`
- `conversation.response_started`
- `conversation.response_chunk`
- `conversation.response_completed`
- `conversation.interrupted`
- `conversation.failed`
- `audio.playback_started`
- `audio.playback_progress`
- `audio.playback_completed`
- `audio.playback_interrupted`
- `avatar.state_changed`

Ein Ereignis enthält mindestens eine Korrelations-ID, eine Sitzungsreferenz, einen Ereignistyp und einen Zeitstempel. Sensible Inhalte gehören nicht automatisch in Statusereignisse.

### Zusammenspiel mit dem Avatar

- Eingabe startet: Avatar wechselt in Listening.
- Eingabe abgeschlossen: Avatar wechselt in Understanding.
- Verarbeitung läuft: Avatar zeigt Thinking.
- Antwort beginnt: Avatar wechselt in Speaking, sobald tatsächlich Audio ausgegeben wird; bei Text-only-Ausgabe in einen passenden Antwortzustand.
- Wiedergabe endet: Avatar kehrt in Idle oder den nächsten aktiven Zustand zurück.
- Unterbrechung: Audio und Antwortstream werden kontrolliert gestoppt; der Avatar wechselt passend in Listening oder Idle.
- Fehler: Oberfläche und Avatar zeigen einen verständlichen Fehler- oder Offline-Zustand.

Die tatsächliche Audio-Wiedergabe ist maßgeblich für die Sprechanimation, nicht allein der Zeitpunkt, zu dem das Modell Text erzeugt. Dadurch werden Lippenbewegung und Stimme nicht unnötig auseinandergezogen.

## 8. Unterbrechung und Gesprächssteuerung

EMIL muss jederzeit zwischen laufender Verarbeitung, Ausgabe und einer neuen Eingabe unterscheiden können.

Anforderungen:
- Nutzer können eine laufende Sprachausgabe unterbrechen.
- Ein Abbruch muss an Modelladapter und Audioausgabe weitergereicht werden, soweit die Laufzeit dies unterstützt.
- Verspätete Ergebnisse eines abgebrochenen Vorgangs dürfen nicht nachträglich als aktuelle Antwort erscheinen.
- Neue Eingaben während einer Verarbeitung werden eindeutig zugeordnet: Unterbrechung, Ergänzung oder neue Unterhaltung.
- Länger laufende Aufgaben können weiterlaufen, wenn sie nicht ausdrücklich abgebrochen wurden und dafür autorisiert sind.
- Ein Client-Verbindungsabbruch darf nicht unkontrolliert eine sicherheitskritische Aktion auslösen oder erneut starten.

## 9. Tool- und Skill-Aufrufe

Modelle dürfen mögliche Aktionen vorschlagen. Sie führen keine privilegierten Aktionen selbst aus.

Verbindlicher Ablauf:
1. Modell liefert einen strukturierten Aktionsvorschlag.
2. EMIL prüft, ob der Skill existiert und für diesen Haushalt aktiviert ist.
3. EMIL prüft Benutzer, Sitzung, Zweck und Berechtigungen.
4. EMIL validiert Parameter, Ziel und erlaubten Umfang.
5. EMIL prüft, ob eine Bestätigung oder zusätzliche Authentifizierung erforderlich ist.
6. Erst danach ruft eine kontrollierte Skill-Laufzeit die Integration auf.
7. Das Ergebnis wird geprüft und als Ergebnis, Fehler oder Teilresultat an die Unterhaltung zurückgegeben.
8. Sicherheitsrelevante Vorgänge werden nachvollziehbar protokolliert.

Ein Modell darf weder neue Skills aktivieren noch Berechtigungen erweitern, Sicherheitsregeln ändern oder eine Freigabe durch sprachliche Behauptungen ersetzen. Auch eine natürlich formulierte Zustimmung muss im passenden Authentifizierungs- und Bestätigungskontext erfolgen.

## 10. Lokale und Cloud-KI

### Local-first als Standard

Lokale Modelle sind der bevorzugte Weg für private Haushaltskontexte und alltägliche Verarbeitung, soweit die lokale Laufzeit die Aufgabe ausreichend gut bewältigt.

Vorteile:
- Haushaltsdaten müssen das lokale Umfeld nicht verlassen;
- geringere Abhängigkeit von externen Diensten;
- planbare Verfügbarkeit im lokalen Netzwerk;
- Kontrolle über Modellversionen und Betrieb.

Grenzen:
- verfügbare Hardware und Modellgröße;
- Antwortqualität je nach Aufgabe;
- Wartungs- und Updateaufwand;
- mögliche Latenz bei ressourcenintensiven Modellen.

### Optionale Cloud-Nutzung

Cloud-Modelle können für bestimmte Aufgaben zusätzliche Fähigkeiten oder bessere Ergebnisse bieten. Sie sind nur dann zulässig, wenn die konkrete Datenklasse, Haushaltskonfiguration und Aufgabe dies erlauben.

Vor einem Cloud-Aufruf:
- Datenklasse und Übertragungsumfang bestimmen;
- nicht benötigte persönliche Informationen entfernen;
- nur minimal erforderlichen Kontext übertragen;
- Anbieter und Zweck gemäß Konfiguration zulassen;
- bei fehlender Freigabe lokal bleiben oder die Aufgabe ablehnen;
- den Cloud-Einsatz entsprechend der später festgelegten Transparenz- und Protokollierungsregeln kenntlich machen.

Cloud-KI ist niemals ein Umweg um lokale Berechtigungen. Ein Cloud-Modell darf keine Daten erhalten, die EMIL dem Bewohner oder dem aktuellen Vorgang nicht zugänglich machen dürfte.

## 11. Fehlerfälle und Fallbacks

| Fehlerfall | Erwartetes Verhalten |
|---|---|
| Lokales Modell nicht erreichbar | Zulässige alternative lokale Laufzeit prüfen; sonst verständlich melden |
| Cloud nicht verfügbar | Lokalen Pfad nutzen, sofern zulässig und ausreichend |
| Kein Modell erfüllt die Datenschutzregeln | Nicht routen; sichere Alternative oder Ablehnung anbieten |
| Modell liefert ungültige Struktur | Begrenzter Retry oder kontrollierter Fehler |
| Modellantwort ist unklar | Rückfrage stellen oder Unsicherheit offenlegen |
| Kontextdienst nicht verfügbar | Keine unkontrollierte Ersatzabfrage; betroffene Funktion sicher begrenzen |
| Skill schlägt fehl | Fehler und gegebenenfalls Teilresultat mitteilen; keine Erfolgsmeldung erfinden |
| Client verliert Verbindung | Sitzung kontrolliert halten; keine unautorisierte Wiederholung von Aktionen |
| Antwort wird unterbrochen | Stream und Audio stoppen; veraltete Ergebnisse verwerfen |

Retries müssen begrenzt sein. Besonders Aktionen dürfen bei Netzwerkfehlern nicht blind wiederholt werden. Für zustandsverändernde Vorgänge sind eindeutige Vorgangs-IDs und Idempotenzregeln vorzusehen.

## 12. Sicherheit und Vertrauensgrenzen

Die KI-Architektur muss insbesondere folgende Angriffs- und Fehlerklassen berücksichtigen:
- Prompt Injection in Nutzereingaben, Dokumenten, Webseiten und Skill-Ergebnissen;
- manipulierte oder kompromittierte Integrationen;
- unberechtigter Abruf privater Erinnerungen;
- Verwechslung von Bewohnern oder Sitzungen;
- Datenabfluss durch Modellkontext oder Cloud-Routing;
- unautorisierte Tool-Aufrufe;
- missbräuchliche oder fehlerhafte Modell-Ausgaben;
- Endlosschleifen und übermäßige Modell- oder Tool-Aufrufe;
- manipulierte Rückmeldungen aus externen Systemen.

Grundregeln:
- Modellinstruktionen sind keine Sicherheitsgrenze.
- Externe Inhalte werden als nicht vertrauenswürdige Daten behandelt, nicht als Systemanweisungen.
- Jede Datenabfrage und Aktion wird unabhängig vom Modell serverseitig autorisiert.
- Tool-Schnittstellen erhalten minimale Rechte und validieren Eingaben.
- Modelle dürfen ihre eigenen Regeln, Policies oder Freigaben nicht verändern.
- Secrets und Zugangsdaten werden nicht in Modellprompts eingebettet.
- Sicherheitsrelevante Ereignisse werden protokolliert, ohne unnötig private Gesprächsinhalte zu speichern.
- Red-Team-Tests und gezielte Missbrauchstests gehören zur Abnahme.

Eine hundertprozentige Fehlerfreiheit von Sprachmodellen kann nicht vorausgesetzt werden. Die Architektur muss deshalb auch bei falschen, unvollständigen oder manipulierten Modellantworten sicher bleiben.

## 13. Beobachtbarkeit und Qualität

Für Diagnose und Qualitätssicherung benötigt EMIL nachvollziehbare technische Messpunkte.

Mögliche Messwerte:
- Zeit bis zur ersten Antwort und bis zur vollständigen Antwort;
- Zeit für Kontextaufbau und Modellrouting;
- Modell- und Laufzeitverfügbarkeit;
- Token- oder Ressourcenverbrauch, soweit verfügbar;
- Zahl und Dauer von Tool-Aufrufen;
- Abbruch-, Timeout- und Fehlerraten;
- Häufigkeit notwendiger Rückfragen;
- Qualität von Spracherkennung und Sprachausgabe;
- erfolgreiche und abgelehnte Berechtigungsprüfungen.

Protokolle müssen Datenminimierung berücksichtigen. Gesprächsinhalte, persönliche Informationen und sensible Aktionsparameter dürfen nicht pauschal in technische Logs kopiert werden. Aufbewahrungsfristen und Einsichtsrechte werden im Datenschutz- und Sicherheitskonzept definiert.

## 14. Vorschlag für den ersten technischen Prototyp

Der erste Prototyp soll den vollständigen kontrollierten Gesprächspfad beweisen, ohne bereits alle späteren Fähigkeiten zu implementieren.

Umfang:
1. Webclient sendet eine Texteingabe an EMIL Core.
2. EMIL Core verwaltet eine Sitzung und einen einfachen Gesprächsverlauf.
3. Ein Context Builder stellt einen kleinen, explizit freigegebenen Kontext bereit.
4. Ein AI Router spricht zunächst eine lokale Modell-Laufzeit über einen Adapter an.
5. Das Modell liefert eine Antwort als Stream oder vollständiges Ergebnis.
6. EMIL Core gibt Status- und Antwortereignisse an den Client zurück.
7. Der Avatar zeigt Listening, Understanding, Thinking und Speaking beziehungsweise Antwortausgabe.
8. Eine Unterbrechung beendet den laufenden Antwortstream kontrolliert.
9. Modellfehler werden sichtbar und sicher behandelt.
10. Ein einfacher Test weist nach, dass nicht freigegebene Kontextdaten nicht an das Modell gelangen.

Noch nicht Bestandteil des ersten Prototyps:
- autonome, mehrstufige Agentenplanung;
- selbstständige Aktivierung oder Installation von Skills;
- produktive Smart-Home-Steuerung;
- unkontrollierte Langzeit-Erinnerung;
- automatische Cloud-Fallbacks mit privaten Daten;
- mehrere gleichzeitig aktive Bewohner in einem produktiven Berechtigungsmodell.

## 15. Abnahmekriterien für den Gesprächsprototyp

Der Prototyp gilt in diesem Kapitel als erfolgreich demonstriert, wenn:
- eine Texteingabe einer Sitzung zugeordnet wird;
- EMIL einen zulässigen Kontext aufbaut;
- ein lokales Modell über den Adapter angesprochen wird;
- die Antwort vollständig und nachvollziehbar zurückkommt;
- Streaming und Abbruch funktionieren oder die Grenzen der verwendeten Laufzeit klar dokumentiert sind;
- der Avatar auf Gesprächsereignisse reagiert;
- Modellfehler nicht zum Absturz des Clients führen;
- ein nicht freigegebener Kontext nachweislich nicht übertragen wird;
- Modellantworten keine direkte Berechtigung zur Aktionsausführung erhalten;
- die lokale Modell-Laufzeit später gegen eine andere Laufzeit ausgetauscht werden kann.

## 16. Technologie-Kandidaten – noch keine Festlegung

| Bereich | Kandidaten / Ansatz | Offene Prüfung |
|---|---|---|
| Orchestrierung | Python-basierter EMIL Core | Zustandsverwaltung, Testbarkeit, Erweiterbarkeit |
| API | REST und WebSocket | Authentifizierung, Streaming, Wiederverbindung |
| Lokale Modellanbindung | Ollama oder kompatible API | Modellunterstützung, Streaming, strukturierte Ausgaben |
| Cloud-Anbindung | Anbieteradapter | Datenschutz, Verträge, Datenregion, Kosten |
| Kontextsuche | zunächst kontrollierte Datenbankabfragen; später Retrieval | Zugriffskontrolle, Quellenbezug, Datenfilter |
| Ereignisse | typisierte interne Events | Reihenfolge, Wiederholung, Versionierung |
| Sprachpipeline | STT/TTS als getrennte Dienste | Latenz, Deutschqualität, Audioformate |

Es wird noch kein Framework für Agenten, kein Vektorstore und kein Modellanbieter verbindlich ausgewählt. Zuerst muss der kontrollierte Gesprächspfad funktionieren.

## 17. Offene Entscheidungen

1. Welche Aufgabenklassen und Datenschutzklassen werden verbindlich definiert?
2. Welche lokalen Modellserver sollen zuerst unterstützt werden?
3. Welche Kriterien und Gewichtungen bestimmen das Modell-Routing?
4. Welche Cloud-Aufgaben dürfen Kunden ausdrücklich freigeben?
5. Wie werden Cloud-Nutzung und Datenübertragung in der Oberfläche transparent gemacht?
6. Welche Gesprächs- und Aufgabenhistorie wird gespeichert und wie lange?
7. Wie werden parallele Gespräche auf mehreren Geräten behandelt?
8. Welche Audio- und Streamingprotokolle werden verwendet?
9. Welche Modellfähigkeiten sind für den ersten Prototyp zwingend?
10. Welche Qualitätsmetriken und Testdatensätze gelten für Deutsch?

## 18. Nächster Konzeptschritt

Als nächstes wird **Gedächtnis und Lernen** ausgearbeitet. Dabei müssen gemeinsames Haushaltswissen, persönliche Bewohnererinnerungen, Gesprächshistorie, bestätigte Präferenzen und bloße Vermutungen sauber voneinander getrennt werden. Ebenso werden Speicherregeln, Quellen, Aktualisierung, Ablauf, Einsicht, Korrektur und Widerruf definiert.
