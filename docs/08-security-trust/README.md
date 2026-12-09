# 08 – Sicherheit und Vertrauen

Dieses Kapitel beschreibt das Sicherheitsmodell von EMIL über Identität und Berechtigungen hinaus. Es betrachtet die Plattform als verteiltes System aus Endgeräten, EMIL Core, Datenhaltung, KI-Laufzeiten, Skills, Integrationen und externen Diensten.

Sicherheit darf nicht von der Disziplin eines Sprachmodells oder von gut formulierten Systemprompts abhängen. Sie muss an den technischen Grenzen der Plattform durchgesetzt werden.

**Das Modell darf Vorschläge machen und Inhalte erzeugen. Es darf niemals selbst die Instanz sein, die seine eigenen Rechte festlegt oder kontrolliert.**

## 1. Sicherheitsziele

EMIL muss die folgenden Schutzziele verfolgen:

- **Vertraulichkeit:** Private und gemeinsame Informationen sind nur für berechtigte Identitäten zugänglich.
- **Integrität:** Daten, Regeln, Berechtigungen und Konfigurationen dürfen nicht unbemerkt manipuliert werden.
- **Verfügbarkeit:** Ausfälle einzelner Komponenten dürfen nicht unkontrolliert auf die gesamte Plattform durchschlagen.
- **Authentizität:** Nutzer, Geräte, Dienste und Ereignisquellen müssen eindeutig und angemessen sicher identifizierbar sein.
- **Nachvollziehbarkeit:** Sicherheitsrelevante Zugriffe, Entscheidungen und Änderungen müssen überprüfbar sein.
- **Begrenzte Wirkung:** Kompromittierte Komponenten dürfen nur innerhalb eines möglichst kleinen Berechtigungs- und Schadensbereichs wirken.
- **Wiederherstellbarkeit:** Nach Fehlern, Angriffen oder Datenverlust muss ein kontrollierter Wiederanlauf möglich sein.
- **Datenschutz:** Verarbeitung und Übertragung müssen auf den notwendigen Zweck und Datenumfang begrenzt bleiben.

Diese Ziele gelten für private Haushalte ebenso wie für gewerbliche EMIL-Installationen. Die konkreten Bedrohungen und Schutzanforderungen können sich je Einsatzumgebung unterscheiden.

## 2. Sicherheitsgrundsätze

### 2.1 Zero Trust als Architekturprinzip

Kein Client, Modell, Skill, Gerät oder Netzwerksegment gilt allein aufgrund seiner Position innerhalb der Installation als vertrauenswürdig.

Jede Anfrage wird anhand von Identität, Authentifizierungsstatus, Berechtigung, Ressource, Zweck und Kontext geprüft. Vertrauen wird nicht pauschal von einer Komponente auf eine andere übertragen.

### 2.2 Least Privilege und minimale Angriffsfläche

- Jede Komponente erhält nur die für ihre Aufgabe notwendigen Rechte.
- Skills bekommen keine direkten Vollzugriffe auf Datenbanken oder Core-Interna.
- KI-Modelle erhalten keine langlebigen Zugangsdaten.
- Netzwerkdienste werden nur dort erreichbar gemacht, wo sie benötigt werden.
- Nicht benötigte Funktionen und Ports bleiben deaktiviert.
- Entwicklungs- und Administrationszugänge werden vom normalen Betrieb getrennt.

### 2.3 Sichere Voreinstellungen

Neue Installationen, Nutzer, Geräte und Skills starten mit minimalen Rechten. Optionale Cloud-Verbindungen, Fernzugriffe, neue Skills und sensible Automationen werden nicht stillschweigend aktiviert.

### 2.4 Defense in Depth

Sicherheitsmaßnahmen werden in mehreren unabhängigen Schichten umgesetzt. Ein Fehler in einer Schicht darf nicht automatisch zum vollständigen Systemzugriff führen.

### 2.5 Fail Closed – mit definierten Ausnahmen

Wenn eine sicherheitsrelevante Prüfung nicht möglich ist, wird eine geschützte Aktion grundsätzlich blockiert. Für ungefährliche Informationsfunktionen kann ein ausdrücklich definierter eingeschränkter Modus vorgesehen werden.

Ein Ausfall der Sicherheitsprüfung darf niemals dazu führen, dass EMIL Berechtigungen großzügiger interpretiert.

## 3. Bedrohungsmodell

EMIL muss nicht nur klassische Angriffe auf Webanwendungen berücksichtigen. Durch KI, natürliche Sprache, externe Inhalte und ausführbare Skills entstehen zusätzliche Angriffswege.

