# EMIL – Visuelles Avatar-Konzept und 3D-Pipeline

**Status:** Konzeptvorschlag zur gemeinsamen Bewertung. Die Stilrichtung und die technischen Kandidaten sind noch nicht verbindlich beschlossen.

Dieses Dokument konkretisiert, wie EMIL als digitale Persönlichkeit sichtbar wird und wie der 3D-Avatar im Produkt eingesetzt werden soll. Es baut auf dem Kapitel [Identität, Persönlichkeit und Avatar](README.md) auf.

## 1. Gestaltungsziel

EMIL soll als eigenständige digitale Persönlichkeit erkennbar sein. Der Avatar soll Wärme, Kompetenz, Aufmerksamkeit und technische Intelligenz vermitteln, ohne wie ein austauschbarer Chatbot, ein klassischer Sprachassistent oder eine möglichst realistische menschliche Simulation zu wirken.

Die Darstellung soll:
- auf den ersten Blick als EMIL wiedererkennbar sein;
- Emotionen und Gesprächszustände subtil vermitteln;
- modern und hochwertig wirken, ohne überladen zu sein;
- auf großen und kleinen Bildschirmen funktionieren;
- langfristig um alternative Erscheinungsbilder erweitert werden können;
- auch ohne Animation als klare, verständliche Präsenz funktionieren.

**Gestaltungsleitsatz:** EMIL soll nicht nur eine Stimme haben. EMIL soll eine Präsenz haben.

## 2. Empfohlene visuelle Grundrichtung

### 2.1 Empfehlung: stilisierter digitaler Charakter

Als Ausgangspunkt wird ein stilisierter, digital-humanoider Charakter empfohlen. Im Fokus stehen Kopf, Gesicht und gegebenenfalls ein reduzierter Schulter- oder Oberkörperbereich.

Die Empfehlung ist bewusst eine Mitte zwischen einem abstrakten Lichtobjekt und einem fotorealistischen Menschen:
- genug menschliche Ausdrucksfähigkeit für Blickkontakt, Mimik und Lippenbewegungen;
- sichtbar digitale Gestaltung, damit keine realistische menschliche Identität vorgetäuscht wird;
- klare, wiedererkennbare Silhouette;
- hochwertige Materialien und Lichtgestaltung;
- zurückhaltende futuristische Details statt einer Ansammlung von Sci-Fi-Effekten.

Ein abstraktes oder rein geometrisches Erscheinungsbild bleibt als alternative Avatar-Variante denkbar. Es sollte aber nicht die einzige Möglichkeit sein, wenn natürliche Gesprächsreaktionen und eine erkennbare Persönlichkeit zum Produktziel gehören.

### 2.2 Warum kein Fotorealismus als Startpunkt?

Fotorealistische Gesichter stellen hohe Anforderungen an Modellqualität, Hautshader, Augen, Beleuchtung, Rigging und Mikroanimationen. Schon kleine Unstimmigkeiten können künstlich oder irritierend wirken.

Für den ersten Prototyp ist ein bewusst stilisiertes Design robuster:
- weniger problematische Erwartungen an perfekte menschliche Mimik;
- besser kontrollierbare Wiedererkennbarkeit;
- geringerer Aufwand für glaubwürdige Animationen;
- gute Skalierbarkeit auf Tablets;
- mehr Freiheit bei unterschiedlichen Avatar-Stilen.

### 2.3 Charakter statt Effektsammlung

Die Persönlichkeit soll durch Haltung, Blickrichtung, Timing und Mimik vermittelt werden. Partikel, Lichtlinien und holografische Effekte können die Darstellung unterstützen, dürfen aber nicht die eigentliche Figur ersetzen.

Visuelle Effekte sollen Bedeutung haben:
- dezente Lichtreaktion beim Zuhören;
- ruhige Aktivität während der Verarbeitung;
- kontrollierte Betonung beim Sprechen;
- klar erkennbare, aber unaufdringliche Warnsignale.

Dauerhafte starke Leuchteffekte, hektische Partikel oder permanent rotierende Elemente sind zu vermeiden.

## 3. Alternative Stilrichtungen

Die folgenden Richtungen dienen als Designraum, nicht als bereits beschlossene Varianten.

| Stilrichtung | Charakter | Stärken | Risiken |
|---|---|---|---|
| Digital-humanoid | Stilisierter Kopf mit klarer Mimik | Natürlichere Gesprächspräsenz, gute Wiedererkennbarkeit | Mimik und Rigging benötigen Sorgfalt |
| Holografische Präsenz | Lichtbasierte, halbtransparente Figur | Futuristisch, leicht und visuell flexibel | Kann austauschbar oder unpersönlich wirken |
| Robotischer Charakter | Eigenständige technische Figur | Sympathisch, gut stilisierbar, weniger uncanny | Gefahr eines typischen Roboter-Klischees |
| Abstrakte Intelligenz | Geometrische oder organische Form | Sehr eigenständig, geringe menschliche Erwartungen | Begrenzte Mimik und schwierigeres Lippen-Synchronisieren |

