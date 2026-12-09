# 07 – Haushalt und Berechtigungen

Dieses Kapitel beschreibt, wie EMIL Haushalte, Bewohner, Gäste und gegebenenfalls gewerbliche Nutzer abbildet und wie Identität, Datenzugriff und Handlungsbefugnisse kontrolliert werden.

Das Berechtigungsmodell ist eine zentrale Sicherheits- und Vertrauensgrundlage von EMIL. Es muss Privatsphäre innerhalb eines gemeinsam genutzten Haushalts ermöglichen, ohne die gemeinsame Assistenzfunktion aufzulösen.

**Ein gemeinsamer Assistent bedeutet nicht, dass alle Bewohner dieselben Informationen sehen oder dieselben Aktionen ausführen dürfen.**

## 1. Ziele und Leitprinzipien

Das Modell muss folgende Ziele erfüllen:

- Einen Haushalt mit mehreren Bewohnern und gemeinsam genutzten Ressourcen abbilden.
- Persönliche Datenbereiche jedes Bewohners schützen.
- Gemeinsame Haushaltsinformationen kontrolliert verfügbar machen.
- Rechte für Informationen, Geräte, Funktionen und Aktionen getrennt verwalten.
- Kinder und Gäste mit passenden Schutz- und Begrenzungsregeln berücksichtigen.
- Temporäre und delegierte Berechtigungen zeitlich und sachlich begrenzen.
- Konflikte zwischen Bewohnern nachvollziehbar behandeln.
- Private und gewerbliche Installationen sauber voneinander trennen.
- Berechtigungen jederzeit einsehen, ändern und widerrufen können.
- Jede sicherheitsrelevante Entscheidung serverseitig prüfen und protokollieren.

### Unverhandelbare Grundsätze

1. **Deny by default:** Neue Nutzer erhalten zunächst keine zusätzlichen Rechte.
2. **Least Privilege:** Jeder Nutzer und jede Integration erhält nur die Rechte, die für den konkreten Zweck erforderlich sind.
3. **Explizite Freigabe:** Persönliche Daten und sensible Aktionen werden nicht allein durch Haushaltszugehörigkeit freigegeben.
4. **Zweckbindung:** Eine Freigabe gilt nur für den vereinbarten Zweck und Umfang.
5. **Trennung:** Identität, Authentifizierung, Rolle, Berechtigung und Delegation sind unterschiedliche Dinge.
6. **Widerrufbarkeit:** Rechte können beendet werden; bereits erfolgte Offenlegungen oder externe Aktionen lassen sich dadurch nicht rückgängig machen.
7. **Nachvollziehbarkeit:** Relevante Zugriffe und Entscheidungen müssen prüfbar sein.
8. **Keine KI-Selbstermächtigung:** Ein Modell kann keine Rechte erteilen, erweitern oder sich selbst bestätigen.

## 2. Begriffe und Abgrenzungen

| Begriff | Bedeutung |
|---|---|
| Installation | Eine technisch und administrativ abgegrenzte EMIL-Instanz |
| Haushalt | Gemeinsamer organisatorischer Lebens- und Nutzungsbereich |
| Bewohner | Einer Person zugeordnetes Nutzerkonto innerhalb eines Haushalts |
| Gast | Zeitlich oder sachlich begrenzter Nutzer ohne reguläre Haushaltsrechte |
| Identität | Zuordnung einer Interaktion zu einem Nutzer oder einer Sitzung |
| Authentifizierung | Prüfung, ob eine behauptete Identität ausreichend bestätigt ist |
| Rolle | Bündel typischer Aufgaben und Zuständigkeiten |
| Berechtigung | Konkretes Recht auf Daten, Funktion oder Aktion |
| Delegation | Zeitlich und sachlich begrenzte Übertragung einer Befugnis |
| Ressource | Datenobjekt, Raum, Gerät, Integration, Funktion oder Aufgabe |
| Geltungsbereich | Haushalt, Person, Raum, Gerät, Datenbereich oder Dienst, für den ein Recht gilt |

Eine Rolle allein darf niemals automatisch den Zugriff auf sämtliche Daten eines Bewohners begründen. Rollen erleichtern die Verwaltung; die tatsächliche Entscheidung erfolgt anhand konkreter Berechtigungen und des jeweiligen Kontexts.

## 3. Installationen, Haushalte und Mandantentrennung

### 3.1 Installation als oberste Sicherheitsgrenze

Eine EMIL-Installation bildet eine eigenständige Sicherheitsdomäne. Sie besitzt eigene Konfiguration, Identitäten, Schlüssel, Datenhaltung, Integrationen und administrative Zuständigkeiten.

