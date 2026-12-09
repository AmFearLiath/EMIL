# 05 – Gedächtnis und Lernen

Dieses Kapitel beschreibt, wie EMIL Informationen über Gespräche und Zeiträume hinweg verwaltet, relevante Erinnerungen wiederfindet und aus bestätigten Erfahrungen lernen kann.

Das Gedächtnis ist kein ungefiltertes Archiv aller Gespräche. Es ist ein kontrolliertes Wissenssystem mit Herkunft, Gültigkeit, Sichtbarkeit, Zweck und Lebenszyklus für jeden gespeicherten Eintrag.

## 1. Leitprinzip: Erinnern mit Verantwortung

EMIL soll sich an relevante Dinge erinnern können, ohne alles dauerhaft zu speichern.

Daraus folgen grundlegende Regeln:
- Nicht jede Nachricht wird automatisch zur Erinnerung.
- Gesprächsverlauf und Langzeitgedächtnis sind unterschiedliche Datenbestände.
- Gemeinsames Haushaltswissen und persönliche Bewohnererinnerungen bleiben getrennt.
- Bestätigte Fakten, ausdrückliche Wünsche, Beobachtungen und Vermutungen werden unterschiedlich behandelt.
- Jede Erinnerung benötigt eine nachvollziehbare Herkunft und einen klaren Geltungsbereich.
- Bewohner können einsehen, korrigieren und löschen, was EMIL über sie gespeichert hat – soweit keine eng begrenzten gesetzlichen oder sicherheitsbezogenen Aufbewahrungspflichten entgegenstehen.
- Eine gelöschte oder widerrufene Erinnerung darf nicht über einen Suchindex, eine Zusammenfassung oder einen Cache unbemerkt weiterverwendet werden.
- Das Gedächtnis darf keine Berechtigungen erweitern.

**Merksatz: EMIL darf aus Erfahrungen lernen, aber er darf nicht heimlich aus jeder Unterhaltung ein dauerhaftes Profil bauen.**

## 2. Gedächtnisebenen

Es ist sinnvoll, mehrere Gedächtnisarten zu unterscheiden. Sie haben unterschiedliche Zwecke, Speicherfristen und Zugriffsregeln.

### 2.1 Aktueller Gesprächskontext

Enthält Informationen, die für die laufende Unterhaltung benötigt werden:
- aktuelle Anfrage und bisherige Nachrichten;
- Bezugnahmen wie „das“, „dort“ oder „wie vorhin“;
- temporäre Zwischenergebnisse;
- offene Rückfragen und aktuelle Gesprächsziele.

Dieser Kontext ist zunächst nur für die Unterhaltung bestimmt. Er wird nicht automatisch in das Langzeitgedächtnis übernommen.

### 2.2 Kurzfristiger Arbeitskontext

Enthält vorübergehend benötigte Informationen für eine laufende Aufgabe:
- Zwischenschritte einer Planung;
- Ergebnisse eines autorisierten Skill-Aufrufs;
- temporäre Messwerte;
- noch nicht abgeschlossene Entscheidungen;
- vorübergehende Gesprächs- oder Aufgabenparameter.

Nach Abschluss oder Ablauf der Aufgabe werden diese Daten gelöscht oder – falls ein dauerhafter Nutzen besteht und die Regeln es erlauben – in eine geeignete Erinnerungsform überführt.

### 2.3 Episodisches Gedächtnis

Beschreibt konkrete Ereignisse und Erfahrungen:
- „Am Samstag wurde der Garten bewässert.“
- „Der Bewohner hat die vorgeschlagene Routine abgelehnt.“
- „Die Heizung wurde wegen eines offenen Fensters nicht automatisch geregelt.“

Episoden benötigen Zeitbezug, Quelle, betroffene Personen beziehungsweise Geräte und einen definierten Sichtbarkeitsbereich. Nicht jedes Ereignis muss dauerhaft gespeichert werden.

### 2.4 Semantisches Gedächtnis

Enthält relativ stabile Informationen und Zusammenhänge:
- Haushaltsstruktur und freigegebene Raumzuordnungen;
- bekannte Geräte und deren Funktionen;
- bestätigte Informationen über gemeinsame Abläufe;
- freigegebene Zusammenhänge zwischen Systemen.

Semantische Einträge müssen aktualisierbar sein. Veraltete Informationen dürfen nicht unbegrenzt als aktuell dargestellt werden.

