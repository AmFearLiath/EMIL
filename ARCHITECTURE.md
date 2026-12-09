# EMIL – Architekturüberblick

Dieses Dokument beschreibt zunächst Architekturprinzipien und Verantwortungsgrenzen. Es ist noch kein verbindlicher Technologie- oder Implementierungsentwurf.

## 1. Einordnung in Keilitz – Smart Living

EMIL wird als Bestandteil des übergeordneten Angebots **Keilitz – Smart Living** entwickelt. Die Architektur muss deshalb nicht nur die internen EMIL-Komponenten berücksichtigen, sondern auch das Zusammenspiel mit weiteren Smart-Living-Produkten, Installationen, Geräten und Dienstleistungen ermöglichen.

EMIL ist die zentrale Haushaltsintelligenz innerhalb seines eigenen Verantwortungsbereichs. Es ist jedoch nicht automatisch die zentrale technische Instanz für sämtliche Angebote von Keilitz – Smart Living. Übergreifende Produktgrenzen und Verantwortlichkeiten werden im Gesamtkonzept festgelegt.

Die Architektur soll:
- offene und klar definierte Integrationsmöglichkeiten vorsehen;
- optionale Komponenten unterstützen, statt eine feste Komplettinstallation vorauszusetzen;
- vorhandene Kundeninstallationen berücksichtigen;
- Integrationen austauschbar halten und unnötige Abhängigkeiten vermeiden;
- eine spätere Zusammenarbeit mit weiteren Smart-Living-Produkten ermöglichen.

## 2. Zentrales Architekturmodell

EMIL ist die übergeordnete Haushaltsintelligenz. Innerhalb der Plattform gibt es einen gemeinsamen persönlichen Hausassistenten, über den die Bewohner natürlich mit EMIL interagieren.

Der Assistent hat eine gemeinsame, konfigurierbare Identität und Persönlichkeit. Er verwendet jedoch abhängig vom erkannten und authentifizierten Bewohner unterschiedliche Profile, Berechtigungen und Datenkontexte.

```mermaid
flowchart TB
    K[Keilitz – Smart Living<br/>Übergeordnetes Produkt- und Leistungsökosystem]
    X[Weitere Smart-Living-Komponenten<br/>Produkte · Installationen · Dienste]
    E[EMIL<br/>Zentrale Haushaltsintelligenz]
    H[Bewohner und autorisierte Nutzer]
    I[Interaktionskanäle<br/>Sprache · App · Web · Display]
    A[Gemeinsamer persönlicher Hausassistent]
    C[EMIL Core<br/>Kontext · Koordination · Planung]
    U[Bewohnerprofile<br/>Identität · Einstellungen · Rechte]
    P[Policy- und Berechtigungsprüfung]
    M[Haushaltswissen und getrennte persönliche Bereiche]
    R[KI- und Modell-Routing]
    S[Skills und Integrationen]
    D[Geräte · Räume · Dienste · Home Assistant]
    K --> E
    K --> X
    H --> I --> A --> C
    E --> C
    C <--> U
    C <--> P
    C <--> M
    C <--> R
    C <--> S --> D
    X <--> S
```

Die Darstellung ist konzeptionell. Sie legt weder Prozesse noch Programmiersprachen, Laufzeitumgebungen oder konkrete Netzwerkprotokolle fest. Die Verbindung zu weiteren Smart-Living-Komponenten ist eine Integrationsmöglichkeit, keine bereits festgelegte technische Kopplung.

## 3. Verantwortungsbereiche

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
Modulare Fähigkeiten und externe Systeme. Jede Integration erhält nur die für ihren Zweck notwendigen Rechte. Home Assistant ist eine Integration unter mehreren möglichen. Weitere Schnittstellen zum Keilitz-Smart-Living-Ökosystem werden nach Bedarf und mit klaren Verantwortungsgrenzen ergänzt.

## 4. Architekturprinzipien

- EMIL bleibt in Produktvision und Architektur an Keilitz – Smart Living ausgerichtet.
- Integrationen in das Smart-Living-Ökosystem erfolgen über klar definierte Schnittstellen und Berechtigungen.
- Lokale Kontrolle und lokale Grundfunktionen haben Vorrang.
- Cloud-Aufrufe sind optional, transparent konfigurierbar und auf notwendige Daten zu begrenzen.
- Identität, Authentifizierung, Autorisierung und Aktionsfreigabe sind getrennte Konzepte.
- Berechtigungen werden an der kontrollierenden Vertrauensgrenze geprüft.
- Sprachmodelle dürfen Berechtigungen nicht selbst erteilen oder Sicherheitsregeln verändern.
- Skills laufen mit minimal erforderlichen Rechten und müssen vor Aktivierung geprüft und freigegeben werden.
- Kritische Aktionen benötigen zusätzliche Schutzmechanismen.
- Gemeinsamer Haushaltskontext und private Bewohnerdaten bleiben logisch und technisch getrennt.
- Komponenten und Integrationen müssen austauschbar bleiben.
- Kundeninstallationen sollen modular konfigurierbar sein; eine vollständige EMIL- oder Smart-Living-Ausstattung darf nicht vorausgesetzt werden.

## 5. Noch offen

Die konkrete Aufteilung in Dienste, Prozesse und Laufzeitkomponenten wird erst nach Abschluss der Produktanforderungen festgelegt. Ebenso offen sind Programmiersprachen, Datenbanken, Message Broker, Sprachkomponenten, Verfahren zur Identitätsfeststellung, Deployment-Ziele und die konkreten Integrationsverträge innerhalb von Keilitz – Smart Living.