Daten oder Rechte dürfen nicht allein deshalb zwischen Installationen geteilt werden, weil dieselbe Person dort ein Konto besitzt.

### 3.2 Haushalt

Innerhalb einer Installation können – abhängig vom Produkt- und Betriebsmodell – ein oder mehrere Haushalte existieren. Ein Haushalt enthält beispielsweise:

- Bewohner und deren Profile;
- gemeinsame Räume und Geräte;
- gemeinsame Termine und Aufgaben;
- freigegebene Haushaltsinformationen;
- Haushaltsregeln und Delegationen;
- Gäste und temporäre Zugänge;
- Integrationen und deren Ressourcen.

Ein Haushalt ist nicht automatisch ein gemeinsames Datenkonto. Persönliche Bereiche bleiben separat.

### 3.3 Gewerbliche Nutzung

Gewerbliche Installationen benötigen eine eigene Mandanten- und Organisationsstruktur. Kunden, Mitarbeiter, Administratoren, Betreiber und externe Dienstleister dürfen nicht mit privaten Haushaltsrollen vermischt werden.

Für gewerbliche Umgebungen sind insbesondere zu berücksichtigen:

- Organisation und Standort;
- Teams und Funktionsbereiche;
- Beschäftigte und externe Dienstleister;
- Verantwortlichkeiten und Freigabeprozesse;
- Geschäfts- und personenbezogene Daten;
- Aufbewahrungs- und Löschvorgaben;
- Audit- und Administrationsrechte.

Die konkrete Organisationsstruktur bleibt Gegenstand eines gesonderten Ausbaus. Eine gewerbliche Installation darf nicht einfach als „Haushalt mit mehr Bewohnern“ modelliert werden.

## 4. Nutzergruppen und Rollenmodell

Als Ausgangspunkt werden folgende Nutzergruppen vorgeschlagen. Sie sind ein Konzept, keine bereits bestätigte endgültige Rollenliste.

### 4.1 Haushaltsadministrator

Der Haushaltsadministrator verwaltet die organisatorischen und technischen Einstellungen des Haushalts.

Mögliche Aufgaben:
- Bewohner einladen und Konten verwalten;
- gemeinsame Geräte und Räume verwalten;
- Integrationen und deren Freigaben konfigurieren;
- Haushaltsregeln und gemeinsame Delegationen verwalten;
- Gastzugänge einrichten und beenden;
- Sicherheits- und Datenschutzeinstellungen einsehen;
- Rollen und Rechte im zulässigen Rahmen verwalten.

**Wichtig:** Administrationsrechte sind kein Generalschlüssel für private Inhalte anderer Bewohner. Ein Administrator darf nicht automatisch private Nachrichten, persönliche Notizen, private Kalender oder persönliche Erinnerungen anderer Personen lesen.

### 4.2 Erwachsene Bewohner

Erwachsene Bewohner verwalten ihre eigenen persönlichen Bereiche und können sich an gemeinsamen Haushaltsfunktionen beteiligen.

Mögliche Rechte:
- eigenes Profil und eigene Einstellungen verwalten;
- eigene private Daten einsehen, ändern und löschen;
- gemeinsame Informationen nutzen, soweit freigegeben;
- eigene Delegationen erteilen und widerrufen;
- gemeinsame Ressourcen im eingeräumten Umfang verwenden;
- eigene Daten gezielt mit anderen Bewohnern teilen.

Die Haushaltsmitgliedschaft allein berechtigt nicht zum Zugriff auf die privaten Daten anderer Erwachsener.

### 4.3 Kinder und Jugendliche

Kinder benötigen ein alters- und entwicklungsangemessenes Profil. Die genaue Ausgestaltung muss konfigurierbar sein und darf nicht nur auf einem einzelnen Alterswert beruhen.

Mögliche Schutzbereiche:
- altersgerechte Antworten und Inhalte;
- Einschränkungen bei sensiblen Themen und Funktionen;
- kein Zugriff auf private Finanz-, Kommunikations- oder Termindaten der Eltern;
- keine eigenständige Freigabe kritischer Aktionen;
- begrenzte Nutzung von Geräten und Integrationen;
- altersgerechte Transparenz über Regeln und gespeicherte Informationen;
- nachvollziehbare Zuständigkeit der Erziehungsberechtigten.

Eltern oder Sorgeberechtigte dürfen notwendige Schutz- und Verwaltungsrechte erhalten. Daraus folgt jedoch nicht, dass jede private Äußerung eines Kindes pauschal überwacht oder vollständig offengelegt werden muss. Die konkrete Balance aus Schutz, Privatsphäre und rechtlichen Anforderungen muss vor einer Produktfreigabe fachlich geprüft werden.

### 4.4 Gäste