### 2.5 Persönliche Präferenzen und Profile

Enthält individuelle Vorlieben und Einstellungen:
- bevorzugte Sprache und Ansprache;
- persönliche Komforteinstellungen;
- ausdrücklich gewünschte Erinnerungs- oder Benachrichtigungsregeln;
- bestätigte Vorlieben für bestimmte Abläufe.

Diese Daten gehören grundsätzlich in den persönlichen Bereich des jeweiligen Bewohners. Eine Übernahme in den gemeinsamen Haushalt ist nur mit ausdrücklicher Freigabe zulässig.

### 2.6 Prozedurales Wissen und Routinen

Beschreibt, wie eine freigegebene Aufgabe ausgeführt werden soll:
- Reihenfolge von Schritten;
- Bedingungen und Ausnahmen;
- Zeitfenster;
- benötigte Integrationen;
- erlaubte Aktionen und erforderliche Bestätigungen.

Eine Routine ist kein bloßer Erinnerungstext. Sie ist eine ausführbare Konfiguration und unterliegt deshalb zusätzlich den Berechtigungs-, Sicherheits- und Freigaberegeln der Aktionsarchitektur.

### 2.7 Technische Historie und Auditdaten

Technische Ereignisse wie Modellaufrufe, Zugriffsentscheidungen, Fehler und sicherheitsrelevante Aktionen werden getrennt vom persönlichen Gedächtnis behandelt.

Auditdaten sind nicht automatisch für normale Gespräche abrufbar. Aufbewahrungsfristen, Einsichtsrechte und Löschregeln werden im Sicherheits- und Datenschutzkonzept festgelegt.

## 3. Wissensarten und Vertrauensstatus

EMIL muss erkennen lassen, wie sicher und auf welcher Grundlage eine Information gespeichert wurde.

| Typ | Bedeutung | Beispiel | Verwendung |
|---|---|---|---|
| Bestätigte Tatsache | Explizit bestätigt oder aus verlässlicher Quelle übernommen | „Das Arbeitszimmer befindet sich im Erdgeschoss.“ | Darf im passenden Berechtigungskontext als bekannt gelten |
| Explizite Präferenz | Bewohner hat einen Wunsch ausdrücklich genannt | „Bitte nachts keine Sprachansagen.“ | Als persönliche Einstellung beziehungsweise Regel verwenden |
| Beobachtung | Technisch oder wiederholt wahrgenommen | „Das Licht wird werktags häufig gegen 7 Uhr eingeschaltet.“ | Als Beobachtung kenntlich machen |
| Hypothese | Aus Mustern abgeleitete Vermutung | „Möglicherweise bevorzugt der Bewohner morgens gedimmtes Licht.“ | Nur vorsichtig für Vorschläge nutzen; nicht als Tatsache ausgeben |
| Vorläufige Information | Noch nicht bestätigt oder möglicherweise unvollständig | „Der Termin könnte am Freitag stattfinden.“ | Mit Unsicherheit und Ablaufdatum führen |
| Externe Information | Aus einem Dienst, Dokument oder einer Integration | Gerätestatus oder Kalenderdaten | Quelle, Aktualität und Zugriffsrecht berücksichtigen |

Eine hohe statistische Wahrscheinlichkeit macht eine Hypothese nicht automatisch zu einer bestätigten Tatsache.

### Bestätigung und Korrektur

EMIL kann eine Vermutung zur Bestätigung anbieten, zum Beispiel:

„Mir ist aufgefallen, dass du die Beleuchtung abends häufig dimmst. Soll ich mir merken, dass du abends gedämpftes Licht bevorzugst?“

Erst nach einer eindeutigen Zustimmung wird daraus eine bestätigte persönliche Präferenz. Eine Ablehnung darf nicht als Bestätigung interpretiert werden.

## 4. Geltungsbereiche und Datenisolation

Jeder Gedächtniseintrag erhält einen eindeutigen Geltungsbereich.

### 4.1 Globale Assistenteninformationen

Enthalten nur freigegebene, für alle Haushalte beziehungsweise Installationen gültige Informationen über die Produktkonfiguration und Assistentenidentität. Kundendaten gehören nicht in diesen Bereich.

### 4.2 Gemeinsamer Haushaltsbereich

