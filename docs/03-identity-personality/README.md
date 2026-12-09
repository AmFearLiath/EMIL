# 03 – Identität, Persönlichkeit und Avatar

Dieses Kapitel beschreibt den persönlichen Assistenten als erkennbare, konfigurierbare Präsenz innerhalb der EMIL-Plattform. Es ist ein Konzeptstand und enthält noch keine Implementierungsfestlegungen.

## 1. Grundverständnis

EMIL besitzt eine gemeinsame persönliche Assistentenidentität für den Haushalt. Die Bewohner interagieren mit demselben Assistenten, unabhängig davon, ob sie einen PC, ein Tablet oder später einen weiteren unterstützten Zugang verwenden.

Die gemeinsame Identität bedeutet nicht, dass alle Bewohner dieselben persönlichen Informationen, Gesprächsinhalte oder Berechtigungen teilen.

**Leitgedanke: EMIL bleibt dieselbe Persönlichkeit, kann aber je nach Bewohner und Endgerät unterschiedlich erscheinen.**

Der Assistent ist ein Bestandteil der EMIL-Plattform und nicht mit der gesamten Haushaltsintelligenz gleichzusetzen.

## 2. Drei Ebenen der Identität

### 2.1 Globale Assistentenidentität

Die globale Identität beschreibt, wer EMIL grundsätzlich ist und wie er sich über alle Endgeräte hinweg verhält.

Dazu gehören:
- Name und grundlegende Selbstbeschreibung;
- allgemeine Charakterzüge und Kommunikationsprinzipien;
- grundlegender Umgangston und Humor;
- übergreifende Werte und Verhaltensgrenzen;
- gemeinsame visuelle Grundidentität;
- Standardstimme und Standarddarstellung.

Diese Identität bleibt über alle Geräte und Bewohner hinweg konsistent. Sie darf nicht durch eine individuelle Avatar-Auswahl unkontrolliert verändert werden.

### 2.2 Bewohnerbezogene Personalisierung

Bewohner können – innerhalb der durch den Haushalt freigegebenen Möglichkeiten – ihre bevorzugte Darstellung und Interaktion auswählen.

Mögliche Einstellungen:
- bevorzugter Avatar oder Avatar-Stil;
- optionale Stimme beziehungsweise Stimmvariante;
- Sprache und Ansprache;
- Darstellungs- und Animationseinstellungen;
- persönliche Gesprächspräferenzen;
- barrierebezogene Einstellungen.

Die Personalisierung verändert die Präsentation und bestimmte Interaktionspräferenzen, nicht die zentralen Sicherheitsregeln oder die tatsächlichen Berechtigungen des Bewohners.

### 2.3 Gerätebezogene Darstellung

Dasselbe Profil kann auf verschiedenen Geräten unterschiedlich dargestellt werden.

Beispiele:
- PC: große 3D-Darstellung mit erweiterten Interaktionselementen;
- Tablet: kompakter Avatar mit touchoptimierter Oberfläche;
- kleines Display: reduzierte Darstellung oder Statussymbol;
- späterer Sprachsatellit: akustische Präsenz ohne vollständige 3D-Darstellung.

Die Geräteansicht verändert nicht die Identität des Assistenten und nicht die Rechte des Bewohners.

## 3. Individuelle Avatar-Auswahl

Der Avatar ist ein konfigurierbares Erscheinungsbild des gemeinsamen Assistenten. Erwachsene und Kinder können unterschiedliche Darstellungen verwenden.

Mögliche Stilrichtungen:
- futuristisch oder holografisch;
- menschlich beziehungsweise digital-humanoid;
- robotisch;
- stilisiert oder comicartig;
- abstrakt oder geometrisch;
- weitere später ergänzbare Stilpakete.

Die konkrete Auswahl und Gestaltung der ersten EMIL-Avatarvarianten ist noch offen.

### Grundanforderungen