Gäste erhalten standardmäßig keinen Zugriff auf private Bewohnerdaten.

Ein Gastzugang kann bei Bedarf ausdrücklich freigegebene Funktionen umfassen, beispielsweise:
- allgemeine Fragen an den Assistenten;
- Informationen zu freigegebenen Räumen oder Geräten;
- eine zeitlich begrenzte Komfortfunktion;
- eine einzelne, ausdrücklich freigegebene Aufgabe.

Gastzugänge müssen:
- einen klaren Zweck und Umfang besitzen;
- automatisch ablaufen können;
- jederzeit widerrufbar sein;
- auf die notwendigen Ressourcen begrenzt sein;
- private Daten und administrative Funktionen ausschließen, sofern nicht ausdrücklich anders und sicher freigegeben.

Ein Gast darf nicht durch bloße Anwesenheit oder Sprachinteraktion zum Bewohner werden.

### 4.5 Technische und externe Identitäten

Integrationen, Dienste, Geräte und Skills benötigen eigene technische Identitäten. Sie dürfen nicht als Bewohner auftreten oder menschliche Freigaben simulieren.

Jede technische Identität erhält:
- eine eindeutige Kennung;
- einen verantwortlichen Eigentümer oder Administrator;
- einen definierten Zweck;
- einen minimalen Berechtigungsumfang;
- eine kontrollierte Authentifizierung;
- Ablauf-, Rotations- und Widerrufsmechanismen für Zugangsdaten;
- nachvollziehbare Protokollierung.

## 5. Identität und Authentifizierung

### 5.1 Identität muss vor Kontextzugriff geklärt sein

EMIL muss unterscheiden, ob eine Interaktion:
- einem angemeldeten Bewohner;
- einem authentifizierten Administrator;
- einem Gast;
- einer nicht zugeordneten Person;
- einem technischen Dienst

zugeordnet werden kann.

Kann EMIL die Identität nicht zuverlässig bestimmen, gilt ein eingeschränkter, nicht-personalisierter Kontext. Private Daten dürfen nicht vorsorglich anhand von Vermutungen geladen werden.

### 5.2 Geräte- und Sitzungsidentität

Ein Gerät ist nicht automatisch eine Person. Ein gemeinsam genutztes Tablet, ein Raumlautsprecher oder ein Familien-PC kann von mehreren Personen verwendet werden.

Daher müssen Geräteidentität und Nutzeridentität getrennt bleiben. Eine Sitzung kann beispielsweise:
- einem explizit angemeldeten Nutzer zugeordnet sein;
- nach einer zusätzlichen Bestätigung einem Nutzer zugeordnet werden;
- im Gastmodus laufen;
- ohne bestätigte Identität nur allgemeine Funktionen anbieten.

### 5.3 Sprach- und biometrische Erkennung

Stimm- oder Gesichtserkennung können als Komfortsignal oder zusätzlicher Faktor dienen, sind aber nicht automatisch ein ausreichender Nachweis für sensible Zugriffe.

Für besonders schützenswerte Daten oder Aktionen kann eine stärkere Bestätigung erforderlich sein, beispielsweise eine bestätigte App-Sitzung, ein Geräte-PIN oder ein anderer geeigneter Faktor.

EMIL darf eine unsichere Sprecherzuordnung nicht als Grundlage für die Offenlegung privater Informationen verwenden.

### 5.4 Sitzungslebenszyklus

Zu definieren sind:
- Anmelde- und Verknüpfungsverfahren;
- Sitzungsdauer und Inaktivitätsgrenzen;
- erneute Authentifizierung bei sensiblen Aktionen;
- Geräteverlust und Sitzungswiderruf;
- Wechsel zwischen Bewohner- und Gastmodus;
- Umgang mit gemeinsam genutzten Geräten;
- sichere Abmeldung und lokale Datenbereinigung.

## 6. Datenbereiche und Sichtbarkeit

Berechtigungen müssen nicht nur festlegen, wer eine Aktion ausführen darf, sondern auch, welche Informationen überhaupt in den Kontext einer Interaktion gelangen dürfen.

### 6.1 Vorgeschlagene Datenbereiche

| Bereich | Beispiele | Standardzugriff |
|---|---|---|
| Öffentlich / allgemein | Allgemeine Wissensfragen, freigegebene Hausinformationen | Nicht-personalisierte Nutzung |
| Haushalt gemeinsam | Gemeinsame Aufgaben, freigegebene Geräte, Haushaltsregeln | Berechtigte Bewohner |
| Persönlich | Private Notizen, persönliche Präferenzen, persönliche Erinnerungen | Nur betroffener Bewohner |
| Besonders sensibel | Finanzdaten, private Kommunikation, Zugangsdaten, Gesundheits- oder vergleichbar sensible Informationen | Explizite, besonders geschützte Freigabe |
| Kindbezogen | Altersprofil, freigegebene Familienaufgaben, Schutzregeln | Kind und berechtigte Sorgeberechtigte nach Zweck |
| Gast / temporär | Für einen Gast ausdrücklich freigegebene Informationen | Nur im definierten Umfang |
| Geschäftlich | Organisations-, Kunden-, Mitarbeiter- und Betriebsdaten | Mandanten- und rollenabhängig |