Enthält ausdrücklich gemeinschaftlich nutzbare Informationen:
- freigegebene Raum- und Geräteinformationen;
- gemeinsame Aufgaben und Routinen;
- gemeinsam vereinbarte Präferenzen;
- Informationen, die ein Bewohner bewusst mit dem Haushalt teilt.

### 4.3 Persönlicher Bewohnerbereich

Enthält Informationen, die nur dem betreffenden Bewohner und ausdrücklich berechtigten Personen zugänglich sind:
- private Erinnerungen;
- persönliche Präferenzen;
- individuelle Aufgaben und Termine;
- persönliche Gesprächszusammenfassungen;
- private Notizen.

### 4.4 Temporärer Gastbereich

Gäste erhalten standardmäßig keinen Zugriff auf das Langzeitgedächtnis des Haushalts oder persönlicher Bewohner.

Wenn ein Gast ausdrücklich eine Information für eine Sitzung bereitstellt, bleibt diese zunächst auf den temporären Sitzungskontext begrenzt. Eine dauerhafte Speicherung oder Übernahme in den Haushaltsbereich benötigt eine ausdrückliche Freigabe durch eine berechtigte Person.

### 4.5 Gewerbliche Installationen

Bei gewerblichen EMIL-Installationen werden Mandanten, Organisationen, Teams und individuelle Nutzerbereiche getrennt modelliert. Die privaten Haushaltsregeln lassen sich nicht unverändert auf Unternehmensdaten übertragen. Die konkrete Mandanten- und Rollenarchitektur muss mit dem Gesamtkonzept Keilitz – Smart Living abgestimmt werden.

**Ein gemeinsamer Assistent bedeutet niemals ein gemeinsames, uneingeschränkt lesbares Gedächtnis.**

## 5. Herkunft und Nachvollziehbarkeit

Jede dauerhafte Erinnerung benötigt Metadaten, damit EMIL später erklären kann, woher eine Information stammt.

Mindestens vorzusehen sind:
- eindeutige Erinnerungs-ID;
- Haushalt und gegebenenfalls Bewohner;
- Geltungsbereich und Datenklasse;
- Inhalt beziehungsweise strukturierter Wert;
- Wissensart und Vertrauensstatus;
- Quelle und Zeitpunkt der Erhebung;
- Zeitpunkt der letzten Bestätigung oder Aktualisierung;
- Gültigkeitsbeginn und optionales Ablaufdatum;
- Zweck und erlaubte Verwendungsbereiche;
- Erstellungs- und Änderungszeitpunkt;
- Status wie aktiv, abgelaufen, widerrufen oder gelöscht;
- Verknüpfungen zu ersetzten oder widersprechenden Einträgen.

Quellen können beispielsweise sein:
- ausdrückliche Aussage eines Bewohners;
- manuelle Eingabe in der Benutzeroberfläche;
- autorisierte Integration;
- bestätigtes Ergebnis einer Aufgabe;
- wiederholte Beobachtung mit nachvollziehbarer Messquelle.

Ein Modell darf eine Quelle nicht erfinden. Wenn die Herkunft unklar ist, muss der Eintrag als unsicher gekennzeichnet oder verworfen werden.

## 6. Speichern: Was darf ins Langzeitgedächtnis?

Die Speicherung soll über eine kontrollierte Memory-Write-Pipeline laufen.

### Vorgeschlagener Ablauf

1. **Kandidat erkennen:** Ein Gespräch, Ereignis oder eine Aufgabe enthält möglicherweise dauerhaft relevante Information.
2. **Klassifizieren:** Wissensart, Datenklasse und Geltungsbereich bestimmen.
3. **Zweck prüfen:** Gibt es einen konkreten Nutzen für zukünftige Interaktionen?
4. **Berechtigung prüfen:** Darf diese Information für diesen Zweck gespeichert werden?
5. **Sensibilität prüfen:** Handelt es sich um besonders private oder schützenswerte Daten?
6. **Bestätigung einholen:** Bei persönlichen Präferenzen, Vermutungen oder sensiblen Inhalten gegebenenfalls nachfragen.
7. **Normalisieren:** Inhalt knapp, eindeutig und ohne unnötige Gesprächsdetails speichern.
8. **Metadaten ergänzen:** Quelle, Zeit, Gültigkeit und Verwendungszweck festhalten.
9. **Speichern:** Nur im autorisierten Bereich ablegen.
10. **Nachvollziehbarkeit herstellen:** Bewohner können die gespeicherte Information einsehen und gegebenenfalls korrigieren.