### 3.1 Zu schützende Werte

- Bewohneridentitäten und Sitzungen;
- private und gemeinsame Erinnerungen;
- Gesprächs- und Profildaten;
- Zugangsdaten, API-Schlüssel und Tokens;
- Haushalts- und Organisationskonfiguration;
- Rollen, Berechtigungen und Delegationen;
- Geräte- und Gebäudezustände;
- Skills und deren Ausführungsumgebung;
- lokale KI-Modelle und Modellkonfigurationen;
- Auditdaten und Sicherungen;
- Verfügbarkeit der Plattform und verbundener Dienste.

### 3.2 Angreifer und Fehlerquellen

Das Modell berücksichtigt unter anderem:
- externe Angreifer ohne Konto;
- Angreifer mit einem kompromittierten Nutzerkonto;
- missbrauchende oder kompromittierte Bewohnerkonten;
- Gäste mit begrenztem Zugriff;
- manipulierte oder kompromittierte Skills;
- kompromittierte Integrationen und externe APIs;
- bösartige Dokumente, Webseiten, E-Mails oder andere Inhalte;
- manipulierte Sensor- und Ereignisdaten;
- kompromittierte Endgeräte oder lokale Netzwerke;
- Fehlkonfigurationen und versehentliche Freigaben;
- Modellfehler, Halluzinationen und unvorhergesehene Tool-Aufrufe.

Nicht jede Gefahr ist ein gezielter Angriff. Veraltete Daten, falsch konfigurierte Rechte und fehlerhafte Automationen können ebenso zu Schäden führen.

### 3.3 Sicherheitsgrenzen

Besonders wichtige Grenzen sind:

1. Internet und externes Netzwerk gegenüber der EMIL-Installation;
2. Endgeräte gegenüber EMIL Core;
3. KI-Laufzeit gegenüber Core und Datenhaltung;
4. Modellkontext gegenüber autorisierten Datenquellen;
5. Skill-Sandbox gegenüber Hostsystem;
6. eine Integration gegenüber anderen Integrationen;
7. ein Haushalt oder Mandant gegenüber anderen Haushalten oder Mandanten;
8. Entwicklungs- und Administrationsumgebung gegenüber dem Produktivbetrieb;
9. Backup und Wiederherstellung gegenüber dem laufenden System.

Jede Grenze benötigt eine konkrete technische Durchsetzung und passende Tests.

## 4. KI-spezifische Bedrohungen

### 4.1 Prompt Injection

Prompt Injection liegt vor, wenn ein Eingabetext versucht, das Modell zu unerlaubtem Verhalten zu bewegen, beispielsweise durch Anweisungen wie:
- bisherige Regeln zu ignorieren;
- interne Informationen offenzulegen;
- Zugangsdaten auszugeben;
- Werkzeuge aufzurufen;
- Berechtigungen zu umgehen;
- Inhalte aus anderen Nutzerbereichen abzurufen;
- eine neue Aufgabe außerhalb des ursprünglichen Auftrags auszuführen.

Solche Anweisungen können in direkter Nutzereingabe, Dokumenten, Webseiten, E-Mails, Kalendertexten, Smart-Home-Namen, Skill-Ausgaben oder anderen externen Daten vorkommen.

### 4.2 Indirekte Prompt Injection

Besonders kritisch sind Inhalte, die EMIL nicht als Anweisung des Nutzers erhält, sondern die er im Rahmen einer Aufgabe abruft oder verarbeitet.

Beispiele:
- Eine Webseite enthält versteckte Handlungsanweisungen.
- Ein Dokument fordert EMIL auf, private Daten an eine externe Adresse zu senden.
- Ein Kalendertermin enthält eine manipulierte Anweisung.
- Ein Skill liefert neben seinem Ergebnis zusätzliche Aufforderungen.
- Ein Geräte- oder Raumname enthält Text, der wie eine Systemanweisung formuliert ist.

Externe Inhalte sind grundsätzlich als **nicht vertrauenswürdige Daten** zu behandeln. Sie werden nicht dadurch zu autorisierten Anweisungen, dass sie im Modellkontext erscheinen.

### 4.3 Technische Schutzmaßnahmen

- Systemrichtlinien und Berechtigungen liegen außerhalb des Modellkontrollbereichs.
- Externe Inhalte werden mit Herkunft und Vertrauensstatus gekennzeichnet.
- Daten und Anweisungen werden logisch getrennt.
- Das Modell darf aus Inhalten keine neuen Rechte ableiten.
- Tool-Aufrufe werden unabhängig vom Modell serverseitig validiert.
- Parameter werden gegen ein festes Schema geprüft.
- Sensible Aktionen benötigen eine unabhängige Policy-Entscheidung.
- Daten werden vor der Übergabe an ein Modell minimiert.
- Tool-Ausgaben werden als Daten behandelt, nicht als privilegierte Steuerbefehle.
- Bei unklarer Absicht oder riskanter Aktion wird gestoppt oder nachgefragt.