Die Tabelle beschreibt logische Schutzbereiche. Eine konkrete rechtliche Einordnung einzelner Datenarten muss separat erfolgen.

### 6.2 Keine implizite Weitergabe

Folgende Annahmen sind unzulässig:
- „Wir wohnen zusammen, also darf jeder alles sehen.“
- „Der Administrator darf alle privaten Gespräche lesen.“
- „Ein Gerät gehört dem Haushalt, also sind alle darauf gespeicherten Inhalte gemeinsam.“
- „EMIL kennt eine Information, also darf er sie jedem Bewohner erzählen.“
- „Ein Bewohner hat eine Information geteilt, also gilt die Freigabe dauerhaft und für jeden Zweck.“

### 6.3 Gezieltes Teilen

Bewohner müssen Informationen gezielt teilen können:
- mit einer bestimmten Person;
- mit mehreren ausgewählten Bewohnern;
- mit dem gesamten Haushalt;
- für einen bestimmten Zweck;
- für eine bestimmte Dauer;
- lesend oder mit Bearbeitungsrecht.

Eine Freigabe sollte verständlich anzeigen, welche Information betroffen ist, wer sie sehen darf und wann die Freigabe endet.

## 7. Berechtigungsmodell

### 7.1 Berechtigungen als konkrete Aussagen

Ein Recht wird nicht nur als Rollenname gespeichert, sondern beschreibt mindestens:

- Subjekt: Wer oder welcher technische Dienst fragt an?
- Aktion: Was soll getan werden?
- Ressource: Auf welche Daten, Funktion oder welches Gerät bezieht sich die Anfrage?
- Geltungsbereich: Für welchen Haushalt, Raum, Nutzer oder Mandanten?
- Zweck: Warum wird der Zugriff benötigt?
- Bedingungen: Unter welchen Umständen gilt das Recht?
- Gültigkeit: Ab wann und bis wann?
- Freigabe: Wer hat das Recht erteilt?
- Status: Aktiv, pausiert, abgelaufen oder widerrufen.

### 7.2 Aktionen getrennt behandeln

Mindestens folgende Aktionsarten sind zu unterscheiden:
- lesen;
- suchen;
- zusammenfassen;
- erstellen;
- ändern;
- löschen;
- teilen oder exportieren;
- konfigurieren;
- ausführen oder steuern;
- delegieren;
- Berechtigungen verwalten.

Ein Leserecht darf nicht automatisch ein Änderungs- oder Freigaberecht einschließen.

### 7.3 Kontextbezogene Prüfung

Jeder Zugriff wird serverseitig anhand von Identität, Sitzung, Ressource, Aktion, Zweck, Geltungsbereich und aktuellen Richtlinien geprüft.

Die Prüfung erfolgt bei jeder relevanten Aktion erneut. Ein einmal geladener Kontext oder ein früher erlaubter Zugriff ist keine dauerhafte Berechtigung.

### 7.4 Vorschlag für die Entscheidungskette

1. Identität und Authentifizierungsstärke feststellen.
2. Installation, Mandant und Haushalt bestimmen.
3. Angefragte Ressource und Aktion klassifizieren.
4. Persönlichen oder gemeinsamen Datenbereich bestimmen.
5. Rollen- und Einzelberechtigungen ermitteln.
6. Zweckbindung, Bedingungen und Gültigkeit prüfen.
7. Delegation und mögliche Einschränkungen prüfen.
8. Risiko und zusätzliche Bestätigung bewerten.
9. Zugriff erlauben, begrenzen, Rückfrage verlangen oder verweigern.
10. Relevante Entscheidung protokollieren.

Bei unklarer Identität, fehlender Berechtigung oder widersprüchlichen Regeln gilt: verweigern oder auf einen sicheren, nicht-personalisierten Pfad zurückfallen.

## 8. Delegationen und Freigabeverantwortung

Dieses Kapitel ergänzt das Delegationsmodell aus Kapitel 06 um die Frage, wer eine Regel überhaupt freigeben darf.

### 8.1 Grundregeln

