# 02 – Systemarchitektur

Dieses Kapitel beschreibt das technische Zielbild und die Architekturprinzipien von EMIL. Es ist ein fortzuschreibendes Konzeptdokument, noch keine Implementierungsanweisung.

## Bereits bestätigte Leitplanken

- EMIL ist die zentrale Haushaltsintelligenz.
- Der persönliche Assistent ist eine Interaktionskomponente innerhalb von EMIL.
- Local-first mit optionaler Cloud-Nutzung.
- Die Konzept- und anschließende Prototypentwicklung beginnt auf dem Laptop.
- Die Benutzeroberfläche wird als Webanwendung für PC und Tablet konzipiert.
- Der Prototyp erhält von Beginn an einen echten interaktiven 3D-Avatar.
- Die Weboberfläche und der 3D-Renderer laufen auf dem Endgerät; zentrale Haushaltslogik und Berechtigungsprüfung liegen serverseitig.
- Lokale KI auf einem separaten KI-PC und optionale Cloud-KI sollen über eine austauschbare Schnittstelle angebunden werden können.
- Home Assistant bleibt eine austauschbare Integration.
- Skills erhalten minimal notwendige Rechte und müssen kontrolliert aktiviert werden.

## Technisches Zielbild

Die Architektur trennt vier Rollen:

1. **Client:** Browseroberfläche, Ein- und Ausgabe sowie 3D-Avatar auf PC und Tablet.
2. **EMIL Core:** Haushaltskontext, Gespräche, Bewohnerprofile, Berechtigungen, Gedächtnis und Koordination.
3. **KI-Laufzeit:** Lokale Modelle auf einem separaten KI-PC oder optionale Cloud-Modelle.
4. **Datenhaltung und Integrationen:** Kontrollierte Speicherung sowie Anbindung von Home Assistant und weiteren Smart-Living-Komponenten.

Diese Rollen müssen nicht zwingend auf getrennten physischen Geräten laufen. Die spätere Verteilung wird anhand von Ressourcen, Datenschutz, Verfügbarkeit und Wartbarkeit festgelegt.

## Detaillierte Konzepte

- [Prototyp-Zielarchitektur](prototype-target-architecture.md) – Systemschichten, Laufzeitrollen, Kommunikation, Sicherheit und offene Architekturfragen.

## Noch offene Architekturentscheidungen

- Physischer Standort und Deployment-Aufteilung von EMIL Core und Datenhaltung.
- Kommunikationsmodell zwischen Core, Skills und Clients.
- Lokaler Betrieb, Netzwerkzonen und Fernzugriff.
- Datenhaltung, Verschlüsselung, Backups und Migrationen.
- Ereignisverarbeitung und Aufgabenplanung.
- Verfügbarkeit, Wiederherstellung und Updates.
- Mandanten- und Haushaltsisolation für private und gewerbliche Installationen.
- Konkrete Frameworks, Datenbanken, 3D-Engine und Sprachkomponenten.

**Wichtig:** Die Technologieauswahl ist noch nicht abgeschlossen. Kandidaten werden im technischen Konzept bewertet, bevor eine Implementierungsentscheidung getroffen wird.
