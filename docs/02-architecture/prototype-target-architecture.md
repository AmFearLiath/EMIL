# 02 – Systemarchitektur

Dieses Kapitel beschreibt das technische Zielbild und die Architekturprinzipien von EMIL. Es ist ein fortzuschreibendes Konzeptdokument, noch keine Implementierungsanweisung.

## 1. Bestätigte Ausgangslage

- Die Konzept- und anschließende Prototypentwicklung beginnt auf dem Laptop des Entwicklers.
- Die Benutzeroberfläche wird als Webanwendung konzipiert und soll auf PC und Tablet funktionieren.
- Der persönliche Assistent erhält von Beginn an einen echten interaktiven 3D-Avatar.
- EMIL folgt einer Local-first-Strategie mit optionaler Cloud-KI.
- Die KI-Laufzeit soll austauschbar sein. Ein separater lokaler KI-PC und Cloud-Dienste sind mögliche Ausführungsorte.
- Die konkrete spätere Position von EMIL Core, Datenhaltung und KI-Laufzeit ist noch nicht abschließend entschieden.

## 2. Grundlegendes Architekturprinzip

**Das Endgerät ist die Präsenz von EMIL, nicht sein gesamtes Gehirn.**

Der Browser stellt die Interaktion dar und führt die 3D-Darstellung aus. Zentrale Haushaltslogik, Identitäts- und Berechtigungsprüfung, Gedächtnisverwaltung, Aufgabenkoordination und die Anbindung von KI-Modellen gehören in serverseitige Komponenten.

Diese Trennung ermöglicht:
- Nutzung desselben EMIL-Haushalts über mehrere Geräte;
- konsistente Identität und Gesprächskontexte über PC und Tablet hinweg;
- Austausch oder Erweiterung der KI-Laufzeit ohne Austausch der Oberfläche;
- zentrale Durchsetzung von Berechtigungen;
- Anpassung der Server- und KI-Hardware unabhängig von den Endgeräten;
- spätere Ergänzung weiterer Clients, etwa Wanddisplays oder Sprachsatelliten.

## 3. Logische Systemschichten

### 3.1 Endgeräte und Präsentation

Die Präsentationsschicht läuft im Browser auf PC, Laptop oder Tablet.

Verantwortlichkeiten:
- Darstellung der EMIL-Weboberfläche;
- Chat- und Gesprächsinteraktion;
- Anzeige von Status, Rückfragen, Benachrichtigungen und Aktionen;
- Darstellung und Animation des 3D-Avatars;
- Erfassung von Texteingaben und – sofern freigegeben – Audioeingaben;
- Wiedergabe von Audioantworten;
- geräteabhängige Anpassung von Layout, Rendering-Qualität und Interaktionsmöglichkeiten.

Die Präsentationsschicht ist kein vertrauenswürdiger Ort für Sicherheitsentscheidungen. Berechtigungen werden serverseitig geprüft.

### 3.2 EMIL Core

EMIL Core bildet die zentrale Anwendungs- und Koordinationslogik.

Verantwortlichkeiten:
- Verwaltung von Haushalts- und Bewohnerkontext;
- Gesprächs- und Sitzungsverwaltung;
- Koordination von Anfragen und Aufgaben;
- Zugriff auf freigegebene Wissens- und Gedächtnisbereiche;
- Anforderung von KI-Verarbeitung über eine definierte Schnittstelle;
- Einbindung von Skills und Integrationen;
- Übergabe von Statusereignissen an die Clients;
- Protokollierung sicherheitsrelevanter Vorgänge.

EMIL Core ist nicht selbst ein Sprachmodell. Er kontrolliert, welche Informationen und Fähigkeiten ein Modell im jeweiligen Vorgang erhält.

### 3.3 Policy- und Identitätsschicht

Diese Schicht stellt sicher, dass jede Anfrage im richtigen Benutzer- und Berechtigungskontext ausgeführt wird.

Verantwortlichkeiten:
- Zuordnung von Sitzungen zu authentifizierten Konten;
- Verwaltung von Haushalten, Bewohnern, Rollen und Berechtigungen;
- Prüfung von Datenzugriffen und Aktionen;
- zusätzliche Bestätigung oder Authentifizierung bei sensiblen Vorgängen;
- Trennung gemeinsamer Haushaltsdaten und persönlicher Bereiche.

Stimm- oder Gesichtserkennung können unterstützende Signale sein, ersetzen aber nicht automatisch eine belastbare Authentifizierung.

### 3.4 KI- und Modell-Routing

Die KI-Schicht stellt Modelle über einen einheitlichen internen Vertrag bereit.