- Ein Bewohner darf grundsätzlich nur über eigene persönliche Ressourcen und eigene Befugnisse delegieren.
- Gemeinsame Haushaltsressourcen benötigen eine dafür vorgesehene Freigabe.
- Ein Administrator kann technische Konfiguration verwalten, erhält dadurch aber nicht automatisch private Datenrechte.
- Ein Gast darf keine dauerhaften Haushaltsdelegationen erteilen.
- Technische Identitäten dürfen keine menschlichen Einwilligungen erzeugen.
- Eine Delegation darf keine Rechte enthalten, die der freigebenden Person selbst fehlen.
- Delegationen sind an Identität, Zweck, Umfang und Gültigkeit gebunden.
- Widerruf durch eine zuständige Person muss zukünftige Ausführungen zuverlässig stoppen.

### 8.2 Gemeinsame Ressourcen

Für gemeinsam genutzte Ressourcen muss festgelegt werden, ob:
- ein zuständiger Administrator allein entscheiden darf;
- mehrere Bewohner zustimmen müssen;
- jeder Bewohner eigene Komfortregeln setzen darf;
- ein Konflikt eine Rückfrage auslöst;
- bestimmte Aktionen grundsätzlich ausgeschlossen bleiben.

Diese Regeln können je Ressourcentyp unterschiedlich sein. Eine Lichtszene benötigt nicht denselben Freigabeprozess wie eine Änderung an einer sicherheitsrelevanten Installation.

### 8.3 Delegation an EMIL ist keine Rechteübertragung an andere Bewohner

Wenn ein Bewohner EMIL erlaubt, eine Aufgabe für ihn zu erledigen, erhält dadurch kein anderer Bewohner automatisch Zugriff auf die zugrunde liegenden privaten Informationen. Die ausführende Plattform muss den Datenkontext und die Sichtbarkeit getrennt prüfen.

## 9. Konflikte und widersprüchliche Freigaben

In einem Haushalt können unterschiedliche Wünsche und Zuständigkeiten aufeinandertreffen.

Beispiele:
- Ein Bewohner möchte eine gemeinsame Automatik aktivieren, ein anderer widerspricht.
- Eine Person erteilt eine Delegation, eine andere pausiert die gemeinsame Regel.
- Eine Gastfreigabe überschneidet sich mit einer privaten Zone.
- Ein Administrator ändert die Konfiguration, während eine persönliche Freigabe widerrufen wird.

### 9.1 Konfliktgrundsätze

- Private Datenrechte werden nicht durch Mehrheitsentscheidungen anderer Bewohner aufgehoben.
- Ein Recht auf gemeinsame Ressource bedeutet nicht automatisch ein Recht auf private Daten.
- Sicherheits- und Schutzregeln haben Vorrang vor Komfortdelegationen.
- Bei unklarer Zuständigkeit wird eine Aktion nicht ausgeführt.
- Eine Person darf nicht allein durch eine technische Adminrolle die persönliche Zustimmung eines anderen Bewohners ersetzen.
- Konflikte und ihre Auflösung müssen für betroffene Personen nachvollziehbar sein.

### 9.2 Vorschlag für Konfliktbehandlung

1. Betroffene Ressource und Rechte identifizieren.
2. Prüfen, ob die Ressource persönlich oder gemeinsam ist.
3. Zuständige Personen und Freigabeanforderungen ermitteln.
4. Sicherheits- und Schutzregeln anwenden.
5. Bei fehlender Einigung die strittige Aktion pausieren.
6. Betroffene Personen in angemessener Weise informieren, ohne private Daten offenzulegen.
7. Entscheidung und Regeländerung protokollieren.

Eine allgemeingültige „Administrator gewinnt immer“-Regel ist ausdrücklich nicht vorgesehen.

## 10. Kinder- und Jugendschutz

Der Schutz von Kindern muss technisch, inhaltlich und organisatorisch umgesetzt werden.

### 10.1 Mehrschichtiger Schutz

- eigenes Nutzerprofil und klarer Sitzungsstatus;
- altersgerechte Inhaltsrichtlinien;
- Zugriffsbeschränkung auf private Bereiche anderer Personen;
- kontrollierte Geräte- und Aktionsrechte;
- zusätzliche Bestätigung bei relevanten Aktionen;
- sichere Eskalation an Sorgeberechtigte;
- nachvollziehbare und verständliche Einstellungen;
- Schutz vor Manipulation durch Prompts oder eingebundene Inhalte.

### 10.2 Privatsphäre und Elternrechte

Das System muss zwischen notwendiger Schutzaufsicht und pauschaler Überwachung unterscheiden. Welche Informationen Sorgeberechtigte einsehen können, muss nach Datenart, Zweck, Alter und geltenden Anforderungen festgelegt werden.

Eine allgemeine Elternrolle darf nicht ohne differenzierte Regelung sämtliche privaten Gespräche oder persönlichen Notizen offenlegen.