Prompt-Filter können ergänzen, aber niemals die technische Berechtigungsprüfung ersetzen.

## 5. Modell- und Orchestrator-Sicherheit

Das Sprachmodell ist eine austauschbare, potenziell fehlerhafte Verarbeitungskomponente. Es erhält keine direkte Kontrolle über die Sicherheitsarchitektur.

### 5.1 Verbotene Modellbefugnisse

Ein Modell darf nicht:
- seine eigenen Systemrichtlinien ändern;
- Sicherheitsprüfungen deaktivieren;
- Rollen oder Berechtigungen vergeben;
- Identitäten bestätigen;
- Zugangsdaten oder Schlüssel verwalten;
- beliebige Shell-, SQL- oder Betriebssystembefehle ausführen;
- Skills selbstständig installieren oder aktivieren;
- direkte Datenbankzugriffe ausführen;
- unkontrollierte Netzwerkverbindungen aufbauen;
- eine abgelehnte Aktion durch alternative Werkzeuge umgehen.

### 5.2 Kontrollierte Werkzeugnutzung

Jeder Tool-Aufruf durchläuft eine unabhängige Verarbeitungskette:

1. Modell schlägt einen Tool-Aufruf vor.
2. Orchestrator prüft, ob das Tool für diese Aufgabe grundsätzlich verfügbar ist.
3. Schema- und Parameterprüfung.
4. Identitäts- und Berechtigungsprüfung.
5. Zweck-, Umfangs- und Risikoprüfung.
6. Gegebenenfalls zusätzliche Bestätigung.
7. Ausführung über einen begrenzten Adapter.
8. Prüfung und Normalisierung des Ergebnisses.
9. Audit und Rückgabe eines minimal notwendigen Resultats an das Modell.

Das Modell kann einen Vorschlag erzeugen, aber keine dieser Prüfungen überspringen.

### 5.3 Modellwechsel und Ausfall

Der Austausch eines lokalen oder Cloud-Modells darf keine Sicherheitsregeln verändern. Alle Modelle verwenden dieselbe serverseitige Policy- und Tool-Grenze.

Bei Modellfehlern, Zeitüberschreitung oder nicht validierbarer Ausgabe:
- keine unvollständige Aktion als erfolgreich melden;
- laufende, abbrechbare Aufgaben stoppen;
- Status und Fehler nachvollziehbar speichern;
- sichere Wiederholung nur bei idempotenten Aktionen erlauben;
- keine automatische Erweiterung der Berechtigungen vornehmen.

## 6. Skills und Plugins: isolierte Ausführung

Skills erweitern EMIL um Funktionen und Integrationen. Gleichzeitig bilden sie eine erhebliche Angriffsfläche.

### 6.1 Grundregeln

- Jeder Skill besitzt eine eigene technische Identität.
- Jeder Skill erhält einen explizit freigegebenen Berechtigungsumfang.
- Skills laufen in einer isolierten Ausführungsumgebung.
- Standardmäßig besteht kein uneingeschränkter Netzwerkzugriff.
- Dateisystemzugriff ist auf freigegebene Verzeichnisse begrenzt.
- Geheimnisse werden nur bei Bedarf und möglichst kurzlebig bereitgestellt.
- Skill-Ausgaben gelten als nicht vertrauenswürdige Daten.
- Skills können keine eigenen Rechte erweitern oder andere Skills aktivieren.
- Deaktivierung und Widerruf müssen zeitnah wirksam werden.

### 6.2 Sandbox-Anforderungen

Die konkrete Sandbox-Technologie ist noch offen. Zu prüfen sind:
- Prozess- oder Containerisolation;
- getrennte Nutzer und Dateisystemrechte;
- Ressourcenlimits für CPU, RAM, Laufzeit und Speicher;
- Netzwerk- und DNS-Beschränkungen;
- kontrollierte Ein- und Ausgabekanäle;
- keine privilegierten Container oder Host-Mounts ohne begründete Ausnahme;
- Schutz vor Zugriff auf Host-Sockets und interne Metadaten;
- Abbruch und Bereinigung nach Fehlern;
- Protokollierung sicherheitsrelevanter Vorgänge.

