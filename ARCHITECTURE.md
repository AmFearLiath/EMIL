# EMIL – Architekturüberblick

Dieses Dokument beschreibt zunächst Architekturprinzipien und Verantwortungsgrenzen. Es ist noch kein verbindlicher Technologie- oder Implementierungsentwurf.

## 1. Zentrales Architekturmodell

EMIL ist die übergeordnete Haushaltsintelligenz. Innerhalb der Plattform gibt es einen gemeinsamen persönlichen Hausassistenten, über den die Bewohner natürlich mit EMIL interagieren.

Der Assistent hat eine gemeinsame, konfigurierbare Identität und Persönlichkeit. Er verwendet jedoch abhängig vom erkannten und authentifizierten Bewohner unterschiedliche Profile, Berechtigungen und Datenkontexte.

```mermaid
flowchart TB
    H[Bewohner und autorisierte Nutzer]
    I[Interaktionskanäle: Sprache, App, Web, Display]
    A[Gemeinsamer persönlicher Hausassistent]
    C[EMIL Core: Kontext, Koordination, Planung]
    U[Bewohnerprofile: Identität, Einstellungen, Rechte]
    P[Policy- und Berechtigungsprüfung]
    M[Haushaltswissen und getrennte persönliche Bereiche]
    R[KI- und Modell-Routing]
    S[Skills und Integrationen]
    D[Geräte, Räume, Dienste, Home Assistant]
    H --> I --> A --> C
    C <--> U
    C <--> P
    C <--> M
    C <--> R
    C <--> S --> D
```

Die Darstellung ist konzeptionell. Sie legt weder Prozesse noch Programmiersprachen, Laufzeitumgebungen oder konkrete Netzwerkprotokolle fest.

## 2. Verantwortungsbereiche

### EMIL Core
Zentrale Koordination von Kontext, Aufgaben, Ereignissen, Planungen und delegierten Tätigkeiten. Der Core verwaltet die Haushaltszusammenhänge und stellt sicher, dass Daten und Aktionen nur im zulässigen Kontext verwendet werden.

### Gemeinsamer persönlicher Hausassistent
Natürliche Interaktion mit den Bewohnern über Sprache, Text und weitere Oberflächen. Der Assistent besitzt eine gemeinsame, konfigurierbare Identität. Er kann die Ansprache und den Gesprächskontext an den jeweiligen Bewohner anpassen, ohne getrennte, voneinander unabhängige Assistenten pro Person vorauszusetzen.

### Bewohnerprofile
Abbildung individueller Identitäten, Einstellungen, Vorlieben, Rollen, Berechtigungen und persönlicher Informationsbereiche. Gemeinsame Haushaltsinformationen und private Bewohnerinformationen müssen klar voneinander getrennt bleiben.

### Identitätsfeststellung
EMIL muss bestimmen können, welcher Bewohner eine Anfrage stellt. Die Erkennung einer Stimme kann dabei ein Signal sein, ist aber für sensible Daten oder kritische Aktionen allein kein ausreichender Identitätsnachweis. Je nach Schutzbedarf ist eine zusätzliche Authentifizierung vorzusehen.

### Policy- und Berechtigungsprüfung
Technisch erzwingbare Prüfung, ob eine Person, ein Assistent, ein Skill oder ein Prozess auf Daten zugreifen oder eine Aktion ausführen darf. Diese Prüfung liegt außerhalb der freien Entscheidung eines Sprachmodells.

### Gedächtnis und Haushaltswissen
Verwaltung von gemeinsamem Haushaltskontext, Bewohnerprofilen, bestätigten Präferenzen, beobachteten Mustern und laufenden Aufgaben. Informationen müssen nach Herkunft, Verlässlichkeit, Geltungsbereich und Berechtigung getrennt werden.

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
- Gemeinsamer Haushaltskontext und private Bewohnerdaten bleiben logisch und technisch getrennt.
- Komponenten und Integrationen müssen austauschbar bleiben.

## 4. Noch offen

Die konkrete Aufteilung in Dienste, Prozesse und Laufzeitkomponenten wird erst nach Abschluss der Produktanforderungen festgelegt. Ebenso offen sind Programmiersprachen, Datenbanken, Message Broker, Sprachkomponenten, Verfahren zur Identitätsfeststellung und Deployment-Ziele.