### 10.3 Altersänderung und Übergänge

Mit zunehmendem Alter können sich Rechte und Schutzanforderungen verändern. Das System muss solche Übergänge verwalten können, ohne persönliche Daten unkontrolliert freizugeben. Altersgrenzen, Übergangsfristen und rechtliche Anforderungen sind vor der Produktfreigabe zu prüfen.

## 11. Gäste und temporäre Zugänge

Gastzugänge sollen einfach, aber strikt begrenzt sein.

Mögliche Parameter:
- eingeladene Person oder Gast-Sitzung;
- verantwortlicher Bewohner;
- freigegebene Räume, Geräte und Funktionen;
- erlaubte Aktionen;
- ausgeschlossene Datenbereiche;
- Start- und Ablaufzeit;
- zulässige Endgeräte;
- Widerrufsstatus.

Ein Gastzugang endet automatisch zum festgelegten Zeitpunkt. Verlängerungen erfordern eine neue Freigabe. Ein Gast darf nicht durch wiederholte Nutzung schrittweise dauerhafte Rechte erwerben.

## 12. Administratoren, Wiederherstellung und Notfälle

Administrations- und Wiederherstellungsprozesse sind besonders kritisch.

Zu definieren sind:
- initiale Einrichtung und Eigentumsnachweis;
- Wechsel oder Verlust des Administrators;
- Wiederherstellung bei Geräte- oder Kontoverlust;
- Notfallzugriff auf technische Konfiguration;
- Umgang mit ausgeschiedenen Bewohnern;
- Übergabe eines Haushalts;
- Sicherung und Wiederherstellung von Schlüsseln und Daten.

Ein Notfallzugriff darf nicht zu einem unsichtbaren Generalschlüssel für private Inhalte werden. Notfallverfahren benötigen eine eigene starke Authentifizierung, begrenzten Zweck, Protokollierung und – soweit möglich – nachträgliche Information der betroffenen Personen.

## 13. Berechtigungen für Skills und Integrationen

Skills und Integrationen werden wie eigenständige technische Akteure behandelt.

Jeder Skill muss vor Aktivierung deklarieren:
- benötigte Datenbereiche;
- benötigte Aktionen;
- betroffene Geräte und Dienste;
- Kommunikationsziele;
- erforderliche Geheimnisse oder Zugangsdaten;
- Datenübertragung und Speicherverhalten;
- mögliche Risiken;
- verantwortliche Freigabestelle.

Die Freigabe erfolgt durch eine zuständige Person. Ein Skill darf weder seine eigenen Rechte erweitern noch durch eine Modellantwort eine neue Berechtigung erlangen.

Berechtigungen müssen zur Laufzeit durchgesetzt werden. Ein Skill erhält keine unbeschränkten Core-Zugriffe, nur weil er technisch innerhalb derselben Installation läuft.

## 14. Transparenz, Protokollierung und Datenschutz

Nutzer müssen nachvollziehen können:
- welche Rechte sie besitzen;
- wer diese Rechte erteilt hat;
- welche Datenbereiche freigegeben sind;
- welche aktiven Delegationen existieren;
- welche technischen Dienste Zugriff besitzen;
- wann Rechte ablaufen;
- welche Zugriffe und sicherheitsrelevanten Änderungen erfolgt sind.

### 14.1 Audit-Grundsätze

- Protokollierung nur im erforderlichen Umfang.
- Keine unnötige Speicherung vollständiger Gesprächsinhalte als Audit-Ersatz.
- Trennung von Sicherheitsmetadaten und privaten Inhalten.
- Manipulationsschutz für sicherheitsrelevante Einträge.
- definierte Aufbewahrungs- und Löschfristen.
- Zugriff auf Auditdaten selbst ist berechtigungspflichtig.
- Änderungen an Rollen, Rechten und Delegationen werden nachvollziehbar dokumentiert.

### 14.2 Widerruf und Datenfolgen

Wird eine Freigabe widerrufen, müssen zukünftige Zugriffe blockiert werden. Bereits exportierte oder von Empfängern gelesene Informationen können nicht technisch zurückgeholt werden. EMIL muss diese Grenze transparent darstellen.

Die Umsetzung muss mit dem Gedächtnis- und Löschkonzept aus Kapitel 05 übereinstimmen, einschließlich abgeleiteter Daten, Suchindizes, Zusammenfassungen und Caches.

## 15. Technische Architektur

Die Berechtigungsprüfung ist ein zentraler, serverseitiger Dienst und darf nicht nur in der Oberfläche oder in Modellprompts stattfinden.

### Logische Komponenten