**Vorläufige Empfehlung:** Digital-humanoid mit subtilen holografischen oder technischen Gestaltungselementen. Ein eigenständiger Charakter ist wichtiger als ein möglichst spektakulärer Effekt.

## 4. Aufbau und Bildausschnitt

Der Avatar sollte nicht in jeder Ansicht den gesamten Bildschirm dominieren.

### Standardansicht
- Kopf und optional Schultern/Oberkörper;
- ruhige, gut erkennbare Silhouette;
- Gesicht und Augen als primärer Kommunikationsfokus;
- ausreichend Platz für Gesprächsverlauf und Bedienelemente;
- dezente Umgebungsbeleuchtung oder ein zurückhaltender Hintergrund.

### Erweiterte Ansicht

Bei Bedarf kann der Avatar größer dargestellt werden:
- für die Begrüßung oder Einführung;
- bei einer bewussten direkten Unterhaltung;
- in einem optionalen Präsenz- oder Fokusmodus;
- für die Auswahl und Vorschau von Avatar-Varianten.

### Kompakte Ansicht

Auf kleineren Displays oder bei geringer verfügbarer Renderleistung:
- reduzierter Kopf- oder Brustbildausschnitt;
- weniger Postprocessing und Partikel;
- vereinfachte Schatten und Beleuchtung;
- weiterhin erkennbare Zustands- und Sprechreaktionen.

Die Oberfläche bleibt auch ohne sichtbaren Avatar vollständig bedienbar.

## 5. Verhalten und Ausdruck

Der Avatar soll nicht jede Textantwort mit einer übertriebenen Emotion begleiten. Ausdruck und Animation richten sich nach dem Gesprächskontext und dem tatsächlichen Systemzustand.

### Grundverhalten
- ruhige Idle-Bewegung mit natürlichem Blinzeln;
- leichte Blickbewegungen statt starren Fixierens;
- kurze, passende Reaktionen auf neue Eingaben;
- dezente Kopfbewegungen bei Gesprächswechseln;
- synchronisierte Mundbewegungen während der Sprachausgabe;
- kontrollierte Rückkehr in den Ruhezustand.

### Emotionale Zurückhaltung

Emotionen werden als visuelle Kommunikationshilfe eingesetzt, nicht als Behauptung eines menschlichen Innenlebens.
- Freude darf freundlich und subtil sein.
- Sorge darf Aufmerksamkeit vermitteln, ohne Angst zu erzeugen.
- Warnungen müssen verständlich sein, ohne dramatische Animation.
- Bei ernsten Themen bleibt die Darstellung ruhig und respektvoll.
- Die Animation darf den Inhalt einer Antwort nicht verfälschen.

## 6. Avatar-Zustandsmaschine

Die Zustände aus dem Hauptkapitel werden um eine technische Prioritäts- und Übergangslogik ergänzt.

| Priorität | Zustand / Ereignis | Verhalten |
|---:|---|---|
| 100 | Critical / Safety Warning | Sofortige, klare Warnvisualisierung; andere Animationen unterbrechen |
| 90 | Offline / Connection Lost | Offline-Darstellung; keine normale Aktivitätsanimation vortäuschen |
| 80 | Speaking | Sprachsynchronisierte Animation während tatsächlicher Wiedergabe |
| 70 | Listening | Aufmerksamkeit während aktiver Eingabe |
| 60 | Thinking | Ruhige Verarbeitungsanimation |
| 50 | Attention | Kurzzeitige Reaktion auf ein relevantes Ereignis |
| 30 | Understanding | Kurze Übergangsreaktion nach Eingabe |
| 10 | Idle | Standardzustand ohne aktive Interaktion |

Die Zahlen sind ein Vorschlag für die interne Priorisierung, keine finalen API-Werte.

### Übergangsregeln
1. Ein höher priorisierter Zustand darf einen niedrigeren Zustand unterbrechen.
2. Kurzzeitige Animationen dürfen einen aktiven Sprechvorgang nicht versehentlich überlagern.
3. Ende oder Abbruch der Audioausgabe beendet die Sprechanimation unmittelbar.
4. Bei Verbindungsverlust wird kein aktiver Denk- oder Sprechvorgang simuliert.
5. Nach Ende eines Ereignisses kehrt der Avatar in den zum tatsächlichen Systemzustand passenden Zustand zurück.
6. Nicht unterstützte Animationen werden durch einen neutralen Fallback ersetzt.

