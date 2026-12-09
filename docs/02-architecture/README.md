# 02 – Systemarchitektur

Dieses Dokumentationskapitel wird nach Abschluss der Produktanforderungen konkretisiert.

## Bereits feststehende Leitplanken

- EMIL ist die zentrale Haushaltsintelligenz.
- Der persönliche Assistent ist eine Interaktionskomponente innerhalb von EMIL.
- Local-first mit optionaler Cloud-Nutzung.
- Rechteprüfung und Aktionsautorisierung sind unabhängig vom Sprachmodell.
- Home Assistant bleibt eine austauschbare Integration.
- Skills erhalten minimal notwendige Rechte und müssen kontrolliert aktiviert werden.

## Zu erarbeitende Architekturentscheidungen

- Systemgrenzen und Laufzeitkomponenten.
- Kommunikationsmodell zwischen Core, Skills und Clients.
- Lokaler Betrieb, Netzwerkzonen und Fernzugriff.
- Datenhaltung, Verschlüsselung, Backups und Migrationen.
- Ereignisverarbeitung und Aufgabenplanung.
- Verfügbarkeit, Wiederherstellung und Updates.
- Mandanten- und Haushaltsisolation für private und gewerbliche Installationen.

**Noch keine Technologieauswahl:** Konkrete Frameworks und Datenbanken werden erst nach funktionalen und nichtfunktionalen Anforderungen festgelegt.