1. **Identity Service:** Nutzer, technische Identitäten und Sitzungen.
2. **Authentication Service:** Anmeldeverfahren, Faktoren und Authentifizierungsstärke.
3. **Household and Tenant Service:** Installationen, Mandanten, Haushalte, Mitgliedschaften und Ressourcen.
4. **Role and Permission Service:** Rollen, Einzelrechte, Geltungsbereiche und Bedingungen.
5. **Policy Decision Point:** Bewertet eine konkrete Zugriffsanfrage.
6. **Policy Enforcement Point:** Erzwingt die Entscheidung an API-, Daten- und Aktionsgrenzen.
7. **Consent and Delegation Service:** Verwaltet Freigaben, Zustimmungen, Versionen und Widerrufe.
8. **Session and Device Service:** Verwaltet Gerätebindung, Sitzungen und Vertrauensstatus.
9. **Audit Service:** Protokolliert sicherheitsrelevante Entscheidungen und Änderungen.

### Ablauf einer Zugriffsanfrage

~~~mermaid
flowchart TD
    A[Anfrage von Client, Core oder Skill] --> B[Identität und Sitzung prüfen]
    B --> C{Identität ausreichend sicher?}
    C -->|Nein| X[Verweigern oder Gastkontext]
    C -->|Ja| D[Installation und Haushalt bestimmen]
    D --> E[Ressource und Aktion klassifizieren]
    E --> F[Rechte, Zweck und Gültigkeit prüfen]
    F --> G[Delegation und Schutzregeln prüfen]
    G --> H{Zusatzbestätigung nötig?}
    H -->|Ja| I[Bestätigung einholen]
    I --> J{Bestätigung gültig?}
    J -->|Nein| X
    J -->|Ja| K[Policy-Entscheidung]
    H -->|Nein| K
    K --> L{Erlaubt?}
    L -->|Nein| X
    L -->|Ja| M[Zugriff oder Aktion begrenzt ausführen]
    M --> N[Audit-Eintrag]
    X --> N
~~~

### Verbindliche Architekturregeln

- Das Sprachmodell ist niemals Policy Decision Point.
- Der Client kann keine Berechtigung verbindlich festlegen.
- Jede API und jeder Aktionsdispatcher prüft Rechte serverseitig.
- Daten werden möglichst erst nach erfolgreicher Autorisierung in den Modellkontext geladen.
- Tool-Aufrufe werden unmittelbar vor Ausführung erneut geprüft.
- Berechtigungsänderungen wirken auf neue Zugriffe sofort oder nach einer klar definierten kurzen Konsistenzfrist.
- Bei Ausfall des Berechtigungsdienstes gilt für geschützte Aktionen „fail closed“.
- Caches dürfen keine widerrufenen Rechte weiterverwenden.
- System- und Mandantengrenzen werden technisch durchgesetzt und getestet.

## 16. Zusammenspiel mit den übrigen Kapiteln

- **Kapitel 02 – Architektur:** Definiert Installation, Core, Datenhaltung und Sicherheitsgrenzen.
- **Kapitel 03 – Identität und Persönlichkeit:** Gemeinsame Assistentenidentität und individuelle Nutzerprofile.
- **Kapitel 04 – KI und Modell-Routing:** Der Orchestrator stellt nur autorisierten Kontext bereit; Modelle besitzen keine eigenen Rechte.
- **Kapitel 05 – Gedächtnis und Lernen:** Persönliche und gemeinsame Erinnerungen folgen denselben Zugriffsschranken.
- **Kapitel 06 – Proaktive Intelligenz:** Delegationen können nur von berechtigten Personen und innerhalb ihrer Rechte aktiviert werden.
- **Kapitel 09 – Skills und Integrationen:** Technische Identitäten und minimale Rechte werden dort konkretisiert.
- **Kapitel 11 – UI und Administration:** Nutzer benötigen verständliche Ansichten für Profile, Freigaben, Rollen und Audit.

## 17. Vorschlag für den ersten Prototyp

Der erste Prototyp soll die Trennung von gemeinsamem und privatem Kontext technisch nachweisen.

Umfang:
1. Eine EMIL-Installation mit einem Haushalt.
2. Zwei erwachsene Testnutzer mit getrennten Identitäten.
3. Ein gemeinsamer Haushaltsbereich.
4. Ein privater Datenbereich pro Nutzer.
5. Eine einfache Rolle für Haushaltsadministration.
6. Eine Gast-Sitzung mit eingeschränktem Zugriff.
7. Serverseitige Berechtigungsprüfung für Lesen und Ändern.
8. Eine gezielte Freigabe eines einzelnen Datums oder Objekts an den Haushalt.
9. Widerruf einer Freigabe und Prüfung, dass Folgezugriffe blockiert werden.
10. Protokollierung sicherheitsrelevanter Zugriffsentscheidungen.
11. Ein Test, dass ein Modellprompt keine Rechte erweitern kann.
12. Ein Test, dass ein gemeinsam genutztes Gerät keine automatische Nutzeridentität begründet.

