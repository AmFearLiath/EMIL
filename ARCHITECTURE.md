# EMIL – Architekturüberblick

Dieses Dokument beschreibt zunächst Architekturprinzipien und Verantwortungsgrenzen. Es ist noch kein verbindlicher Technologie- oder Implementierungsentwurf.

## 1. Zentrales Architekturmodell

EMIL ist die übergeordnete Haushaltsintelligenz. Der persönliche Assistent ist eine zentrale Interaktionskomponente innerhalb dieser Plattform.

```mermaid
flowchart TB
    H[Bewohner und autorisierte Nutzer]
    I[Interaktionskanäle: Sprache, App, Web, Display]
    A[Persönlicher Assistent: Identität, Stimme, Persönlichkeit]
    C[EMIL Core: Kontext, Koordination, Planung]
    P[Policy- und Berechtigungsprüfung]
    M[Gedächtnis und Haushaltswissen]
    R[KI- und Modell-Routing]
    S[Skills und Integrationen]
    D[Geräte, Räume, Dienste, Home Assistant]
    H --> I --> A --> C
    C <--> P
    C <--> M
    C <--> R
    C <--> S --> D
```

Die Darstellung ist konzeptionell. Sie legt weder Prozesse noch Programmiersprachen, Laufzeitumgebungen oder konkrete Netzwerkprotokolle fest.

## 2. Verantwortungsbereiche

### EMIL Core
Zentrale Koordination von Kontext, Aufgaben, Ereignissen, Planungen und delegierten Tätigkeiten.

### Persönlicher Assistent
Natürliche Interaktion mit den Bewohnern. Er besitzt eine konfigurierbare Identität und kommuniziert im Namen des EMIL-Systems. Er ist nicht selbst die Instanz, die Sicherheitsregeln oder Berechtigungen festlegt.

### Policy- und Berechtigungsprüfung
Technisch erzwingbare Prüfung, ob eine Person, ein Assistent, ein Skill oder ein Prozess auf Daten zugreifen oder eine Aktion ausführen darf. Diese Prüfung liegt außerhalb der freien Entscheidung eines Sprachmodells.

### Gedächtnis und Haushaltswissen
Verwaltung von Haushaltskontext, Bewohnerprofilen, bestätigten Präferenzen, beobachteten Mustern und laufenden Aufgaben. Daten müssen nach Herkunft, Verlässlichkeit, Geltungsbereich und Berechtigung getrennt werden.

### KI- und Modell-Routing
Auswahl lokaler oder optionaler Cloud-Modelle je nach Aufgabe, Datenschutzvorgabe, Verfügbarkeit und Konfiguration. Sicherheits- und Berechtigungsregeln gelten unabhängig vom verwendeten Modell.

### Skills und Integrationen
Modulare Fähigkeiten und externe Systeme. Jede Integration erhält nur die für ihren Zweck notwendigen Rechte. Home Assistant ist eine Integration unter mehreren möglichen.

## 3. Architekturprinzipien

- Lokale Kontrolle und lokale Grundfunktionen haben Vorrang.
- Cloud-Aufrufe sind optional, transparent konfigurierbar und auf notwendige Daten zu begrenzen.
- Identität, Authentifizierung, Autorisierung und Aktionsfreigabe sind getrennte Konzepte.
- Berechtigungen werden an der kontrollierenden Vertrauensgrenze geprüft.
- Sprachmodelle dürfen Berechtigungen nicht selbst erteilen oder Sicherheitsregeln verändern.
- Skills laufen mit minimal erforderlichen Rechten und müssen vor Aktivierung geprüft und freigegeben werden.
- Kritische Aktionen benötigen zusätzliche Schutzmechanismen.
- Komponenten und Integrationen müssen austauschbar bleiben.

## 4. Noch offen

Die konkrete Aufteilung in Dienste, Prozesse und Laufzeitkomponenten wird erst nach Abschluss der Produktanforderungen festgelegt. Ebenso offen sind Programmiersprachen, Datenbanken, Message Broker, Sprachkomponenten und Deployment-Ziele.