- Jeder Bewohner kann einen freigegebenen Avatar auswählen.
- Ein Haushalt kann eine neutrale Standarddarstellung für Gäste festlegen.
- Kinder können nur aus durch die Erziehungsberechtigten freigegebenen Optionen wählen.
- Eine Avatar-Auswahl verändert keine Zugriffsrechte.
- Avatar-Pakete müssen austauschbar und erweiterbar sein.
- Der Avatar muss auch auf Tablet-Hardware performant dargestellt werden können.
- Die Darstellung muss bei Bedarf reduziert oder deaktiviert werden können, ohne die übrige Interaktion zu verlieren.

## 4. Technische Verantwortung des Avatar-Systems

Das Avatar-System ist eine Präsentationskomponente. Es erhält Zustände und Ereignisse aus der Interaktions- beziehungsweise Gesprächssteuerung und übersetzt diese in visuelle Darstellung.

Es entscheidet nicht:
- welche Antwort EMIL geben soll;
- ob ein Bewohner auf Daten zugreifen darf;
- ob eine Aktion ausgeführt werden darf;
- welches KI-Modell verwendet wird;
- welche Informationen im Gedächtnis gespeichert werden.

Diese Verantwortlichkeiten liegen in den entsprechenden EMIL-Komponenten.

### Logische Bestandteile

1. **Avatar-Katalog:** Verfügbare, freigegebene Avatar-Varianten und ihre Metadaten.
2. **Avatar-Konfiguration:** Auswahl, Stil, Farben und Darstellungsoptionen.
3. **3D-Asset:** Modell, Materialien, Texturen, Rig und Animationen.
4. **Avatar-Renderer:** Lädt und rendert das ausgewählte Modell im Browser.
5. **Animation Controller:** Übersetzt semantische Zustände in Animationen.
6. **Audio-/Mimik-Synchronisation:** Verbindet Sprachwiedergabe mit Mund- und Gesichtsbewegungen.
7. **Performance-Profil:** Passt Renderqualität und Effekte an das Endgerät an.

## 5. Zustandsmodell

Der Avatar soll natürlich und zurückhaltend reagieren. Bewegungen dürfen nicht beliebig oder übertrieben wirken.

| Zustand | Bedeutung | Mögliche visuelle Reaktion |
|---|---|---|
| Idle | Keine aktive Interaktion | Dezente Atmung, Blinzeln, natürliche Ruhebewegung |
| Listening | EMIL nimmt eine Eingabe auf | Aufmerksamer Blick, leichte Reaktion |
| Understanding | Eingabe wird eingeordnet | Kurze, subtile Mimik |
| Thinking | Anfrage wird verarbeitet | Nachdenklicher Blick, ruhige Bewegung |
| Speaking | EMIL gibt eine Audioantwort aus | Lippenbewegung und passende Mimik |
| Attention | Relevantes Ereignis erfordert Aufmerksamkeit | Blick- oder Gestenreaktion |
| Happy | Positive oder erfreuliche Situation | Freundliche Mimik |
| Concerned | Ernsthafte oder problematische Situation | Zurückhaltende ernste Mimik |
| Warning | Eine Warnung wird angezeigt | Eindeutige, aber nicht alarmistische Reaktion |
| Offline | Backend oder Verbindung nicht verfügbar | Ruhiger, klar erkennbarer Offline-Zustand |

Die Zustände sind semantische Signale. Welche konkreten Animationen sie auslösen, kann je Avatar unterschiedlich sein.

### Übergänge und Prioritäten

- Ein Zustand muss kontrolliert in den nächsten übergehen können.
- Kurzzeitige Reaktionen dürfen einen länger laufenden Zustand nicht ungewollt unterbrechen.
- Warnungen und Verbindungsfehler müssen visuell erkennbar sein.
- Bei Audioausgabe muss die Sprechanimation mit Beginn und Ende der Wiedergabe synchronisiert werden.
- Bei Unterbrechung der Sprachausgabe muss der Avatar zeitnah in einen passenden Zuhör- oder Ruhezustand wechseln.
- Bei fehlenden Animationsressourcen muss eine neutrale Darstellung erhalten bleiben.

