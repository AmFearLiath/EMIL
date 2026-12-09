# EMIL – Produktentscheidungen

Dieses Dokument hält bestätigte Entscheidungen und noch offene Punkte fest. Vorschläge werden nicht automatisch zu verbindlichen Entscheidungen.

## Bestätigte Entscheidungen

| ID | Bereich | Entscheidung | Status |
|---|---|---|---|
| D-001 | Produktname | EMIL ist der vorläufige Produktname. | Vorläufig bestätigt |
| D-002 | Produktidentität | EMIL ist eine zentrale Haushaltsintelligenz. | Bestätigt |
| D-003 | Persönlicher Assistent | EMIL beinhaltet einen persönlichen Assistenten für den Haushalt. | Bestätigt |
| D-004 | Trennung der Konzepte | Die zentrale Haushaltsintelligenz ist nicht mit dem persönlichen Assistenten gleichzusetzen. | Bestätigt |
| D-005 | KI-Architektur | Local-first mit optionaler, gezielter Cloud-Nutzung. | Strategische Richtung bestätigt |
| D-006 | Zielgruppen | Privatkunden und Unternehmen. | Strategische Richtung bestätigt |
| D-007 | Persönlichkeit | Der persönliche Assistent ist individuell konfigurierbar. | Bestätigt |
| D-008 | Berechtigungen | Deny-by-default: Rechte und Datenzugriffe müssen explizit gewährt werden. | Bestätigt |
| D-009 | Home Assistant | Home Assistant ist eine Integration und nicht die Grundlage oder Identität von EMIL. | Bestätigt |
| D-010 | Erweiterbarkeit | Skills und Integrationen sollen modular aufgebaut werden. | Anforderung bestätigt |
| D-011 | Assistentenmodell | Ein gemeinsamer persönlicher Hausassistent dient als zentrale Interaktionsinstanz für die Bewohner eines Haushalts. | Bestätigt |
| D-012 | Bewohnerkontext | Der gemeinsame Assistent berücksichtigt individuelle Bewohnerprofile, persönliche Berechtigungen und getrennte private Informationen. | Produktanforderung bestätigt |
| D-013 | Produktportfolio | EMIL ist ein Bestandteil des übergeordneten Angebots Keilitz – Smart Living und wird konsequent in dessen Gesamtkonzept eingebettet. | Bestätigt |
| D-014 | Entwicklungsumgebung | Die Konzept- und anschließende Prototypentwicklung beginnt auf dem Laptop des Entwicklers. | Bestätigt |
| D-015 | Benutzeroberfläche | EMIL erhält eine browserbasierte Weboberfläche, die auf PC und Tablet nutzbar ist. | Bestätigt |
| D-016 | Avatar | Der Prototyp soll von Anfang an einen echten interaktiven 3D-Avatar verwenden; eine reine 2D-Platzhalterlösung ist nicht das Entwicklungsziel. | Bestätigt |
| D-017 | Trennung von Client und Intelligenz | Die Weboberfläche und der 3D-Renderer laufen auf dem Endgerät. EMIL Core und KI-Anbindung werden serverseitig beziehungsweise auf dafür vorgesehenen Laufzeitumgebungen betrieben. | Architekturleitlinie bestätigt |
| D-018 | Austauschbare KI-Laufzeit | EMIL soll sowohl lokale KI auf einem separaten KI-PC als auch optionale Cloud-KI nutzen können. Die Auswahl muss austauschbar bleiben und darf nicht an ein bestimmtes Endgerät gebunden sein. | Strategische Richtung bestätigt |

## Einordnung in Keilitz – Smart Living

Keilitz – Smart Living ist der übergeordnete Produkt- und Leistungsrahmen. EMIL ist darin die zentrale Haushaltsintelligenz mit persönlichem KI-Assistenten.

Daraus folgen verbindliche Leitlinien:
- Produktentscheidungen für EMIL müssen mit der Ausrichtung und den Zielen von Keilitz – Smart Living vereinbar sein.
- EMIL muss Schnittstellen und Zusammenspiel mit weiteren Smart-Living-Komponenten, Installationen, Geräten und Dienstleistungen berücksichtigen.
- EMIL darf nicht als isolierte Insellösung entwickelt werden.
- EMIL ersetzt nicht automatisch andere Produkte, Installationsleistungen oder Dienstleistungen des Smart-Living-Angebots.
- Die genaue Aufteilung von Verantwortlichkeiten, Funktionen und Produktgrenzen wird im Gesamtkonzept von Keilitz – Smart Living abgestimmt.
- Kundenlösungen müssen modular bleiben.

## Zentrale Produktabgrenzung

- **Keilitz – Smart Living** ist der übergeordnete Angebots- und Produktkontext.
- **EMIL** ist die Plattform und zentrale Haushaltsintelligenz: Sie verwaltet Kontext, Wissen, Gedächtnis, Berechtigungen, Planung, Koordination, KI-Routing, Skills und Integrationen.
- **Der persönliche Hausassistent** ist die gemeinsame, natürliche Interaktionsinstanz innerhalb von EMIL. Seine Identität, sein Name, seine Stimme, sein Erscheinungsbild und seine Persönlichkeit sind konfigurierbar.
- **Die Bewohnerprofile** bilden individuelle Identitäten, Einstellungen, Berechtigungen und persönliche Datenbereiche ab.

## Noch nicht entschieden

- Endgültige Auflösung des Produktnamens EMIL als Akronym.
- Verfahren zur zuverlässigen Identitätsfeststellung und zusätzliche Authentifizierung.
- Trennung von gemeinsamem Haushaltswissen und strikt privaten Informationen.
- Konkrete Autonomiestufen und Berechtigungsmodell.
- Backend-Standort und Aufteilung zwischen EMIL Core, Datenhaltung und KI-Laufzeit.
- Konkrete 3D-Engine, Avatar-Technologie, Modellpipeline und Rendering-Qualitätsstufen.
- Datenbank, Kommunikationsprotokolle und Deployment-Varianten.
- Produktpakete, Lizenzierung und Geschäftsmodell.
- Produkt- und Leistungsstruktur von Keilitz – Smart Living.

## Entscheidungsregeln

1. Eine Entscheidung wird erst als bestätigt markiert, wenn sie ausdrücklich gemeinsam festgelegt wurde.
2. Vorschläge und offene Fragen bleiben als solche gekennzeichnet.
3. Sicherheits- und Datenschutzanforderungen dürfen nicht durch Komfortentscheidungen stillschweigend abgeschwächt werden.
4. Architekturentscheidungen müssen die Produktvision und die Anforderungen aus den Fachkonzepten erfüllen.
5. EMIL-Entscheidungen müssen zusätzlich auf ihre Vereinbarkeit mit Keilitz – Smart Living geprüft werden.
6. Technologieempfehlungen werden erst nach Prüfung von Anforderungen, Alternativen und Auswirkungen verbindlich.
7. Konzeptarbeit und Implementierung bleiben getrennte Phasen.
