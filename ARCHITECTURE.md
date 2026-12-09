# EMIL – Architekturüberblick

Dieses Dokument fasst die übergeordneten Architekturprinzipien und Verantwortungsgrenzen zusammen. Die detaillierte Ausarbeitung erfolgt kapitelweise in der Projektdokumentation.

## 1. Einordnung in Keilitz – Smart Living

EMIL wird als Bestandteil des übergeordneten Angebots **Keilitz – Smart Living** entwickelt. Die Architektur muss deshalb nicht nur die internen EMIL-Komponenten berücksichtigen, sondern auch das Zusammenspiel mit weiteren Smart-Living-Produkten, Installationen, Geräten und Dienstleistungen ermöglichen.

EMIL ist die zentrale Haushaltsintelligenz innerhalb seines eigenen Verantwortungsbereichs. Es ist jedoch nicht automatisch die zentrale technische Instanz für sämtliche Angebote von Keilitz – Smart Living. Übergreifende Produktgrenzen und Verantwortlichkeiten werden im Gesamtkonzept festgelegt.

## 2. Zentrales Architekturmodell

EMIL ist die übergeordnete Haushaltsintelligenz. Innerhalb der Plattform gibt es einen gemeinsamen persönlichen Hausassistenten, über den die Bewohner natürlich mit EMIL interagieren.

Der Assistent hat eine gemeinsame, konfigurierbare Identität und Persönlichkeit. Er verwendet abhängig vom authentifizierten Bewohner unterschiedliche Profile, Berechtigungen und Datenkontexte.

~~~mermaid
flowchart TB
    K[Keilitz – Smart Living<br/>Produkt- und Leistungsökosystem]
    U[Bewohner und autorisierte Nutzer]
    C[PC · Laptop · Tablet<br/>Browser und 3D-Avatar]
    B[EMIL Core<br/>Kontext · Koordination · Berechtigungen]
    D[Daten und Gedächtnis<br/>Haushalt und private Bereiche]
    R[AI Router]
    L[Lokaler KI-PC]
    X[Optionale Cloud-KI]
    S[Skills und Integrationen]
    H[Home Assistant und weitere Systeme]
    K --> B
    U --> C --> B
    B <--> D
    B <--> R
    R --> L
    R --> X
    B <--> S --> H
~~~

Die Darstellung ist konzeptionell. Sie legt weder physische Gerätezuordnung noch konkrete Technologien oder Netzwerkprotokolle fest.

## 3. Grundlegende Trennung

### Endgeräte und Präsentation
Die Weboberfläche und der 3D-Avatar laufen im Browser auf PC, Laptop oder Tablet. Der Client übernimmt Darstellung und Ein-/Ausgabe, aber keine vertrauenswürdigen Sicherheitsentscheidungen.

### EMIL Core
Der Core koordiniert Haushaltskontext, Bewohnerprofile, Gespräche, Aufgaben, Gedächtnis, Berechtigungen, KI-Routing und Integrationen.

### KI-Laufzeit
Lokale Modelle können auf einem separaten KI-PC oder einem anderen geeigneten Server laufen. Cloud-KI kann optional für ausdrücklich zulässige Aufgaben verwendet werden. Die KI-Laufzeit bleibt austauschbar.

### Datenhaltung
Haushaltswissen, Bewohnerprofile, persönliche Informationen, Einstellungen und Aufgaben werden kontrolliert verwaltet. Gemeinsame und private Datenbereiche bleiben getrennt.

### Integrationen
Home Assistant und weitere Smart-Living-Komponenten werden über definierte Schnittstellen und minimale Berechtigungen angebunden.

## 4. Zielbetriebsmodell des Prototyps

- **Entwicklung:** Beginn auf dem Laptop des Entwicklers.
- **Benutzeroberfläche:** Browserbasierte Webanwendung für PC und Tablet.
- **3D-Präsenz:** Echter interaktiver 3D-Avatar von Beginn an.
- **EMIL Core:** Serverseitige Laufzeit; der spätere physische Standort ist noch offen.
- **KI:** Austauschbare Anbindung lokaler Modelle und optionaler Cloud-Dienste.
- **Datenhaltung:** Zentral kontrolliert und unabhängig vom Browser-Client.

EMIL Core, Datenhaltung und KI-Laufzeit müssen nicht auf demselben physischen Gerät betrieben werden. Die Architektur soll sowohl kompakte Installationen als auch eine Trennung auf mehrere Systeme ermöglichen.

## 5. Architekturprinzipien

- Local-first mit optionaler, gezielter Cloud-Nutzung.
- Endgeräte sind Präsentations- und Interaktionspunkte, nicht die alleinige Quelle der Haushaltsintelligenz.
- Identität, Authentifizierung, Autorisierung und Aktionsfreigabe sind getrennte Konzepte.
- Berechtigungen werden serverseitig und unabhängig vom Sprachmodell geprüft.
- Cloud-Aufrufe sind transparent, minimiert und an Datenschutzregeln gebunden.
- Gemeinsamer Haushaltskontext und private Bewohnerdaten bleiben logisch und technisch getrennt.
- Skills und Integrationen erhalten nur minimal notwendige Rechte.
- Home Assistant ist eine austauschbare Integration.
- 3D-Avatar und Oberfläche sind von EMIL Core entkoppelt.
- Komponenten und KI-Anbieter bleiben austauschbar.
- Kundeninstallationen müssen modular konfigurierbar sein.

## 6. Detaillierte Konzepte

- [Systemarchitektur und Prototyp-Zielarchitektur](docs/02-architecture/README.md)
- [Identität, Persönlichkeit und Avatar](docs/03-identity-personality/README.md)
- [KI, Modell-Routing und Gesprächsarchitektur](docs/04-ai-model-routing/README.md)
- [Gedächtnis und Lernen](docs/05-memory-learning/README.md)
- [Proaktive Intelligenz](docs/06-proactive-intelligence/README.md)
- [Haushalt und Berechtigungen](docs/07-household-permissions/README.md)
- [Sicherheit und Vertrauen](docs/08-security-trust/README.md)

## 7. Noch offen

- Physischer Standort und Deployment-Aufteilung von EMIL Core und Datenhaltung.
- Konkrete Programmiersprachen, Frameworks und Datenbanken.
- Konkrete 3D-Engine, Modellpipeline und Avatar-Asset-Format.
- Kommunikationsprotokolle und Sicherheitsmechanismen.
- Lokale KI-Hardware und konkrete Modellserver.
- Sprachkomponenten und Audio-Pipeline.
- Backup-, Update-, Fernzugriffs- und Wiederherstellungskonzept.
- Mandanten- und Haushaltsisolation für private und gewerbliche Installationen.