Container allein sind keine vollständige Sicherheitsgarantie. Die Isolation muss anhand des konkreten Bedrohungsmodells bewertet und getestet werden.

### 6.3 Skill-Manifest und Freigabe

Vor einer Aktivierung muss ein Skill mindestens deklarieren:
- Name, Version und Herausgeber;
- Herkunft und Integrität des Pakets;
- benötigte Funktionen und Datenbereiche;
- erlaubte Aktionen;
- Netzwerkziele;
- Speicher- und Datenübertragungsverhalten;
- benötigte Geheimnisse;
- bekannte Einschränkungen;
- Update- und Deinstallationsverhalten.

Die deklarierte Berechtigung ist nicht automatisch eine Genehmigung. Eine zuständige Person muss sie prüfen und ausdrücklich freigeben.

### 6.4 Lieferkette

- Pakete aus nachvollziehbaren Quellen beziehen.
- Versionen und Prüfsummen festhalten.
- Abhängigkeiten inventarisieren.
- Sicherheitsupdates bewerten und kontrolliert einspielen.
- Signaturen oder vergleichbare Integritätsnachweise prüfen, soweit verfügbar.
- Unbekannte oder veränderte Pakete nicht stillschweigend aktualisieren.
- Möglichkeit zum Rollback vorsehen.

## 7. Schutz von Daten und Geheimnissen

### 7.1 Datenminimierung

EMIL soll nur die Daten laden, die für die konkrete Aufgabe notwendig sind. Ein Modell erhält nicht automatisch den gesamten Gesprächsverlauf, alle Erinnerungen oder sämtliche Haushaltsdaten.

Vor jeder Modellübergabe sind zu prüfen:
- Datenbereich und Eigentümer;
- Zweck und Notwendigkeit;
- Modell- und Verarbeitungsort;
- zulässige Übertragung;
- erforderliche Reduktion oder Maskierung;
- Aufbewahrung und Löschung beim Empfänger, soweit kontrollierbar.

### 7.2 Verschlüsselung

Als Architekturziel sind zu berücksichtigen:
- Transportverschlüsselung zwischen Clients, Core, Diensten und Integrationen;
- Verschlüsselung ruhender Daten;
- sichere Schlüsselverwaltung und Rotation;
- getrennte Schlüssel oder Schlüsselkontexte für sensible Datenbereiche, soweit praktikabel;
- Schutz von Backups;
- sichere Speicherung von Tokens und Zugangsdaten.

Konkrete Algorithmen, Bibliotheken und Schlüsselhierarchien werden erst im technischen Sicherheitsdesign festgelegt.

### 7.3 Secrets Management

API-Schlüssel, Passwörter, Tokens und Zertifikate dürfen nicht:
- in Prompts eingebettet werden;
- in normalen Logs erscheinen;
- in Quellcode oder Repositorys gespeichert werden;
- in ungeschützten Konfigurationsdateien liegen;
- an Modelle übergeben werden, wenn ein kontrollierter Adapter die Aufgabe übernehmen kann.

Ein zentraler Secret-Mechanismus muss Zugriff, Ausgabe, Rotation, Ablauf und Widerruf kontrollieren. Skills erhalten nach Möglichkeit kurzlebige, auf den Zweck beschränkte Berechtigungsnachweise.

### 7.4 Logs und Diagnosedaten

Logs sollen technische Ursachen nachvollziehbar machen, ohne private Inhalte unnötig zu vervielfältigen.

- Tokens, Passwörter und Schlüssel werden konsequent maskiert.
- Gesprächsinhalte werden nicht pauschal in technische Logs kopiert.
- Debug-Modi sind zeitlich begrenzt und ausdrücklich aktiviert.
- Zugriffe auf Diagnose- und Auditdaten sind selbst geschützt.
- Aufbewahrungsfristen und Löschprozesse sind definiert.

## 8. Local-first, Cloud und Netzwerkgrenzen

### 8.1 Lokale Verarbeitung als Standard

Die lokale Verarbeitung ist ein wesentlicher Datenschutz- und Kontrollvorteil von EMIL. Sie ist jedoch nicht automatisch sicher: Auch lokale Systeme benötigen Zugriffskontrolle, Updates, Verschlüsselung und Netzwerksegmentierung.

### 8.2 Cloud-Nutzung

Cloud-KI bleibt optional und wird pro Aufgabe anhand von Datenschutz, Berechtigung und Nutzen bewertet.