## 6. Sprache, Stimme und Präsenz

Die Stimme ist Teil der Assistentenidentität, kann aber für Bewohner und Endgeräte konfigurierbar sein.

Zu unterscheiden sind:
- globale Standardstimme;
- erlaubte persönliche Stimmvarianten;
- Sprache und Aussprache;
- Sprechtempo und Betonung;
- Audioausgabe des jeweiligen Endgeräts.

Die Audioausgabe und der Avatar müssen über gemeinsame Ereignisse synchronisiert werden. Der Avatar soll nicht nur eine zufällige Mundbewegung abspielen, sondern sich am tatsächlichen Wiedergabestatus und – sofern technisch verfügbar – an Sprach- beziehungsweise Phonemdaten orientieren.

Die konkrete Lip-Sync-Technik bleibt offen.

## 7. Kinder, Gäste und Schutz

- Kinder erhalten nur alters- und haushaltsgerecht freigegebene Avatar- und Personalisierungsoptionen.
- Die Gestaltung darf keine irreführende Autorität oder unangemessene emotionale Abhängigkeit fördern.
- Gäste sehen standardmäßig eine neutrale Darstellung und erhalten keinen Zugriff auf private Bewohnerdaten.
- Ein freundlicher oder kindlicher Avatar ist keine Berechtigung und darf keine Schutzmechanismen umgehen.
- Die Erkennung des aktiven Bewohners und die Berechtigungsprüfung bleiben unabhängig vom dargestellten Avatar.

## 8. Austauschbarkeit und Erweiterbarkeit

Ein Avatar ist ein austauschbares Paket aus Modell, Materialien, Rig, Animationen und Metadaten.

Die Avatar Engine soll nicht auf ein einzelnes Modell, einen bestimmten Stil oder einen bestimmten Hersteller zugeschnitten werden.

Vor einer späteren Aktivierung eines Avatar-Pakets müssen mindestens geprüft werden:
- technische Kompatibilität;
- Performance auf Zielgeräten;
- Herkunft und Nutzungsrechte der Assets;
- Sicherheit und Unbedenklichkeit der enthaltenen Dateien;
- Vollständigkeit der benötigten Zustände und Fallbacks.

Inspiration durch bestehende Projekte ist möglich. Code, Modelle, Grafiken, Animationen, Markenbestandteile oder andere geschützte Assets dürfen jedoch nicht ohne Prüfung der jeweiligen Lizenz und Nutzungsrechte übernommen werden.

## 9. Noch offene Entscheidungen

1. Wie soll der erste offizielle EMIL-Avatar aussehen?
2. Soll EMIL zunächst einen humanoiden, robotischen oder abstrakten Grundcharakter erhalten?
3. Welche Anpassungsmöglichkeiten dürfen Bewohner selbst vornehmen?
4. Welche Avatar-Auswahl und Anpassung ist für Kinder freigegeben?
5. Wie werden Avatar-Pakete technisch beschrieben und versioniert?
6. Welche 3D-Engine und welches Modellformat werden verwendet?
7. Welche Rigging- und Facial-Animation-Anforderungen gelten?
8. Wie wird Lip-Sync umgesetzt?
9. Welche Mindestanforderungen gelten für Tablets und ältere Browser?
10. Welche visuellen Zustände sind für den ersten Prototyp zwingend erforderlich?

## 10. Nächster Konzeptschritt

Als nächstes werden das konkrete Avatar-Zielbild und die technische Avatar-Pipeline ausgearbeitet: Stilrichtung, Modellanforderungen, Rig, Gesichtsausdruck, Animationen, Audio-Synchronisation, Browser-Rendering und Performanceprofile. Erst danach wird die konkrete 3D-Technologie anhand nachvollziehbarer Kriterien ausgewählt.