## 7. Technische Asset-Anforderungen

Das Avatar-Modell sollte für Echtzeit-Rendering im Browser erstellt und optimiert werden.

### Modell und Geometrie
- saubere, nachvollziehbare Topologie;
- kontrollierte Polygonzahl;
- getrennte und sinnvoll benannte Materialbereiche;
- keine unnötig hochauflösenden Geometrien für kleine Darstellungsgrößen;
- konsistente Skalierung und Ausrichtung;
- definierter Ursprung und eine nachvollziehbare Rig-Hierarchie.

### Rig und Gesicht

Für die erste Avatar-Variante werden mindestens benötigt:
- Kopf- und Halsbewegung;
- Augenbewegung und Blickrichtung;
- Blinzeln;
- Augenbrauen- beziehungsweise Stirnbewegung, sofern das Design dies vorsieht;
- Mundöffnung und grundlegende Mundformen;
- einfache emotionale Gesichtsausdrücke;
- neutrale Grundpose.

Blendshapes beziehungsweise Morph Targets sind für Gesichts- und Mundbewegungen ein geeigneter Kandidat. Ob sie für alle Animationen oder in Kombination mit Bones verwendet werden, wird im Pipeline-Test geprüft.

### Animationen

Das erste Animationspaket sollte mindestens enthalten:
- Idle;
- Listening;
- Thinking;
- Speaking-Grundbewegung;
- kurze Begrüßungs- oder Aufmerksamkeitsreaktion;
- Concerned;
- Warning;
- Offline beziehungsweise neutraler Fehlerzustand.

Animationen müssen sauber überblendbar sein. Zustandswechsel dürfen keine sichtbaren Sprünge verursachen.

### Asset-Format

glTF beziehungsweise GLB ist ein geeigneter Kandidat für den Austausch von 3D-Modellen, Materialien, Rigging und Animationen zwischen Erstellung und Browser-Renderer.

Die endgültige Festlegung erfolgt nach einem Test mit dem gewählten Renderer und einem realen Avatar-Asset.

## 8. Lip-Sync und Sprachereignisse

Die Sprechanimation muss an die tatsächliche Audioausgabe gekoppelt sein.

Mögliche Qualitätsstufen:
1. **Audio-Pegel:** Mundbewegung orientiert sich an der Lautstärke. Einfach, aber wenig präzise.
2. **Viseme / Phonem-Synchronisierung:** Sprachdaten liefern Mundformen beziehungsweise Phonem-Zeitpunkte. Deutlich glaubwürdiger.
3. **Erweiterte Gesichtsanimation:** Mundbewegung wird mit Blick, Mimik und subtilen Kopfbewegungen kombiniert.

Für EMIL ist Stufe 2 das angestrebte Ziel, sofern die gewählte Sprachpipeline die notwendigen Zeitinformationen zuverlässig bereitstellt. Stufe 1 kann als Fallback dienen.

Wichtig:
- Lip-Sync folgt dem tatsächlich abgespielten Audio, nicht nur dem generierten Text.
- Bei Unterbrechungen wird die Animation sofort gestoppt.
- Bei Audioausfall darf der Avatar nicht weiter sprechen.
- Die Synchronisierung muss auch bei Streaming-Ausgabe funktionieren.

## 9. Browser-Rendering und Performance

Der Avatar wird clientseitig gerendert. Die Renderqualität richtet sich nach dem Endgerät und der verfügbaren Grafikleistung.

### Qualitätsprofile

| Profil | Einsatz | Eigenschaften |
|---|---|---|
| High | Leistungsfähiger PC | Hochwertige Beleuchtung, Schatten, Materialeffekte und optionale Partikel |
| Balanced | Durchschnittlicher PC und leistungsfähiges Tablet | Reduzierte Effekte, begrenzte Schatten, optimierte Materialien |
| Low | Schwächeres Tablet oder integrierte Grafik | Vereinfachte Beleuchtung, reduzierte Auflösung und minimale Effekte |
| Fallback | WebGL-/GPU-Probleme | Statische Avatar-Darstellung oder klarer Statusindikator |

### Performance-Grundsätze
- Keine unnötigen Renderzyklen, wenn die Ansicht nicht sichtbar ist.
- Rendering-Qualität muss zur verfügbaren Hardware passen.
- Texturen und Modelle werden bedarfsgerecht geladen.
- Große Avatar-Assets dürfen die übrige Oberfläche nicht blockieren.
- Animationen müssen auch bei reduzierter Bildrate verständlich bleiben.
- Der Nutzer muss den Avatar und aufwendige Effekte deaktivieren können.
- Performanceprobleme des 3D-Renderers dürfen keine Backend- oder Gesprächsfunktion beeinträchtigen.