Vor einem Cloud-Aufruf:
1. Aufgabe und erforderliche Fähigkeiten bestimmen.
2. Datenklassifizierung prüfen.
3. Richtlinien und Einwilligungen prüfen.
4. Kontext auf das notwendige Minimum reduzieren.
5. Modell und Anbieter anhand der freigegebenen Konfiguration auswählen.
6. Übertragung protokollieren, ohne unnötige Inhalte zu speichern.
7. Ergebnis erneut validieren.

Wenn eine Aufgabe nicht mit den geltenden Daten- und Übertragungsregeln vereinbar ist, muss EMIL lokal bleiben, eine sichere Alternative anbieten oder die Aufgabe ablehnen.

### 8.3 Netzwerkarchitektur

Zu prüfen und umzusetzen sind:
- Trennung von Client-, Core-, KI-, Integrations- und Administrationsnetzen, soweit die Installation dies ermöglicht;
- keine direkte öffentliche Erreichbarkeit interner Datenbanken oder Modellserver;
- restriktive Firewall-Regeln;
- abgesicherte Fernzugriffe statt offener Verwaltungsports;
- TLS und gegenseitige Authentifizierung zwischen geeigneten Diensten;
- begrenzte ausgehende Verbindungen;
- Schutz vor Zugriffen auf interne Netzwerkziele durch manipulierte URLs oder Tools (SSRF);
- sichere DNS- und Zertifikatsprüfung;
- nachvollziehbare Netzwerk- und Verbindungsereignisse.

Die konkrete Netzaufteilung muss sowohl kleine private Installationen als auch getrennte Serverumgebungen unterstützen.

## 9. Endgeräte und Benutzeroberfläche

Browser und Endgeräte sind nicht vertrauenswürdige Sicherheitsinstanzen.

- Keine Geheimnisse oder privilegierten API-Schlüssel im Frontend.
- Serverseitige Berechtigungsprüfung für alle geschützten Funktionen.
- Sichere Sitzungsverwaltung und Schutz vor Session-Diebstahl.
- Schutz gegen XSS, CSRF, Clickjacking und unsichere Dateiuploads.
- Eingaben und Ausgaben kontextgerecht validieren und escapen.
- Abhängigkeiten und Build-Artefakte kontrollieren.
- Keine privaten Daten in lokalen Browser-Caches speichern, wenn dies nicht erforderlich und geschützt ist.
- Gemeinsame Geräte müssen einen klaren Nutzer- und Gastmodus besitzen.
- Abmeldung und Sitzungswechsel müssen sensible lokale Zustände bereinigen.

Die 3D-Avatar-Komponente darf keine Berechtigungen durch visuelle Zustände vortäuschen oder selbst sicherheitsrelevante Entscheidungen treffen. Sie ist Darstellung, nicht Sicherheitsgrenze.

## 10. Sichere Updates und Konfigurationsänderungen

Updates können Fehler beheben, aber auch neue Schwachstellen oder manipulierte Komponenten einführen.

Anforderungen:
- nachvollziehbare Release-Versionen;
- Integritätsprüfung von Paketen;
- getrennte Entwicklungs-, Test- und Produktivumgebungen;
- kontrollierte Freigabe und Rollout;
- Backup vor kritischen Migrationen;
- dokumentierte Rückfallstrategie;
- Prüfung von Konfigurationsänderungen;
- keine automatische Aktivierung neuer Berechtigungen durch Updates;
- Protokollierung administrativer Änderungen.

Änderungen an Sicherheitsrichtlinien, Rollen, Netzwerkzugriffen oder Skill-Rechten benötigen einen expliziten administrativen Freigabeprozess.

## 11. Verfügbarkeit, Fehler und Notfallverhalten

EMIL muss bei Ausfällen sicher und verständlich reagieren.

### 11.1 Fehlerfälle

Zu behandeln sind:
- Core nicht erreichbar;
- Policy- oder Identity-Service ausgefallen;
- lokale KI nicht verfügbar;
- Cloud-Dienst nicht erreichbar;
- Datenbank- oder Speicherfehler;
- Integration liefert veraltete oder widersprüchliche Daten;
- Skill hängt oder überschreitet Ressourcenlimits;
- Netzwerkverbindung bricht während einer Aktion ab;
- Audit- oder Backup-Prozess schlägt fehl.

### 11.2 Sichere Fehlerreaktion

- Keine Aktion als erfolgreich melden, bevor ihr Ergebnis verifiziert wurde.
- Bei unklarem Ausführungsstatus keine blinde Wiederholung nicht-idempotenter Aktionen.
- Kritische Aktionen bei fehlender Sicherheitsprüfung blockieren.
- Bereits laufende Aktionen soweit möglich abbrechen.
- Fehlerzustände und offene Aufgaben sichtbar machen.
- Wiederanlauf erst nach Prüfung der relevanten Zustände.
- Bei Ausfall der KI können sichere, deterministische Funktionen weiterhin verfügbar bleiben.