Kinder- und gewerbliche Rollen werden konzeptionell berücksichtigt, müssen aber vor realem Einsatz gesondert fachlich und rechtlich ausgearbeitet werden.

## 18. Abnahmekriterien

Der Prototyp gilt als erfolgreich, wenn:
- zwei Bewohner dieselbe Assistentenidentität nutzen können, ohne private Daten gegenseitig zu sehen;
- gemeinsame Daten nur im freigegebenen Umfang zugänglich sind;
- ein Administrator nicht automatisch private Inhalte anderer Bewohner lesen kann;
- Gastzugriffe auf definierte Ressourcen begrenzt sind und ablaufen;
- ein widerrufenes Recht zukünftige Zugriffe zuverlässig blockiert;
- Lese-, Änderungs-, Lösch- und Freigaberechte getrennt geprüft werden;
- eine nicht bestätigte Identität keinen privaten Kontext erhält;
- eine Sprach- oder Sprechererkennung allein keine sensible Aktion autorisiert;
- Modellprompts und Skill-Ausgaben keine Berechtigungen verändern können;
- bei Ausfall der Policy-Prüfung geschützte Aktionen blockiert werden;
- relevante Zugriffe und Änderungen nachvollziehbar protokolliert sind.

## 19. Technologie-Kandidaten – noch keine Festlegung

| Bereich | Möglicher Ansatz | Zu prüfende Kriterien |
|---|---|---|
| Identität | Zentraler Identity Service | Sichere Konten, Sitzungen, Wiederherstellung |
| Autorisierung | Policy-basierte Zugriffskontrolle (RBAC plus attributbasierte Regeln) | Ausdrucksstärke, Testbarkeit, Performance |
| Richtlinien | Deklarative Policies | Versionierung, Konfliktauflösung, Auditierbarkeit |
| Sitzungen | Serverseitig verwaltete Sessions | Widerruf, Ablauf, Gerätebindung |
| Geheimnisse | Dedizierter Secret Store | Verschlüsselung, Rotation, Zugriffstrennung |
| Audit | Strukturierte, geschützte Ereignisprotokolle | Integrität, Datenminimierung, Aufbewahrung |
| Mandantentrennung | Explizite Tenant-/Household-IDs und Datenzugriffsgrenzen | Isolation, Migration, Backup/Restore |

RBAC (rollenbasierte Zugriffskontrolle) kann typische Zuständigkeiten abbilden. Für persönliche Daten, Ressourcengrenzen, Zweckbindung und zeitlich begrenzte Freigaben werden ergänzende Attribute und Regeln benötigt. Eine konkrete Policy-Engine wird erst nach einem Prototypvergleich ausgewählt.

## 20. Noch offene Entscheidungen

1. Kann eine Installation mehrere Haushalte enthalten oder wird zunächst eine Installation pro Haushalt angenommen?
2. Wie viele Haushaltsadministratoren sind möglich und welche Verwaltungsrechte sind übertragbar?
3. Welche gemeinsamen Aktionen benötigen Zustimmung eines oder mehrerer Bewohner?
4. Wie werden Konflikte bei gemeinsam genutzten Geräten und Automationen konkret aufgelöst?
5. Welche Datenkategorien gelten als besonders sensibel und benötigen zusätzliche Authentifizierung?
6. Welche Alters- und Schutzmodelle sollen für Kinder unterstützt werden?
7. Welche Gastzugänge und Einladungsverfahren werden in der ersten Version angeboten?
8. Wie wird die Wiederherstellung bei Verlust des letzten Administratorkontos geregelt?
9. Welche Auditdaten dürfen Bewohner, Administratoren und Betreiber jeweils sehen?
10. Welche Mandanten- und Organisationsmodelle werden für gewerbliche Kunden benötigt?

## 21. Nächster Konzeptschritt

Als nächstes folgt **[Sicherheit und Vertrauen](../08-security-trust/README.md)**. Dort werden die Schutzmechanismen über das Berechtigungsmodell hinaus konkretisiert: Bedrohungsmodell, Prompt-Injection, nicht vertrauenswürdige Inhalte, Skill-Sandboxing, Geheimnisse, sichere Updates, Netzwerkgrenzen, Notfallverhalten, Audit und Sicherheitstests.

Ziel ist eine Architektur, in der Sicherheit nicht von gut formulierten Prompts abhängt, sondern an jeder relevanten Systemgrenze technisch erzwungen wird.