### Nicht automatisch speichern

Insbesondere nicht ungefragt:
- vollständige private Gespräche;
- Zugangsdaten, Passwörter oder Geheimnisse;
- besonders sensible persönliche Informationen;
- beiläufige Aussagen ohne erkennbaren dauerhaften Nutzen;
- Vermutungen über Gesundheit, Beziehungen, politische oder andere sensible persönliche Merkmale;
- Informationen über andere Personen, für deren Speicherung keine ausreichende Berechtigung besteht.

Für besonders sensible Informationen gelten strengere Regeln. Der Standard ist, sie nicht als normale Langzeiterinnerung zu speichern.

## 7. Abruf: Das Gedächtnis ist kein freier Suchraum

Beim Abruf gilt dieselbe Berechtigungslogik wie beim Speichern.

Der Memory Retrieval Service muss:
1. Identität und Sitzung prüfen;
2. Haushalt und Bewohnerkontext bestimmen;
3. zulässige Datenbereiche festlegen;
4. nur passende Einträge suchen;
5. Berechtigung und Zweck erneut prüfen;
6. Aktualität und Vertrauensstatus berücksichtigen;
7. nur notwendige Ergebnisse an den Context Builder übergeben.

Ein Treffer in einer Datenbank oder einem Vektorindex ist noch keine Zugriffsberechtigung.

### Relevanz statt Datenmenge

Die Suche soll nicht möglichst viele Erinnerungen liefern, sondern die wenigen, die für die aktuelle Aufgabe tatsächlich relevant sind.

Mögliche Kriterien:
- inhaltliche Relevanz;
- zeitliche Aktualität;
- Vertrauensstatus;
- explizite Bestätigung;
- Geltungsbereich;
- Verwendungszweck;
- Ablauf- und Widerrufsstatus.

Ein alter, unbestätigter Eintrag darf eine aktuelle ausdrückliche Aussage nicht automatisch überstimmen.

### Keine unkontrollierte Zusammenfassung

Zusammenfassungen und abgeleitete Profile unterliegen denselben Zugriffsregeln wie ihre Quellen. Aus privaten Informationen erzeugte Zusammenfassungen werden dadurch nicht zu öffentlichen Haushaltsinformationen.

## 8. Lernen aus wiederkehrenden Mustern

EMIL darf Muster erkennen und daraus Vorschläge ableiten. Es soll aber nicht ungefragt jede Gewohnheit als feste Regel übernehmen.

Beispiel:
- Beobachtung: Das Licht im Wohnzimmer wird an mehreren Abenden gedimmt.
- Hypothese: Die Bewohner bevorzugen abends eine geringere Helligkeit.
- Vorschlag: „Soll ich abends automatisch eine gedämpfte Beleuchtung vorschlagen?“
- Bestätigung: Bewohner stimmt einer genau beschriebenen Regel zu.
- Umsetzung: Eine Routine wird mit Bedingungen, Umfang und Widerrufsmöglichkeit angelegt.

### Lernstufen

| Stufe | Verhalten | Dauerhafte Wirkung |
|---|---|---|
| Beobachten | Muster innerhalb erlaubter Daten erkennen | Keine automatische Profiländerung |
| Hypothese bilden | Mögliche Präferenz oder Regel ableiten | Als unsichere Hypothese kennzeichnen |
| Vorschlagen | Bewohner auf Muster aufmerksam machen | Noch keine Automatisierung |
| Bestätigung einholen | Konkrete Präferenz oder Regel abfragen | Nur nach Zustimmung übernehmen |
| Anwenden | Bestätigte Einstellung im erlaubten Umfang nutzen | Regel bleibt einsehbar und widerrufbar |
| Überprüfen | Nach Änderungen oder längerer Zeit nachfragen | Aktualisierung nur kontrolliert |

### Keine manipulative Personalisierung

EMIL soll nicht versuchen, Bewohner durch emotionale Ansprache, künstliche Nähe oder wiederholte Nachfrage zu einer Freigabe zu bewegen. Vorschläge müssen sachlich, dosiert und einfach ablehnbar sein.

## 9. Aktualität, Widersprüche und Verfall

Informationen verändern sich. Das Gedächtnis muss deshalb Aktualität aktiv berücksichtigen.