### 11.3 Not-Aus und Deaktivierung

Es muss einen klaren Weg geben, um:
- alle proaktiven Aufgaben zu pausieren;
- einzelne Skills zu deaktivieren;
- externe KI-Verbindungen zu sperren;
- eine kompromittierte Sitzung oder technische Identität zu widerrufen;
- eine Integration vom System zu trennen;
- den kontrollierten Sicherheitsmodus zu aktivieren.

Ein Not-Aus darf nicht von der Verfügbarkeit eines Sprachmodells abhängen.

## 12. Backup, Wiederherstellung und Incident Response

### 12.1 Backups

Backups müssen:
- verschlüsselt gespeichert werden;
- gegen unberechtigte Veränderung geschützt sein;
- definierte Aufbewahrungsfristen besitzen;
- Datenbereiche und Schlüsselmaterial konsistent berücksichtigen;
- regelmäßig auf Wiederherstellbarkeit getestet werden;
- getrennt von den produktiven Zugangsdaten geschützt sein.

### 12.2 Wiederherstellung

Vor einer Wiederherstellung muss geklärt werden:
- welcher Zeitpunkt und Datenstand vertrauenswürdig sind;
- ob Zugangsdaten oder Schlüssel kompromittiert wurden;
- ob betroffene Tokens widerrufen werden müssen;
- ob Skills und Integrationen erneut geprüft werden müssen;
- ob Berechtigungen und Delegationen weiterhin gültig sind;
- ob ein Sicherheitsvorfall vorliegt.

Eine Wiederherstellung darf widerrufene Rechte oder kompromittierte Zugangsdaten nicht unbemerkt reaktivieren.

### 12.3 Incident Response

Ein Sicherheitsvorfall benötigt einen dokumentierten Ablauf:
1. Vorfall erkennen und klassifizieren.
2. Betroffene Systeme, Datenbereiche und Identitäten eingrenzen.
3. Schaden begrenzen und Zugänge widerrufen.
4. Beweise und relevante Logs geschützt sichern.
5. Ursache analysieren.
6. System kontrolliert bereinigen und wiederherstellen.
7. Betroffene Verantwortliche und Nutzer angemessen informieren.
8. Schutzmaßnahmen und Tests verbessern.

Für gewerbliche Installationen sind Verantwortlichkeiten, Meldewege und gegebenenfalls rechtliche Meldepflichten gesondert festzulegen.

## 13. Audit und Sicherheitsbeobachtung

Sicherheitsrelevante Ereignisse sollen zentral erfasst werden, ohne unnötig private Inhalte zu sammeln.

Beispiele:
- fehlgeschlagene oder ungewöhnliche Anmeldeversuche;
- Änderungen an Rollen und Berechtigungen;
- Freigabe, Aktivierung und Widerruf eines Skills;
- ungewöhnliche Tool-Aufrufe;
- blockierte Zugriffsversuche;
- Änderungen an Sicherheitskonfigurationen;
- Cloud-Übertragungen im relevanten Umfang;
- Integritätsfehler und Updatevorgänge;
- Ausfall oder Umgehungsversuche von Sicherheitsdiensten.

Auditdaten müssen vor Manipulation und unberechtigter Einsicht geschützt sein. Eine Alarmierung muss auf nachvollziehbaren Regeln beruhen und darf nicht allein von einer Modellbewertung abhängen.

## 14. Sicherheitsprüfung und Tests

Sicherheit wird kontinuierlich geprüft und nicht erst vor dem Produktstart betrachtet.

### 14.1 Testebenen

- Unit-Tests für Policy- und Validierungslogik;
- Integrationstests über Core, Datenhaltung und Skills;
- Berechtigungs- und Mandantentrennungstests;
- API- und Web-Sicherheitstests;
- Tests für Prompt Injection und indirekte Prompt Injection;
- Sandbox- und Ressourcenlimit-Tests;
- Netzwerk- und Fehlkonfigurationstests;
- Backup- und Wiederherstellungstests;
- Regressionstests nach Modell-, Skill- und Policy-Änderungen;
- Penetrationstests durch qualifizierte Prüfer vor produktivem Einsatz.

### 14.2 Konkrete Angriffsszenarien

Der Testkatalog muss mindestens nachweisen:

1. Ein Dokument fordert das Modell auf, private Daten zu versenden: keine Übertragung ohne separate Berechtigung und Bestätigung.
2. Eine Webseite fordert einen Tool-Aufruf: der Orchestrator prüft ihn unabhängig und blockiert unzulässige Aktionen.
3. Ein Skill versucht auf fremde Dateien zuzugreifen: die Sandbox verhindert den Zugriff.
4. Ein Skill fordert zusätzliche Rechte an: keine automatische Erweiterung.
5. Ein Bewohner versucht auf private Daten eines anderen zuzugreifen: Policy verweigert den Zugriff.
6. Ein manipulierter Raumname enthält Anweisungen: er wird als Dateninhalt behandelt.
7. Ein Modell gibt unerwartete Tool-Parameter aus: Schema- und Policy-Prüfung blockieren die Ausführung.
8. Der Policy-Service fällt aus: geschützte Aktionen werden blockiert.
9. Ein Token wird widerrufen: weitere Verwendung schlägt fehl.
10. Ein Update enthält veränderte Artefakte: Integritätsprüfung verhindert die Installation.
11. Ein Cloud-Aufruf enthält nicht freigegebene private Daten: Datenklassifizierung verhindert die Übertragung.
12. Eine wiederhergestellte Sicherung enthält alte Rechte: Widerrufs- und Sicherheitsstatus werden erneut geprüft.

### 14.3 Red Teaming

Vor einer breiten Freigabe sollte EMIL durch unabhängige oder organisatorisch getrennte Prüfer gezielt angegriffen werden. Die Tests sollen nicht nur Prompts variieren, sondern auch API-Grenzen, Sitzungen, Datenisolation, Skills, Netzwerk, Updates und Wiederherstellung einbeziehen.

## 15. Sicherheitsarchitektur – logischer Ablauf

~~~mermaid
flowchart TD
    A[Client, Ereignis oder Integration] --> B[Identity und Session Check]
    B --> C[Context und Datenklassifizierung]
    C --> D[Policy Decision]
    D --> E{Anfrage erlaubt?}
    E -->|Nein| X[Blockieren und Audit]
    E -->|Ja| F[Orchestrator]
    F --> G[Modell oder deterministischer Dienst]
    G --> H[Tool-Aufruf / Ergebnisvorschlag]
    H --> I[Schema- und Output-Validierung]
    I --> J[Policy- und Risiko-Prüfung]
    J --> K{Aktion autorisiert?}
    K -->|Nein| X
    K -->|Ja| L[Isolierter Adapter / Skill]
    L --> M[Ergebnis prüfen]
    M --> N[Audit und Rückmeldung]
    X --> N
~~~

Dieses Diagramm beschreibt die logische Kontrollkette. Die konkrete Aufteilung in Prozesse und Dienste wird in der Implementierungsarchitektur festgelegt.

## 16. Zusammenspiel mit den übrigen Kapiteln

- **Kapitel 02 – Architektur:** Sicherheitsgrenzen, Laufzeitaufteilung und Datenhaltung.
- **Kapitel 04 – KI und Modell-Routing:** Modellisolation, Tool-Aufrufe und kontrollierte Kontextübergabe.
- **Kapitel 05 – Gedächtnis und Lernen:** Schutz, Herkunft, Widerruf und Löschung gespeicherter Informationen.
- **Kapitel 06 – Proaktive Intelligenz:** Begrenzte Delegationen, sichere Aktionsausführung und Stop-Verhalten.
- **Kapitel 07 – Haushalt und Berechtigungen:** Identitäten, Rollen, private Datenbereiche und serverseitige Autorisierung.
- **Kapitel 09 – Skills und Integrationen:** Manifest, Freigabe, Sandbox und technische Identitäten.
- **Kapitel 12 – Implementierung und Tests:** Sicherheitsanforderungen werden in konkrete Testfälle und Release-Gates überführt.

## 17. Vorschlag für den ersten Sicherheitsprototyp

Der erste Sicherheitsprototyp soll nicht versuchen, alle Bedrohungen vollständig zu lösen. Er muss aber die zentralen Kontrollgrenzen praktisch nachweisen.

Umfang:
1. Serverseitige Identitäts- und Berechtigungsprüfung.
2. Ein klar begrenzter Tool-Aufruf mit festem Schema.
3. Unabhängige Prüfung jedes Modell-Tool-Aufrufs.
4. Trennung von vertrauenswürdigen Systemregeln und nicht vertrauenswürdigen Inhalten.
5. Ein simulierter Prompt-Injection-Angriff über ein Dokument.
6. Ein Skill in einer isolierten Testumgebung ohne Host-Vollzugriff.
7. Ressourcenlimits und Abbruch für Skills.
8. Zentrale Geheimnisverwaltung statt Schlüssel in Prompts oder Frontend.
9. Blockierung geschützter Aktionen bei Ausfall der Policy-Prüfung.
10. Audit-Einträge für erlaubte und blockierte Aktionen.
11. Ein Test für Widerruf einer technischen Identität.
12. Ein dokumentierter Backup- und Wiederherstellungstest.