Mögliche Laufzeitorte:
- lokaler KI-PC im Haushalt oder in der Kundeninstallation;
- ein anderer lokaler Server;
- optional ein externer Cloud-KI-Dienst.

Die Auswahl eines Modells erfolgt anhand von Aufgabe, Datenschutzklasse, Fähigkeiten, Verfügbarkeit, Kosten- und Konfigurationsvorgaben. Cloud-Nutzung ist nicht automatisch zulässig, nur weil ein Modell verfügbar ist.

Die KI-Schicht darf keine Berechtigungen vergeben. Modellantworten und vorgeschlagene Aktionen werden durch EMIL Core und die Policy-Schicht kontrolliert.

### 3.5 Daten- und Gedächtnisschicht

Diese Schicht verwaltet Haushalts- und Bewohnerprofile, Einstellungen und Avatar-Konfigurationen, Gespräche, gemeinsames Haushaltswissen, private Bewohnerinformationen, Aufgaben, Routinen, Ereignisse sowie Integrationskonfigurationen und Berechtigungsdaten.

Gemeinsame und private Datenbereiche müssen logisch getrennt und über Berechtigungen geschützt werden. Die konkrete Datenbanktechnologie ist noch offen.

### 3.6 Integrations- und Skill-Schicht

Diese Schicht verbindet EMIL mit externen Systemen und Smart-Living-Komponenten.

- Home Assistant ist eine mögliche Integration, nicht die Grundlage von EMIL.
- Weitere Keilitz-Smart-Living-Komponenten können über klar definierte Schnittstellen eingebunden werden.
- Jede Integration erhält nur die minimal notwendigen Rechte.
- Aktionen werden vor der Ausführung serverseitig autorisiert.
- Skills dürfen ihre eigenen Berechtigungen nicht erweitern.

## 4. Zielbild der Laufzeitumgebung

Das Zielbild trennt vier Rollen. Sie müssen nicht zwingend auf vier physischen Geräten laufen.

| Rolle | Aufgabe | Möglicher Ort |
|---|---|---|
| Entwicklungsumgebung | Konzeption, Entwicklung, Tests und lokale Vorschau | Laptop |
| EMIL Core / Backend | Haushaltslogik, Profile, Berechtigungen, Koordination und API | Lokaler Server oder geeignete Laufzeitumgebung |
| KI-Laufzeit | Inferenz mit lokalen oder externen Modellen | Separater KI-PC, anderer Server oder Cloud |
| Client | Weboberfläche, 3D-Avatar, Ein- und Ausgabe | PC, Laptop oder Tablet |

### Entwicklungsphase

Zu Beginn wird EMIL auf dem Laptop entwickelt und getestet. Entwicklungsdaten, Testprofile und Testschlüssel müssen von einer späteren produktiven Installation getrennt bleiben.

### Spätere lokale Installation

EMIL Core kann auf einem dauerhaft verfügbaren Server laufen. Ein separater KI-PC stellt lokale Modelle bereit. Beide kommunizieren über eine abgesicherte, definierte Schnittstelle.

### Optionale Cloud-KI

Wenn eine Aufgabe und die Datenschutzregeln es erlauben, kann EMIL einen Cloud-Anbieter verwenden. Der KI-Router übermittelt nur den erforderlichen Kontext. Die lokale Berechtigungsprüfung und die Datenhoheit bleiben bei EMIL.

### Noch offene Platzierung

Ob EMIL Core und Datenhaltung später auf demselben Gerät wie die lokale KI laufen oder auf einem separaten Server, wird anhand von Verfügbarkeit, Ressourcen, Datenschutz, Wartbarkeit und Kundenszenarien entschieden.

## 5. Kommunikation zwischen den Schichten

Das Kommunikationsmodell soll mindestens folgende Vorgänge unterstützen:
- synchrone API-Anfragen für Anmeldung, Profile, Einstellungen und einfache Abfragen;
- fortlaufende bidirektionale Kommunikation für Gespräche, Statuswechsel und Live-Interaktion;
- Audioübertragung für Sprachdialoge;
- Ereignisübertragung für Avatar-Zustände, Benachrichtigungen und Aufgabenfortschritt;
- kontrollierte Aufrufe von Skills und Integrationen.

REST und WebSocket sind geeignete Kandidaten für die spätere Untersuchung. Die endgültigen Protokolle, Authentifizierungsmechanismen und Nachrichtenformate sind noch nicht festgelegt.

## 6. 3D-Avatar als Präsentationskomponente

Der 3D-Avatar wird im Browser gerendert. Das 3D-Modell und die zugehörigen Animationen werden als austauschbare Präsentationsressourcen behandelt.