Regeln:
- Zeitabhängige Informationen erhalten ein Ablaufdatum oder eine Aktualisierungsstrategie.
- Neue explizite Aussagen können ältere Informationen ersetzen, sofern sie denselben Geltungsbereich betreffen.
- Widersprüchliche Informationen werden nicht stillschweigend zusammengeführt.
- Bei unklarer Änderung fragt EMIL nach.
- Eine veraltete Information darf nicht als aktueller Status ausgegeben werden.
- Abgelaufene Beobachtungen und Hypothesen werden nicht mehr für Entscheidungen verwendet.
- Bestätigte Stammdaten bleiben nur so lange gültig, wie ihr Zweck und die Berechtigung bestehen.

Beispiel: Wenn ein Bewohner früher eine bestimmte Raumtemperatur bevorzugt hat, später aber ausdrücklich eine andere nennt, muss EMIL die Präferenz aktualisieren und die Änderung nachvollziehbar behandeln.

## 10. Einsicht, Korrektur, Widerruf und Löschung

Das Gedächtnis benötigt eine verständliche Verwaltungsoberfläche.

Bewohner sollen – entsprechend ihren Rechten – Folgendes tun können:
- alle für sie sichtbaren Erinnerungen einsehen;
- nach Themen, Quelle und Zeitraum filtern;
- erkennen, ob etwas bestätigt, beobachtet oder vermutet ist;
- erfahren, warum EMIL eine Information verwendet;
- falsche Informationen korrigieren;
- eine Erinnerung widerrufen oder löschen;
- eine bestimmte Datenquelle oder Lernfunktion deaktivieren;
- Regeln zur Speicherung und Aufbewahrung konfigurieren.

### Löschung muss systemweit wirksam sein

Eine Löschanforderung darf nicht nur den sichtbaren Datenbankeintrag entfernen. Zu berücksichtigen sind auch:
- Such- und Vektorindizes;
- automatisch erzeugte Zusammenfassungen;
- Cache- und Zwischenspeicher;
- abgeleitete Profile und Hypothesen;
- synchronisierte oder replizierte Speicher;
- Sicherungskopien gemäß definierter Lösch- und Aufbewahrungsstrategie.

Wo eine sofortige physische Entfernung aus Backups technisch nicht möglich ist, müssen Zugriff und Wiederherstellung so geregelt werden, dass gelöschte Daten nicht wieder aktiv werden. Die konkrete Backup-Löschstrategie wird im Betriebs- und Datenschutzkonzept festgelegt.

### Korrektur statt bloßem Überschreiben

Bei relevanten Änderungen sollte die Historie nachvollziehbar bleiben, ohne unnötig alte private Inhalte aufzubewahren. Technische Auditdaten und fachliche Erinnerungshistorie sind dabei getrennt zu behandeln.

## 11. Kinder, Gäste und besondere Schutzbereiche

- Kinder erhalten altersgerechte, begrenzte Gedächtnisfunktionen.
- Eltern beziehungsweise berechtigte Sorgepersonen können Schutzregeln festlegen; daraus folgt kein pauschaler Zugriff auf sämtliche privaten Gesprächsinhalte des Kindes.
- Private Daten der Eltern bleiben für Kinder gesperrt.
- Private Daten von Kindern bleiben entsprechend dem festgelegten Schutz- und Berechtigungsmodell begrenzt.
- Gäste erhalten standardmäßig keinen Zugriff auf gespeicherte Bewohnerinformationen.
- Temporäre Gastinformationen werden nach Ablauf der Sitzung beziehungsweise des ausdrücklich festgelegten Zeitraums entfernt.
- Eine Identitätsunsicherheit darf niemals dazu führen, dass EMIL vorsorglich den gemeinsamen oder privaten Speicherbereich öffnet.

Die genaue Abwägung zwischen Kinderschutz, Privatsphäre, elterlicher Verantwortung und rechtlichen Anforderungen wird im Kapitel Haushalt und Berechtigungen konkretisiert.

## 12. Technische Architektur

Das Gedächtnis wird als eigenständiger Dienst innerhalb von EMIL Core betrachtet. Es ist nicht mit einem einzelnen Vektorstore gleichzusetzen.

### Logische Komponenten