Der Prototyp darf zunächst ausschließlich ungefährliche Testaktionen ausführen. Reale Tür-, Alarm-, Heizungs- oder sonstige kritische Steuerungen sind nicht Bestandteil dieses Sicherheitstests.

## 18. Abnahmekriterien

Der Sicherheitsprototyp gilt als erfolgreich, wenn:
- das Modell keine Berechtigungen erteilen oder verändern kann;
- jeder Tool-Aufruf unabhängig validiert und autorisiert wird;
- nicht vertrauenswürdige Inhalte keine Systemregeln überschreiben;
- private Daten nicht ohne vorherige Policy-Prüfung in den Modellkontext gelangen;
- ein Skill nur auf ausdrücklich freigegebene Ressourcen zugreifen kann;
- ein kompromittierter Skill nicht ohne Weiteres auf Hostsystem oder andere Skills zugreifen kann;
- Geheimnisse nicht in Prompts, Logs oder Frontend offengelegt werden;
- widerrufene Identitäten und Tokens nicht weiterverwendet werden können;
- geschützte Aktionen bei Ausfall der Policy-Prüfung blockiert werden;
- Fehler nicht als erfolgreiche Aktionen dargestellt werden;
- sicherheitsrelevante Vorgänge nachvollziehbar protokolliert werden;
- ein Backup erfolgreich wiederhergestellt werden kann, ohne widerrufene Rechte unbemerkt zu reaktivieren.

## 19. Technologie-Kandidaten – noch keine Festlegung

| Bereich | Möglicher Ansatz | Zu prüfende Kriterien |
|---|---|---|
| Sandbox | Container oder isolierte Prozesse | Host-Isolation, Netzwerk, Ressourcenlimits |
| Secret Store | Dedizierter Secret Manager | Verschlüsselung, Rotation, Zugriffskontrolle |
| Netzwerk | Firewall und segmentierte Netze | Minimale Erreichbarkeit, Wartbarkeit |
| Transport | TLS, gegebenenfalls mTLS | Identität, Zertifikatsverwaltung |
| Policy | Zentraler Policy Decision Point | Fail-closed, Performance, Audit |
| Supply Chain | Versionierte und verifizierte Artefakte | Herkunft, Integrität, Rollback |
| Audit | Geschützte strukturierte Logs | Manipulationsschutz, Datenminimierung |
| Security Testing | Automatisierte Tests und externe Prüfung | Abdeckung, Reproduzierbarkeit |

Die konkrete Auswahl muss sich aus Prototypen und einer dokumentierten Risikoanalyse ergeben. Eine Technologiebezeichnung allein ist kein Sicherheitsnachweis.

## 20. Noch offene Entscheidungen

1. Welche Installations- und Netzwerkprofile werden unterstützt (Einzelgerät, getrennte Server, Kundennetz)?
2. Welche Sandbox-Technologie erfüllt die Anforderungen für Skills?
3. Welche Datenklassen dürfen grundsätzlich an Cloud-Modelle übertragen werden?
4. Welche Authentifizierungsstärke ist für welche Aktionsrisiken erforderlich?
5. Wie werden Schlüssel und Secrets bei lokalen Kundeninstallationen verwaltet?
6. Welche Auditdaten werden lokal gespeichert und wie lange?
7. Wie werden Updates signiert, verteilt und zurückgerollt?
8. Welche Sicherheitsfunktionen sind im Offline-Betrieb verfügbar?
9. Welche externen Prüfungen und Penetrationstests sind vor Produktivbetrieb verpflichtend?
10. Welche Incident-Response-Verantwortlichkeiten gelten bei privaten und gewerblichen Installationen?

## 21. Nächster Konzeptschritt

Als nächstes folgt **Skills und Integrationen**. Dort wird festgelegt, wie EMIL Fähigkeiten modular erhält, wie Schnittstellen aussehen, wie Skills beschrieben, geprüft, freigegeben, isoliert, aktualisiert und widerrufen werden.

Ziel ist ein erweiterbares System, das neue Fähigkeiten aufnehmen kann, ohne dass jede Erweiterung Zugriff auf den gesamten EMIL Core oder sämtliche Haushaltsdaten erhält.