## 10. Technologieprüfung

Folgende Kandidaten sollen in einem späteren Machbarkeitstest verglichen werden:

### Browser-3D
- **Three.js:** schlanke, flexible 3D-Bibliothek mit direkter Kontrolle über Rendering und Animation.
- **Babylon.js:** umfangreiche 3D-Engine mit vielen integrierten Funktionen für Szenen, Materialien, Animationen und Werkzeuge.

Die Entscheidung soll anhand desselben Test-Avatars getroffen werden. Bewertet werden:
- Ladezeit und Speicherverbrauch;
- Rendering auf PC und Tablet;
- Morph Targets und Facial Animation;
- Animationsübergänge;
- Audio-/Lip-Sync-Anbindung;
- Wartbarkeit und Erweiterbarkeit;
- Integration in die geplante Weboberfläche.

### Erstellung der 3D-Assets

Blender ist ein naheliegender Kandidat für Modellierung, Rigging, Animation und Export. Die Asset-Erstellung soll unabhängig von der späteren Browser-Engine bleiben.

## 11. Avatar-Paket und Versionierung

Ein Avatar-Paket soll mindestens folgende Informationen enthalten:
- eindeutige Paket-ID und Version;
- Anzeigename und Beschreibung;
- Vorschaubild;
- Modell- und Materialdateien;
- Rig- und Animationsinformationen;
- unterstützte semantische Zustände;
- empfohlene Qualitätsprofile;
- technische Mindestanforderungen;
- Herkunfts- und Lizenzinformationen.

Ein Paket darf nur geladen werden, wenn es mit der unterstützten Paketversion kompatibel ist. Fehlerhafte oder unvollständige Pakete müssen abgewiesen werden können.

## 12. Prototyp-Umfang

Der erste Prototyp benötigt noch keinen umfangreichen Avatar-Editor und keine große Auswahl an Figuren.

Empfohlener Umfang:
1. eine eigenständige EMIL-Avatar-Grundfigur;
2. Kopf- und Gesichtsanimationen;
3. Idle, Listening, Thinking und Speaking;
4. einfache Lip-Sync-Anbindung;
5. mindestens ein reduziertes Rendering-Profil;
6. Integration in die Weboberfläche;
7. nachvollziehbare Zustandsanzeige und Fallback bei Verbindungsverlust.

Erst wenn dieser Ablauf zuverlässig funktioniert, folgen zusätzliche Emotionen, Avatar-Varianten und umfangreiche Personalisierungsoptionen.

## 13. Offene Designentscheidungen

- endgültige Stilrichtung und Charakter-Silhouette;
- humanoider Kopf, Kopf mit reduziertem Oberkörper oder andere Form;
- konkrete Farb- und Materialwelt;
- Grad der Transparenz und holografischen Effekte;
- erste offizielle EMIL-Avatarvariante;
- Umfang der individuellen Avatar-Anpassung;
- Three.js oder Babylon.js;
- endgültiger Rigging- und Morph-Target-Ansatz;
- konkrete Lip-Sync-Pipeline.

## 14. Abnahmekriterien für den ersten Avatar-Prototyp

Der Avatar-Prototyp gilt konzeptionell als erfolgreich, wenn:
- EMIL als eigenständige Figur erkennbar ist;
- der Avatar im Browser auf PC und Tablet dargestellt wird;
- Idle, Listening, Thinking und Speaking sichtbar unterscheidbar sind;
- Animationen weich und ohne störende Sprünge wechseln;
- Mundbewegungen der Audioausgabe folgen;
- ein Abbruch der Audioausgabe sofort berücksichtigt wird;
- ein reduziertes Qualitätsprofil verfügbar ist;
- ein Rendering-Ausfall die restliche Oberfläche nicht blockiert;
- der Avatar keine Berechtigungs- oder Sicherheitsentscheidungen trifft;
- das Modell später gegen eine andere Avatar-Variante ausgetauscht werden kann.

## 15. Nächster Schritt

Nach Bewertung der visuellen Grundrichtung folgt die Ausarbeitung der KI- und Gesprächsarchitektur. Dabei werden die Ereignisse definiert, die der Avatar tatsächlich benötigt: Eingabe beginnt, Eingabe endet, Verarbeitung startet, Antwort beginnt, Audio wird abgespielt, Antwort wird unterbrochen und Verbindung geht verloren.