1. **Memory Write Service:** Prüft und speichert freigegebene Erinnerungen.
2. **Memory Retrieval Service:** Sucht passende Einträge im erlaubten Bereich.
3. **Memory Policy Layer:** Prüft Datenbereich, Zweck und Zugriffsrechte.
4. **Memory Lifecycle Manager:** Verarbeitet Ablauf, Aktualisierung, Widerruf und Löschung.
5. **Memory Provenance:** Verwaltet Herkunft, Zeitbezug und Vertrauensstatus.
6. **Memory Indexer:** Erstellt bei Bedarf Suchindizes für freigegebene Inhalte.
7. **Memory Administration:** Ermöglicht Einsicht und Verwaltung durch berechtigte Bewohner.
8. **Memory Audit:** Protokolliert sicherheitsrelevante Änderungen datensparsam.

### Grobe Einordnung

~~~mermaid
flowchart TD
    A[Gespräch / Ereignis / Aufgabe] --> B[Memory Write Pipeline]
    B --> C[Typ, Zweck und Datenklasse]
    C --> D{Policy und Berechtigung}
    D -->|Nicht erlaubt| E[Verwerfen oder Rückfrage]
    D -->|Erlaubt| F[Herkunft und Gültigkeit ergänzen]
    F --> G[Getrennter Speicherbereich]
    G --> H[Kontrollierte Suchindizes]
    I[Neue Anfrage] --> J[Memory Retrieval]
    J --> K[Policy-Prüfung]
    K --> L[Relevante freigegebene Erinnerungen]
    L --> M[Context Builder]
    N[Widerruf / Löschung] --> O[Lifecycle Manager]
    O --> G
    O --> H
~~~

### Speichertechnologie

Die konkrete Technologie ist noch offen.

Möglicher Entwicklungsweg:
- strukturierte Datenbanktabellen für Erinnerungen, Profile, Metadaten und Berechtigungsbezüge;
- Volltextsuche für einfache und nachvollziehbare Abfragen;
- optional semantische Suche für größere Wissensbestände;
- getrennte Indizes beziehungsweise Filter für Haushalts- und Bewohnerbereiche;
- einheitliche Policy-Prüfung vor und nach jeder Suche.

Ein Vektorstore ist optional und kein Ersatz für ein sauberes Datenmodell oder Zugriffskontrollen. Die Entscheidung für SQLite, PostgreSQL, einen Vektorindex oder eine Kombination erfolgt nach einem Prototyp-Test.

## 13. Vorgeschlagenes Datenmodell

Ein Memory-Eintrag sollte konzeptionell folgende Felder besitzen:

| Feld | Zweck |
|---|---|
| `id` | Eindeutige interne Kennung |
| `household_id` | Zugehöriger Haushalt beziehungsweise Mandant |
| `owner_resident_id` | Bewohner, dem der Eintrag gehört; leer bei freigegebenem Haushaltswissen |
| `scope` | Zum Beispiel household, resident oder temporary |
| `memory_type` | Episodisch, semantisch, Präferenz, Hypothese oder Routine |
| `trust_status` | Bestätigt, beobachtet, vermutet oder vorläufig |
| `content` | Strukturierter Inhalt beziehungsweise knappe Aussage |
| `source_type` | Herkunftsart |
| `source_reference` | Referenz auf die konkrete Quelle, sofern zulässig |
| `purpose` | Erlaubter Verwendungszweck |
| `data_classification` | Datenschutz- und Sensibilitätsklasse |
| `valid_from` | Beginn der Gültigkeit |
| `expires_at` | Optionaler Ablaufzeitpunkt |
| `confirmed_at` | Zeitpunkt der letzten Bestätigung |
| `created_at` / `updated_at` | Technische Zeitstempel |
| `status` | Aktiv, abgelaufen, widerrufen oder gelöscht |
| `supersedes_id` | Optionaler Verweis auf einen ersetzten Eintrag |

Das ist ein konzeptioneller Entwurf, noch kein festgelegtes Datenbankschema. Inhalte und Metadaten müssen so gespeichert werden, dass private Daten nicht über ungeschützte Indizes oder globale Suchabfragen sichtbar werden.

## 14. Zusammenspiel mit KI und Conversation Orchestrator

Das Gedächtnis liefert Kontext, entscheidet aber nicht selbst über die Antwort oder eine Aktion.