EMIL Core beziehungsweise die Gesprächssteuerung liefert semantische Zustände und Ereignisse, beispielsweise „hört zu“, „denkt nach“ oder „spricht“. Der Avatar-Controller übersetzt diese Ereignisse in Animationen und visuelle Reaktionen.

Der Avatar:
- trifft keine fachlichen oder sicherheitsrelevanten Entscheidungen;
- erhält keine eigenständigen Zugriffsrechte;
- darf keine vertraulichen Inhalte außerhalb der Berechtigungen der aktuellen Sitzung anzeigen;
- kann je nach Gerät eine angepasste Rendering-Qualität verwenden;
- soll durch ein anderes Modell oder einen anderen visuellen Stil austauschbar sein.

Die Auswahl der 3D-Engine, des Modellformats, der Animationspipeline und der Lip-Sync-Technik bleibt Gegenstand eines eigenen Konzeptschritts.

## 7. Qualitäts- und Sicherheitsanforderungen

- Der Browser ist grundsätzlich als nicht vertrauenswürdiger Client zu behandeln.
- Alle Datenzugriffe und Aktionen werden serverseitig autorisiert.
- Kommunikation zwischen Client und Backend wird abgesichert.
- Lokale und Cloud-KI verwenden dieselben EMIL-Berechtigungsregeln.
- Cloud-Aufrufe werden minimiert, kontrolliert und nachvollziehbar gemacht.
- Ausfall einer KI-Laufzeit darf die gesamte Oberfläche nicht unbenutzbar machen.
- Der Client muss einen reduzierten Darstellungsmodus unterstützen, falls 3D-Beschleunigung fehlt oder nicht verfügbar ist.
- Rendering-Qualität und Ressourcenverbrauch müssen an die Fähigkeiten des Endgeräts angepasst werden können.
- Haushalts- und Bewohnerdaten müssen voneinander getrennt und sicher gesichert werden.
- Entwicklungs- und Produktivumgebungen werden getrennt.
- Die Architektur muss Erweiterungen für weitere Endgeräte und Smart-Living-Integrationen zulassen.

## 8. Vorläufige Technologie-Kandidaten

Die folgenden Technologien sind Kandidaten zur späteren Bewertung, keine bestätigten Festlegungen:

| Bereich | Kandidaten | Zu prüfende Kriterien |
|---|---|---|
| Backend | Python, FastAPI | Wartbarkeit, Schnittstellen, asynchrone Verarbeitung |
| Weboberfläche | React, TypeScript | Responsive UI, Komponentenmodell, Wartbarkeit |
| 3D im Browser | Three.js, Babylon.js | Avatar-Animation, Performance, Tooling |
| 3D-Austauschformat | glTF / GLB | Animationen, Materialien, Ladezeiten |
| Kommunikation | REST, WebSocket | Live-Dialog, Sicherheit, Wiederverbindung |
| Lokale KI | Ollama oder kompatible Modellserver | Modellunterstützung, Ressourcen, API |
| Datenhaltung | SQLite, PostgreSQL | Prototyp-Eignung, Mehrbenutzerbetrieb, Migration |
| Spracherkennung | Whisper / faster-whisper | Deutschqualität, Latenz, Hardwarebedarf |
| Sprachausgabe | Piper oder Alternativen | Natürlichkeit, Stimmen, Lizenz, Latenz |

Die Auswahl erfolgt erst nach einem Kriterienvergleich und einem kleinen technischen Machbarkeitstest.

## 9. Offene Architekturfragen

1. Wo laufen EMIL Core und Datenhaltung in einer späteren Installation?
2. Soll ein separater KI-PC als eigenständiger Modelldienst angesprochen werden?
3. Welche Funktionen müssen bei Ausfall des Internets oder der KI-Laufzeit verfügbar bleiben?
4. Wie werden Geräte im lokalen Netzwerk sicher mit EMIL verbunden?
5. Welche Daten dürfen für Cloud-Aufgaben übertragen werden?
6. Wie werden mehrere Haushalte und gewerbliche Installationen voneinander isoliert?
7. Welche Anforderungen gelten für Fernzugriff, Updates und Backups?
8. Welche Mindesthardware und Browserfähigkeiten setzen wir für den 3D-Avatar voraus?

## 10. Nächster Konzeptschritt

Als nächstes werden Identität und Persönlichkeit des Assistenten sowie das Avatar-System detailliert. Dazu gehören das Profilmodell, die Trennung von globaler Identität und persönlicher Darstellung, die Avatar-Konfiguration, Zustandsmaschine, Animationen und die technische Übergabe von Gesprächsereignissen an den 3D-Renderer.