Der Ablauf:
1. Conversation Orchestrator identifiziert die Aufgabe.
2. EMIL stellt den authentifizierten Benutzer- und Sitzungskontext fest.
3. Memory Policy Layer legt die zulässigen Speicherbereiche fest.
4. Retrieval Service liefert relevante Erinnerungen mit Herkunft und Vertrauensstatus.
5. Context Builder wählt nur die benötigten Informationen aus.
6. AI Router bestimmt eine erlaubte Modell-Laufzeit.
7. Das Modell verarbeitet den Kontext.
8. EMIL prüft die Antwort und mögliche Vorschläge.
9. Neue Erinnerungskandidaten durchlaufen getrennt die Memory Write Pipeline.

Das Modell darf nicht direkt in die Datenbank schreiben oder selbst entscheiden, welche Informationen dauerhaft gespeichert werden.

## 15. Vorschlag für den ersten Gedächtnis-Prototyp

Der erste Prototyp soll die Trennung von gemeinsamem und persönlichem Gedächtnis sowie die kontrollierte Speicherung demonstrieren.

Umfang:
1. Einen Testhaushalt mit mindestens zwei Bewohnerprofilen anlegen.
2. Einen gemeinsamen Haushaltsbereich und getrennte persönliche Bereiche einrichten.
3. Erinnerungen mit Typ, Quelle, Zeitstempel und Geltungsbereich speichern.
4. Explizite Präferenzen als bestätigt kennzeichnen.
5. Beobachtungen und Hypothesen getrennt speichern.
6. Eine persönliche Erinnerung nur im passenden Bewohnerkontext abrufen.
7. Nachweisen, dass der zweite Bewohner diese Erinnerung nicht erhält.
8. Eine Erinnerung korrigieren und eine andere löschen.
9. Sicherstellen, dass gelöschte Einträge auch aus Suchindizes entfernt beziehungsweise dort unzugänglich werden.
10. Den Memory Retrieval Service mit dem Context Builder verbinden.

Noch nicht Bestandteil:
- vollautomatisches Lernen aus allen Gesprächen;
- komplexe semantische Langzeitsuche;
- autonome Änderung von Routinen;
- produktive Kinder- und Gastverwaltung;
- Synchronisierung zwischen mehreren Haushalten oder Cloud-Speichern.

## 16. Abnahmekriterien

Der Gedächtnis-Prototyp ist erfolgreich, wenn:
- gemeinsame und persönliche Bereiche getrennt sind;
- jede gespeicherte Erinnerung einen Geltungsbereich besitzt;
- Quelle und Vertrauensstatus sichtbar sind;
- bestätigte Fakten nicht mit Hypothesen verwechselt werden;
- unbestätigte Beobachtungen nicht automatisch zu festen Präferenzen werden;
- Retrieval die Berechtigungen vor der Ausgabe prüft;
- private Erinnerungen nicht in den Kontext eines anderen Bewohners gelangen;
- Korrektur und Löschung nachvollziehbar funktionieren;
- gelöschte Informationen nicht über Suchindizes wieder auftauchen;
- der Conversation Orchestrator nur freigegebene Erinnerungen erhält.

## 17. Noch offene Entscheidungen

1. Welche Erinnerungsarten sollen im ersten Produktumfang verfügbar sein?
2. Welche Daten dürfen standardmäßig überhaupt dauerhaft gespeichert werden?
3. Welche Informationen benötigen eine ausdrückliche Bestätigung?
4. Wie lange sollen Gesprächsverläufe und episodische Erinnerungen aufbewahrt werden?
5. Welche Datenklassen sind grundsätzlich von Cloud-Verarbeitung ausgeschlossen?
6. Wie werden Kinderprofile und elterliche Schutzregeln konkret umgesetzt?
7. Wie sollen Bewohner gemeinsame Erinnerungen freigeben oder zurückziehen?
8. Welche Datenbank- und Suchtechnologie eignet sich für den Prototyp?
9. Welche Backup- und Löschfristen gelten für produktive Installationen?
10. Welche Verwaltungsansichten benötigt der Haushalt?

## 18. Nächster Konzeptschritt

Als nächstes folgt **Proaktive Intelligenz**. Dort wird festgelegt, wie EMIL aus freigegebenem Kontext und bestätigten Routinen eigenständig Vorschläge machen, Aufgaben überwachen und innerhalb klarer Grenzen handeln darf – einschließlich Autonomiestufen, Ruhezeiten, Rückfragen, Eskalationen und jederzeit widerrufbarer Delegation.
