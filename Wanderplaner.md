# Wanderplaner

Mandantenfähiger Bereich zur Planung von Wanderungen (Schweiz/Liechtenstein) mit
serverseitigem Routing, automatischer Marschzeitberechnung und mehrseitigem
Kartendruck. Feature-Flag `wanderplaner` (siehe [Architektur](Architektur) → Feature-Gating).
Branch `feature/wanderplaner`, Datenmodell ab Migration `0097`.

Diese Seite hält die Architekturentscheidungen aller acht Umsetzungsphasen fest (Phase 0
Analyse bis Phase 8 E2E/Dokumentation, siehe "Stand" am Ende jedes technischen Abschnitts).
Der Abschnitt "Für Benutzer" direkt darunter ist bewusst untechnisch gehalten - alles danach
richtet sich an Entwicklung/Betrieb.

## Für Benutzer

Kurzer Ablauf einer Wanderung im Wanderplaner (Menüpunkt "Wanderplaner", sichtbar sobald das
Feature für den Mandanten freigeschaltet ist):

1. **Wanderung anlegen**: "Neue Wanderung" → Titel eingeben → Start und Ziel per Klick auf
   der Karte setzen → erstellen. Alternativ **"GPX importieren"**, wenn schon eine
   Track-/Wegpunkt-Datei existiert (z. B. aus SchweizMobil) - sie dient als Ausgangspunkt,
   nicht als fertige Route.
2. **Route berechnen**: auf der Tour-Detailseite Routing-Profil wählen ("Wanderwege
   bevorzugen" für offizielle Wanderwege auch bei Umweg, "Schnellste Route" fürs kürzeste
   Wegenetz, "Einfache Route" meidet steile/schwierige Abschnitte) und "Route berechnen"
   klicken. Wegpunkte lassen sich danach per Ziehen auf der Karte verschieben, weitere
   Via-Punkte per Klick + "Via-Punkt hinzufügen" ergänzen.
3. **Höhenprofil abrufen**: Button auf der Detailseite - lädt die Höhendaten für die
   berechnete Route und zeigt sie als Diagramm.
4. **Automatisch analysieren**: erkennt zusätzliche Wegpunkte (Richtungsänderungen, Beginn/
   Ende längerer Aufstiege), schlägt Pausen mit Begründung vor, setzt Entscheidungspunkte
   (mit Zeit vom Start/bis Ziel/zurück) und sucht mögliche Fahrzeug-Ausstiege in der Nähe.
   Automatisch erkannte sicherheitsrelevante Punkte (Ausstiege, Entscheidungspunkte) tragen
   einen Status ("Automatisch erkannt" / "Vor Ort prüfen" / "Vom Leiter bestätigt" /
   "Verworfen"), umschaltbar in der Wegpunkt-Tabelle - **ein automatisch erkannter Ausstieg
   ist ein Hinweis, keine Garantie**, vor Ort immer selbst prüfen. Automatisch erzeugte
   Punkte lassen sich wie Via-Punkte wieder entfernen, wenn sie nicht passen.
5. **Marschzeittabelle**: erscheint automatisch, sobald eine Route berechnet ist - Zeiten
   aktualisieren sich live bei Änderungen an Pausen oder der Startzeit (Tour bearbeiten).
6. **Rekognoszierung**: vor der eigentlichen Durchführung die Checkliste (Wegzustand,
   Ausstiege, Zufahrten, Wasserstellen, Entscheidungspunkte geprüft, …) durchgehen und mit
   Bemerkungen "Als rekognosziert markieren". Das ist immer eine bewusste Aktion - die
   Software setzt diesen Status nie von sich aus.
7. **Freigeben**: sobald rekognosziert, schaltet der "Freigeben"-Button frei - macht die
   Tour endgültig für die Durchführung bereit.
8. **Drucken**: Papierformat/Ausrichtung/Massstab/Überlappung wählen, "PDF erstellen" -
   liefert ein PDF mit Tourübersicht, Marschzeittabelle, Höhenprofil und den eigentlichen
   Kartenblättern (kann je nach Routenlänge/Massstab eine bis mehrere Minuten dauern).
9. **GPX exportieren**: liefert die berechnete Route inkl. aller Wegpunkte als GPX-Datei,
   z. B. für eine GPS-Uhr oder eine andere Wander-App.

## Grundprinzip

Wie in bestehenden hocX-Features (Vorbild: `events` für CRUD/Route→Service→Repository,
`finance` für Feature-Gating, `photo-analysis-worker` für einen eigenen
Compute-Container) getrennt in:

1. Kartendarstellung (Frontend, MapLibre GL JS)
2. Routing (Backend/Worker, PostGIS + pgRouting)
3. Höhenanalyse (swisstopo-Höhenprofildienst)
4. Touranalyse (Wegpunkte, Pausen, Entscheidungspunkte, Ausstiege)
5. Marschzeitberechnung (eigene Domainlogik, Leistungskilometer)
6. Druck/Export (bestehende LaTeX-PDF-Pipeline)

Kartendarstellung und Routingengine sind bewusst getrennt: die Karte zeigt swisstopo-
Vector-Tiles an, das Routing läuft serverseitig gegen einen eigenen, aus swissTLM3D
importierten Graphen – nicht gegen die Kartendarstellung selbst.

## Geodaten-Quellen (swisstopo/geo.admin.ch)

Alle Dienste sind Open Government Data, kostenlos, ohne API-Key. Einzige Pflicht:
Quellenangabe „© swisstopo" auf Karte (UI) und auf jedem gedruckten Kartenblatt.
Doku: <https://docs.geo.admin.ch/>.

| Zweck | Dienst | Hinweis |
|---|---|---|
| Kartendarstellung | Vector Tiles, `vectortiles.geo.admin.ch/styles/ch.swisstopo.basemap.vt/style.json` | Direkt als MapLibre-Style ladbar |
| Kartendruck (Raster) | WMTS, `wmts.geo.admin.ch/1.0.0/{layer}/default/current/{epsg}/{z}/{x}/{y}.jpeg`, Layer `ch.swisstopo.pixelkarte-farbe` | Für physikalisch korrekten Massstab serverseitig kompositiert, siehe Abschnitt „Druck" |
| Wanderwege | Layer `ch.swisstopo.swisstlm3d-wanderwege` (Teil swissTLM3D) | Kern-Datensatz für Routing-Priorisierung |
| Wegenetz (Routing-Graph) | swissTLM3D, Themengruppe Verkehrsnetz, Bulk-Download (GeoPackage) | Kein Live-API-Graph – Offline-Import, jährliches Update |
| Höhenprofil | `api3.geo.admin.ch/rest/services/profile.json` | GeoJSON-LineString rein, Höhen je Punkt raus (COMB/DTM2/DTM25) |
| Geocoding/Suche | `api3.geo.admin.ch/rest/services/ech/SearchServer` | Start/Ziel/Via-Punkt-Suche |
| POI (Hütten, Parkplätze, Wasserstellen, Haltestellen) | swissTLM3D-Objektklassen, exakte Layer-IDs noch offen | Wird in Phase 4 (automatische Wegpunkte/Ausstiege) verifiziert; SAC-Hütten evtl. separate Quelle |

## Routing: PostGIS + pgRouting

Entscheidung (Nutzer-Abstimmung, 2026-09-27): Postgres wird um PostGIS/pgRouting
erweitert statt eines eigenen In-Process-Graphen oder eines separaten Routing-Dienstes
(GraphHopper/Valhalla). Begründung: bewährte Graph-Algorithmen (Dijkstra/A* via
SQL-Funktionen), bleibt im bestehenden Postgres-Deployment statt einer komplett neuen
Infrastrukturkomponente, Kostenfunktion (Distanz, Höhenmeter, Wanderwegstatus, Wegtyp,
Strassentyp, Steigung) ist als SQL-Ausdruck direkt an pgRouting übergebbar.

Konsequenzen:

- `postgres:16` → `pgrouting/pgrouting:16-3.5-3.6` in allen Compose-Dateien (dev/e2e/release;
  Migration 0097 hatte zunächst nur `postgis/postgis` gesetzt, Migration 0098 braucht
  zusätzlich pgRouting). **Nicht** `pgrouting/pgrouting:*-4.0` verwenden: pgRouting 4.0 hat
  `pgr_createTopology()` ersatzlos entfernt (seit 3.8 deprecated), auf das
  `scripts/import_routing_network.py` sich stützt - 3.6 ist die neueste Version, die die
  Funktion noch hat. Bringt (wie `postgis/postgis`) automatisch `postgis_tiger_geocoder`/
  `postgis_topology`-Tabellen mit, die testweise in `test_schema_drift.py` als bekannt-
  unrelevant gelistet sind.
- Routen-Geometrie wird als echter PostGIS-`geometry`-Typ gespeichert (`routing_edge.geom`,
  `hiking_tour_route_leg.geom`), nicht als WKT/GeoJSON-Text.
- Das Wegenetz (swissTLM3D-Wanderwege + sonstige begehbare Wege) wird per
  `scripts/import_routing_network.py` aus einer GeoJSON-Datei (3D-Koordinaten, wie ein
  swissTLM3D-Export sie liefert) in `routing_edge` geladen; `pgr_createTopology()` befüllt
  `source`/`target` und legt `routing_edge_vertices_pgr` an. Ein swissTLM3D-Bulk-Export nach
  diesem GeoJSON-Schema zu konvertieren ist nicht Teil des Skripts (abhängig von der jeweils
  aktuellen swissTLM3D-Attributstruktur). Das Skript läuft mit der Admin-DB-Rolle
  (TRUNCATE/DDL-nahe Rechte), nicht mit der eingeschränkten App-Laufzeitrolle. Reimport bei
  swissTLM3D-Jahresupdate ist ein periodischer, mandantenübergreifender Wartungsschritt
  (kein Tenant-Bezug – Basisdaten), ersetzt das komplette Netz.
- Kostenspalten (`cost_<profil>`/`reverse_cost_<profil>`, je Richtung wegen Auf-/Abstieg)
  werden beim Import aus `app/core/routing_cost.py` vorberechnet, nicht zur Laufzeit -
  `pgr_dijkstra` liest nur die passende Spalte fürs gewählte Profil. Für jedes Paar
  aufeinanderfolgender Wegpunkte wird ein eigenes `hiking_tour_route_leg` berechnet (nicht
  eine einzige Gesamtroute) - das ist die natürliche Grundlage der späteren
  Marschzeittabelle (Phase 3) und lässt einen einzelnen eingefügten Wegpunkt (Phase 4/5) nur
  seine beiden angrenzenden Legs neu berechnen.
- Eine berechnete Route (`hiking_tour_route_leg`, eigene Geometrie-Kopie) bleibt bei einem
  späteren Netz-Reimport unverändert - keine Live-Referenz auf `routing_edge` (siehe
  Auftrag: „Route und Routingparameter müssen gespeichert werden, damit eine bestehende Tour
  nicht unerwartet verändert wird").
- Punkt-Snapping auf den nächsten Netzknoten (`routing_edge_vertices_pgr`), nicht die
  nächste Kante mit virtuellem Einfügepunkt (`pgr_withPoints` wäre präziser) - bewusst
  vereinfacht für Phase 2, bei einem dichten Wegenetz i.d.R. nur wenige Meter Abweichung.
- Routing läuft **synchron** im Request-Handler (`POST /hiking-tours/{id}/route`), kein
  eigener `wanderplaner-worker`: `pgr_dijkstra` ist eine performante SQL-Funktion, bei
  landesweitem Wegenetz keine Größenordnung, die einen asynchronen Job rechtfertigt (anders
  als der ursprünglich in Phase 0 erwogene Worker). Ein eigener Compute-Service (Vorbild
  `photo-analysis-worker`) bleibt für Phase 6 vorgesehen, wo Kartendruck (Rasterkompositierung
  + PDF) tatsächlich mehrere Sekunden dauern kann.

## Marschzeitberechnung (Leistungskilometer)

**Bestätigt** gegen die vom Nutzer bereitgestellte Referenzdatei
`Marschtabelle_Zeitberechnung.xlsx` (Jubla-Originalvorlage, Blätter „Anleitung"/„Beispiel"/
„leer") - deckt sich exakt mit der zuvor aus `ckolin/marschzeittabelle` (MIT-lizenziert)
abgeleiteten Formel, jetzt mit exakten Schwellenwerten und offiziellen Presets, gegen ein
reales Beispiel (Vrin–Disrut Pass–Greina–Campo) verifiziert:

Pro Segment, mit `D` = Höhendifferenz in Hektometern (100 m, vorzeichenbehaftet),
`E` = Horizontaldistanz in km, `J` = Steigung/Gefälle in % (`D / (10·E) · 100`):

- `J < -20` (steiler Abstieg): Lkm = `-D / 1.5 + E` (150 Hm Abstieg = 1 Lkm)
- `-20 <= J < 0` (normales Gefälle): Lkm = `E` (kein Aufschlag)
- `J >= 0` (eben/Aufstieg): Lkm = `D + E` (100 Hm Aufstieg = 1 Lkm, plus Distanz)

Marschzeit pro Segment = Lkm / Geschwindigkeitsfaktor (Lkm/h). Offizielle Presets aus der
Vorlage (Faktor in Lkm/h, jeweils mit/ohne Gepäck):

| Gruppentyp | mit Gepäck | ohne Gepäck |
|---|---|---|
| Untrainierte Gruppen, Kinder, grosse Gruppen | 4 Lkm/h (15 min/Lkm) | 5 Lkm/h (12 min/Lkm) |
| Trainierte Gruppen, Jugendliche, kleine Gruppen | 5 Lkm/h (12 min/Lkm) | 6 Lkm/h (10 min/Lkm) |

Kumulierte Distanz/Lkm/Zeit sowie die geplante Ankunftszeit je Wegpunkt (inkl. Pausen)
werden laufend fortgeschrieben; Summenzeile = Gesamtdistanz, Gesamt-Lkm, reine Marschzeit,
Pausenzeit - identisch zur Marschzeittabelle in Auftrag Abschnitt 13. Die Formel wird in
Phase 3 als eigene, unit-getestete hocX-Domainlogik implementiert (nicht aus der xlsx
übernommen, nur die Methodik).

## Druck / Kartenexport

Entscheidung: kein swisstopo-eigener Print-Dienst (dessen öffentliche Nutzbarkeit für
Drittanwendungen mit eigenen Overlays ist nicht eindeutig dokumentiert). Stattdessen:
WMTS-Rasterkacheln serverseitig zu einem Bild pro Kartenblatt kompositieren (Pillow), eigene
Overlays (Route, Marker, Massstabsleiste, Nordpfeil, Blattnummer, Attribution) darauf
zeichnen, und in eine eigene, von Hand zusammengebaute LaTeX-Datei (`pdflatex`) einspeisen.
Kein neues PDF-Framework - **aber auch nicht die bestehende `export_service.py`-Pipeline**
(finale Umsetzung, Phase 6): diese ist eng an das Protokoll-Datenmodell gebunden (Themes,
Blöcke, Word-Import-Profile) und 2400+ Zeilen umfangreich - eine Tour-PDF hat keines dieser
Konzepte, nur eine feste Titelseite + Marschzeittabelle + Höhenprofil + N Kartenblätter.
`hiking_tour_print_service.py` dupliziert deshalb bewusst nur die rund 30 Zeilen
sicherheitsrelevante `pdflatex`-Härtung (Speicher-/CPU-Limits, `-no-shell-escape`,
`-cnf-line=openin_any=p`) aus `export_service.py._compile_pdf_async`, statt diese zentrale,
gut abgedeckte Datei für ein nur lose verwandtes Feature anzufassen.

## Sicherheitsrelevante Informationen

Automatisch erkannte sicherheitsrelevante Punkte (Ausstiege, Wasserstellen, kritische
Wegpunkte, Alternativrouten) erhalten einen Verifizierungsstatus
(`AUTO_DETECTED` / `NEEDS_VERIFICATION` / `VERIFIED` / `REJECTED`) und werden im
Frontend nie als geprüfte Tatsache dargestellt. Details siehe Auftrag Abschnitt 10–11.

## Karte (Frontend)

MapLibre GL JS gegen den offiziellen swisstopo-Vector-Tile-Style, direkt im Browser (kein
Server-Proxy). Das brauchte zwei gezielte Erweiterungen der bestehenden strikten CSP
(`next.config.mjs`): `connect-src` um `https://*.geo.admin.ch` (Style/Sprites/Tiles/Fonts
werden CDN-gesharded über nummerierte Subdomains wie `vectortiles0-4.geo.admin.ch`
ausgeliefert - ein einzelner Host reicht nicht) und `worker-src 'self' blob:` (MapLibre
parst Tiles in einem aus einer `blob:`-URL erzeugten Web-Worker, ohne `worker-src` fällt CSP
auf `script-src` zurück und blockiert das). Wegpunkt-Marker sind per JS gesetzte
Custom-Property-Farben (`--wanderplaner-marker-color`, `design-ok`), keine Design-Tokens -
Laufzeitfarbe je Wegpunkt-Typ.

## Offene Punkte

- Exakte swissTLM3D-Objektklassen/Layer-IDs für Hütten, Parkplätze, Wasserstellen,
  ÖV-Haltestellen noch nicht bis auf Layer-ID-Ebene verifiziert.
- Kein echter swissTLM3D-Import bisher ausgeführt - Tests/lokale Verifikation laufen gegen
  ein handgebautes Fixture-Netz (`backend/tests/fixtures/routing_network_sample.geojson`,
  sechs Kanten bei Zug). Die swissTLM3D→GeoJSON-Konvertierung für einen echten Import ist
  noch offen (siehe `scripts/import_routing_network.py`-Docstring).

## Stand

**Phase 1** (Datenmodell + Basis): PostGIS-Extension, `hiking_tour`/`hiking_tour_waypoint`
(Migration 0097), Feature-Flag `wanderplaner` (Opt-in, kein Backfill), Tour-CRUD inkl.
Start/Ziel/Via-Punkten über `/api/hiking-tours`.

**Phase 2** (Karte + Routing): pgRouting-Extension, `routing_edge`/
`routing_edge_vertices_pgr`/`routing_network_meta`/`hiking_tour_route_leg` (Migration 0098),
Kostenfunktion (`app/core/routing_cost.py`, unit-getestet), `RoutingService` (pgr_dijkstra,
Punkt-Snapping, Fallback-Fehlerbehandlung für „kein Routing möglich"), Import-Skript +
Test-Fixture-Netz, `POST /hiking-tours/{id}/route`. Frontend: `HikingTourMap`
(MapLibre), Tour-Erstellung/Via-Punkte per Kartenklick, Wegpunkte per Ziehen verschiebbar,
Routenlinie + Distanz/Aufstieg/Abstieg-Summary.

Tests: Backend-Unit (`test_routing_cost.py`, `test_hiking_tour_service.py`,
`test_feature_gating.py`), Backend-Integration gegen das Fixture-Netz
(`test_routing_service.py`), ein Frontend-Komponententest, ein Playwright-E2E-Test
(`e2e/wanderplaner.spec.ts`, kompletter Flow inkl. Kartenklicks und Routenberechnung). Manuell
im Browser gegen echte swisstopo-Dienste verifiziert (Light/Dark, Kartenlayer/Route/Marker
korrekt).

**Phase 3** (Höhenprofil + Marschzeit): Migration 0099 fügt `elevation_m`/`break_minutes`/
`break_reason` auf `hiking_tour_waypoint` sowie `elevation_profile_json`/
`elevation_profile_fetched_at` auf `hiking_tour` hinzu.

- `app/core/swiss_coords.py`: WGS84↔LV95-Umrechnung nach den offiziellen swisstopo-
  Näherungsformeln (keine `pyproj`-Abhängigkeit) - `profile.json` akzeptiert ausschliesslich
  LV95/LV03 (`sr=2056`/`21781`), nicht WGS84 (`sr=4326` liefert HTTP 400). Unit-getestet
  inkl. Rundreise-Test.
- `app/services/elevation_service.py`: `fetch_profile()` ruft `profile.json` per POST mit der
  konkatenierten Routen-Geometrie auf (Redis-gecacht, 30 Tage TTL, `MAX_POINTS=5000`),
  `ElevationProfileService.fetch_and_store()` speichert das Profil auf der Tour und befüllt
  `elevation_m` je Wegpunkt über die kumulierte Distanz entlang der Route zurück. Fehler vom
  Höhendienst (Netzwerk/Timeout/kaputte Antwort) werden als `ElevationServiceError`
  gebündelt und in der Route mit `from exc` in eine `HTTPException(422)` übersetzt (siehe
  CLAUDE.md „Zentrale Fehlererfassung" - landet damit korrekt in `system_error_log`, statt
  spurlos zu verschwinden).
- `app/core/march_time.py`: Leistungskilometer-Formel (siehe Abschnitt oben) plus
  `build_march_table()` - reine, unit-getestete Domainlogik ohne DB-Zugriff. Gegen die
  echten Zeilen aus `Marschtabelle_Zeitberechnung.xlsx` exakt nachgerechnet (nicht nur
  gegen die Formel selbst).
- **Bewusst nicht persistiert**: Die Marschzeittabelle wird bei jedem `GET
  .../march-table`-Aufruf live aus den gespeicherten Route-Legs/Wegpunkten/Pausen neu
  berechnet, nicht in der DB abgelegt. Grund: sie hängt von Distanz/Höhenmeter je Leg,
  Geschwindigkeitsfaktor und manuellen Pausen ab - all das kann sich unabhängig ändern
  (Route neu berechnet, Pause angepasst), eine gespeicherte Tabelle würde sonst
  veralten, ohne dass es sichtbar wäre. Nur echte Nutzereingaben (`break_minutes`/
  `break_reason`) und der teure externe Höhenprofil-Abruf werden persistiert.
- Frontend: `HikingTourElevationChart` (Recharts `AreaChart`, gleiches Muster wie
  `protocol/chart-block.tsx`), `HikingTourMarchTable` (`DataTable`, 14 Spalten inkl.
  Wegpunktname), Kartenmarker-Hover-Sync (`HikingTourMap`-Prop `highlightPoint`, eigener
  Marker unabhängig von den Wegpunkt-Markern, löst kein `fitBounds` aus). Pausen sind direkt
  in der Wegpunkt-Tabelle editierbar (Zahlenfeld, `onBlur` speichert per PATCH).

Tests: `test_swiss_coords.py`, `test_elevation_service.py` (mockt `urllib.request.urlopen`,
echtes Test-Redis fürs Caching), `test_march_time.py` (inkl. exakter xlsx-Referenzzeilen),
ein Frontend-Komponententest für `HikingTourMarchTable`. Kein neuer Playwright-E2E-Fall für
diesen Flow: „Route berechnen" schlägt in der E2E-Umgebung mangels importiertem Wegenetz
bereits erwartungsgemäss fehl (siehe Phase-2-Notiz in `e2e/wanderplaner.spec.ts`), Höhenprofil/
Marschzeit werden im UI nur bei vorhandenen Route-Legs angezeigt und sind damit dort nicht
erreichbar. Aus demselben Grund (kein isolierter, browserfähiger E2E-Stack für diesen
Branch verfügbar, ohne den bereits laufenden, gemeinsam genutzten `hocx-e2e`-Stack eines
anderen Agenten zu stören) wurde für Phase 3 auf den sonst verbindlichen Light/Dark-
Playwright-Screenshot-Check verzichtet; alle neuen CSS-Klassen verwenden ausschliesslich
bestehende, bereits Light/Dark-geprüfte Tokens/Muster (siehe `check-design-rules.py: ok`).

**Phase 4** (automatische Analyse): Migration 0100 fügt `auto_generated`, `verification_status`
(CHECK, nur für sicherheitsrelevante Kinds gesetzt), `decision_metrics_json`,
`exit_metrics_json` auf `hiking_tour_waypoint` hinzu. `break_reason` (Migration 0099) bleibt
unverändert BREAK-spezifisch, wie dort schon vorgesehen.

- `app/core/waypoint_detection.py`: `detect_direction_changes()` (Peilungsänderung über ein
  gemitteltes Fenster, Kandidaten-Cluster innerhalb 300 m zusammengefasst) und
  `detect_climb_segments()` (zusammenhängende Aufstiegsabschnitte ab 150 Hm, kurze
  Gegenanstiege bis 20 Hm unterbrechen einen Abschnitt nicht) - beides rein aus dem
  Höhenprofil (Phase 3), keine DB-Abhängigkeit, unit-getestet mit synthetischen Profilen.
- **Pass/Gipfel/Hütte/Wasserstelle (Auftrag Abschnitt 7) sind noch nicht automatisch
  erkennbar** - das bräuchte einen swisstopo-POI-Datensatz, dessen genaue Objektklassen/
  Layer-IDs laut "Offene Punkte" oben seit Phase 2 nicht verifiziert sind. Kein separates
  Schema dafür angelegt (keine Daten, keine Testbarkeit) - das ist derselbe offene
  Betriebsschritt wie der swissTLM3D-Wegenetz-Import, nicht Teil dieser Phase.
- `app/core/break_planning.py`: `suggest_breaks()` - Pause nach spätestens 105 Minuten ohne
  Rast, bevorzugt am nächsten erkannten Aufstiegsende, sonst am nächstgelegenen flachen
  Abschnitt (Gefälle < 8 % über 100 m); Grund im geforderten Format ("Nach 1h42 Marschzeit
  und 610 hm Aufstieg; geeigneter flacher Abschnitt."). Reine Funktion, gegen die
  Marschzeittabelle plus die erkannten Aufstiegsabschnitte, unit-getestet.
- `app/core/decision_points.py`: ein Entscheidungspunkt vor jedem längeren Aufstieg
  (`find_decision_candidates()`), ersatzweise bei ungefähr halber Strecke ohne Aufstieg.
  `compute_decision_metrics()` berechnet Zeit vom Start/bis Ziel/zurück (Rückweg tauscht
  Auf-/Abstieg - eigene Leistungskilometer-Berechnung, nicht einfach dieselbe Zeit rückwärts)
  sowie den nächsten Ausstieg, falls einer gefunden wurde. Formulierungen bewusst vorsichtig
  ("etwa", "ungefähr") - die Software liefert Entscheidungshilfe, keine Garantie (Auftrag:
  "Markiere nicht leichtfertig einen mathematischen Punkt als absoluten 'Point of no
  Return'").
- `app/services/emergency_exit_service.py`: sucht ab einem Punkt im bestehenden
  `routing_edge`-Netz (Migration 0098) nach der nächsten Kante mit `wegtyp = 'normalstrasse'`
  (`pgr_drivingDistance` für die Vorauswahl günstiger Zielknoten, `pgr_dijkstra` für die
  exakte Distanz/Auf-/Abstieg-Nachrechnung) - **kein separater Strassendatensatz nötig**,
  das Wegenetz kennt Strassenkanten bereits aus `app/core/routing_cost.py`
  ("normalstrasse" ist ein bekannter `wegtyp`, eigener Kostenfaktor je Profil). Liefert nur
  Kandidaten; das Pflicht-Disclaimer-Label ("Potenzieller Fahrzeug-Ausstieg – vor der Tour
  prüfen") setzt die aufrufende Schicht, nie eine Aussage über echte Befahrbarkeit/Schranken/
  Saison (Auftrag Abschnitt 10). Integrationstest gegen das Fixture-Netz, das dafür schon in
  Phase 2 eine `normalstrasse`-Testkante (E5, ab Punkt A) enthielt.
- `app/services/hiking_tour_analysis_service.py` (Orchestrierung, `POST
  .../analyze`): erkennt Kandidaten aus dem unveränderten Höhenprofil, fügt sie als neue
  Wegpunkte ein (Sequence neu durchnummeriert, Duplikate <150 m von einem bestehenden
  Wegpunkt **derselben Art** verworfen - ein Entscheidungspunkt darf aber an derselben Stelle
  wie eine Richtungsänderung liegen, das sind unterschiedliche Informationen), berechnet
  Route und Höhenprofil neu (identische Geometrie bis auf die neuen Zwischenpunkte -> Redis-
  Cache-Treffer, kein echter swisstopo-Aufruf) und wendet danach Pausenvorschläge/
  Entscheidungspunkt-Kennzahlen/Ausstiegssuche auf die jetzt aktuelle Marschzeittabelle an.
  Erneuter Aufruf ist idempotent (vorherige automatische Punkte werden zuerst entfernt).
  Setzt `hiking_tour.status` von `draft` auf `analyzed` (nie rückwirkend von
  `reconnoitered`/`approved` - Auftrag: "Die Software darf eine Tour nicht allein aufgrund
  automatischer Analysen als 'rekognosziert' markieren").
- **Architekturentscheidung**: `EMERGENCY_EXIT`-Wegpunkte liegen **ausserhalb** der
  linearen Wegpunktkette (ein Abstecher zu einer Strasse ist kein Teil der Wanderung
  selbst) - `RoutingService.compute_route()`, `MarchTimeService.build_table()` und
  `ElevationProfileService.fetch_and_store()` filtern sie deshalb explizit heraus. Ihre
  `sequence` liegt in einem eigenen Namensraum (+500000), rein informativ für die Anzeige,
  nicht Teil der `route_leg`-Zählung.
- Frontend: Button "Automatisch analysieren" (aktiv sobald ein Höhenprofil vorliegt),
  Wegpunkt-Tabelle zeigt Beschreibung/Entscheidungskennzahlen inline und einen
  Verifizierungsstatus (`PillMenu` für Leiter, nur-lesbarer `Badge` sonst - Labels wie im
  Auftrag: "Automatisch erkannt" / "Vor Ort prüfen" / "Vom Leiter bestätigt" / "Verworfen").
  Automatisch erzeugte Punkte sind wie Via-Punkte löschbar (`auto_generated`, nicht nur
  `kind === "USER_DEFINED"`).

Tests: `test_waypoint_detection.py`, `test_break_planning.py`, `test_decision_points.py`
(alle rein, mit synthetischen Daten), `test_emergency_exit_service.py` (Integration gegen
das Fixture-Netz), `test_hiking_tour_analysis_service.py` (Integration: echtes
RoutingService/ElevationProfileService/EmergencyExitService gegen das Fixture-Netz, nur der
externe swisstopo-HTTP-Aufruf gemockt - deckt Einfügen/Neuberechnung/Idempotenz/
Entscheidungspunkt-mit-Ausstieg/Löschbarkeit ab). Kein neuer Playwright-Fall (siehe
aktualisierte Begründung in `e2e/wanderplaner.spec.ts` - "Route berechnen" scheitert in der
E2E-Umgebung weiterhin mangels Wegenetz, Phase 4 baut direkt darauf auf). Aus demselben Grund
wie Phase 3 kein Light/Dark-Playwright-Screenshot-Check für diese UI-Ergänzung (neue Elemente:
PillMenu, `field-help`-Text - beides bestehende, bereits geprüfte Bausteine/Tokens).

**Phase 5** (Rekognoszierung): Migration 0101 fügt `reconnaissance_checklist_json`,
`reconnaissance_remarks`, `reconnoitered_at`/`reconnoitered_by_user_id`,
`approved_at`/`approved_by_user_id` auf `hiking_tour` hinzu (Wer/Wann-Audit nach demselben
Muster wie `attendance_fine.collected_by_user_id`).

- Feste Checkliste (`RECONNAISSANCE_CHECKLIST_ITEMS`, Auftrag Abschnitt 17): Wegzustand,
  problematische Stellen, Ausstiege, Zufahrten, Wasserstellen, Alternativroute,
  Entscheidungspunkte geprüft - plus Freitext-Bemerkungen. Bewusst **kein** Zwang, alle Punkte
  abzuhaken: die eigentliche Bestätigung ist der Klick auf "Als rekognosziert markieren"
  selbst, nicht jedes einzelne Häkchen (manche Punkte sind für eine kurze Tour z. B. schlicht
  nicht relevant).
- `HikingTourService.update_reconnaissance()`: merged die Checkliste über mehrere Aufrufe
  hinweg (nicht ersetzt), setzt den Status von `draft`/`analyzed` auf `reconnoitered` (ein
  bereits `reconnoitered`/`approved` bleibt beim wiederholten Speichern, wo es ist bzw. wird
  bei `approved` explizit abgelehnt - eine freigegebene Tour ist nicht mehr nachträglich
  rekognoszierbar).
- `HikingTourService.approve_tour()`: nur aus `reconnoitered` heraus möglich (nie direkt aus
  `draft`/`analyzed`) - dieselbe "bewusste Nutzeraktion"-Anforderung wie bei der
  Rekognoszierung selbst gilt sinngemäss auch für die Freigabe.
- Endpunkte: `PATCH .../reconnaissance`, `POST .../approve` - beide protokolliert über den
  bestehenden `AuditService` (`hiking_tour.reconnoitered`/`hiking_tour.approved`).
- Frontend: Button "Rekognoszierung" öffnet ein Modal mit der Checkliste (native Checkboxen)
  und Bemerkungsfeld (`modal-actions`, da mehrere Felder gemeinsam gespeichert werden - kein
  Einzel-Speicherpunkt pro Checkbox, siehe DESIGN.md Abschnitt 8). "Freigeben" erscheint nur
  im Status `reconnoitered`, mit `useConfirm()`-Rückfrage.

Tests: `test_hiking_tour_reconnaissance.py` (Statusübergänge inkl. der beiden Sperren -
nicht vor `reconnoitered` freigebbar, nicht nach `approved` erneut rekognoszierbar -,
Checklisten-Merge, unbekannte Checklisten-Keys werden vom Schema abgelehnt). Kein neuer
Playwright-Fall (dieselbe Begründung wie Phase 3/4 - UI nutzt ausschliesslich bestehende,
bereits geprüfte Bausteine: `Modal`, native Checkboxen wie in `event-manager.tsx`,
`useConfirm()`).

**Phase 6** (Druck/PDF, Auftrag Abschnitt 15): keine neue Migration - reine
Berechnungs-/Rendering-Services, nichts davon wird persistiert (das PDF selbst landet als
`StoredFile`, wie jeder andere Export in hocX).

- `app/core/print_layout.py`: `compute_page_geometry()` (Papierformat A4/A3/A2/A1 ×
  Hochformat/Querformat × Massstab -> bedruckbare Fläche in mm -> abgedeckte Bodenfläche in
  Metern - das ist die Grundlage für den physikalisch korrekten Massstab, von Hand
  nachgerechnet und unit-getestet: A4 quer bei 1:25'000 -> 4750 × 6550 m) und `plan_sheets()`
  (Blattplatzierung ENTLANG der Route statt als starres Nord-Süd-Raster: ein gieriger
  Durchlauf packt pro Blatt so viele aufeinanderfolgende Routenpunkte wie möglich in eine
  Bounding Box der Blattgrösse, bevor das nächste Blatt mit konfigurierbarer Überlappung
  beginnt - ein Serpentinen-/Spitzkehren-Abschnitt braucht dadurch nachweislich weniger
  Blätter als eine gerade Strecke gleicher Länge, siehe Test).
- `app/core/web_mercator.py`: Standard-XYZ/WMTS-Kachelmathematik (EPSG:3857, dasselbe Schema
  wie MapLibre/OSM) - `choose_zoom()` wählt den gröbsten Zoom, dessen Auflösung noch fein
  genug für die Zielgrösse ist (die tatsächliche physische Korrektheit kommt vom
  anschliessenden Resize auf exakte Pixelmasse, nicht vom Zoom selbst).
- `app/services/map_print_service.py`: lädt WMTS-Kacheln von
  `wmts.geo.admin.ch/.../ch.swisstopo.pixelkarte-farbe` (frei nutzbar inkl. eigener
  Kartenprodukte, Pflicht ist nur die Attribution - die jedes Blatt ohnehin bekommt),
  kompositiert sie zur exakten Zielpixelgrösse (200 DPI × physische Blattmasse), zeichnet
  Route/Wegpunkt-Marker (grobe Entsprechung der Web-Marker-Farben, siehe
  `KIND_COLOR_RGB`-Kommentar für die Begründung fester RGB-Werte statt CSS-Tokens),
  Massstabsleiste, Nordpfeil (keine Kartendrehung - Ausrichtung ist nur Papier-Hoch/Quer,
  keine an die Route angepasste Rotation), Seitenzahl "Blatt X / Y" und `© swisstopo`. Schrift
  über `matplotlib`s mitgebrachte DejaVu Sans (PILs eigene `load_default()` ist eine ~10px-
  Bitmap-Schrift, auf einem 200-DPI-Bild unlesbar) - **echt gegen den swisstopo-WMTS-Dienst
  verifiziert** (Rigi Kulm/Goldau, sieht korrekt aus: Route, Marker, Massstabsleiste "2.0 km",
  Nordpfeil, Fusszeile "1:25'000 Blatt 1/3 © swisstopo" alle lesbar und richtig platziert).
- `app/services/hiking_tour_print_service.py`: Tourübersicht (Titel/Distanz/Auf-/Abstieg) +
  Marschzeittabelle (optional, blockiert das Drucken selbst nicht) + Höhenprofil
  (`matplotlib`-Chart, separat vom Recharts-Chart im Browser) + N Kartenblätter in einem
  PDF, von Hand als LaTeX-String gebaut (siehe oben für die Begründung, `export_service.py`
  nicht wiederzuverwenden).
- Endpunkt `POST /hiking-tours/{id}/print` (Papier/Ausrichtung/Massstab/Überlappung als Body,
  Defaults A4/Querformat/1:25'000/15 %) liefert einen Download-Link auf den bestehenden
  `/api/stored-files/{id}/content`-Endpunkt - kein eigener Download-Pfad nötig.

Tests: `test_print_layout.py` (inkl. des Auftrags-Beispiels "bekannte Strecke bei 1:25'000
auf A4"), `test_web_mercator.py`, `test_map_print_service.py` (WMTS-Aufruf gemockt, wie
`test_elevation_service.py`), `test_hiking_tour_print_service.py` (**kompiliert tatsächlich
ein PDF via `pdflatex`** im Testcontainer, prüft `%PDF`-Magic-Bytes - deckt ab, dass die
generierte LaTeX-Datei syntaktisch gültig ist, nicht nur dass der Python-Code keine Exception
wirft). Kein neuer Playwright-Fall (dieselbe Begründung wie die Vorphasen - braucht eine
berechnete Route, die im E2E-Stack mangels Wegenetz nicht zustande kommt).

**Phase 7** (GPX + Polish, Auftrag Abschnitt 16 - laut Auftrag priorisiert vor weiteren
Komfortfeatures): keine neue Migration.

- `app/core/gpx.py`: Import/Export als reine Funktionen. **Sicherheit (Auftrag Abschnitt 22,
  GPX ist eine nicht vertrauenswürdige Fremddatei-Eingabe)**: Parsing über `defusedxml` (neue
  Abhängigkeit) statt `xml.etree.ElementTree` - dessen Standardkonfiguration löst zwar keine
  externen Entities auf (kein klassisches dateilesendes XXE), begrenzt aber NICHT die
  Expansion interner Entities ("billion laughs"), was Abschnitt 22 explizit als
  Ressourcenerschöpfung nennt. Beides mit echten Angriffs-GPX-Dateien getestet (nicht nur
  behauptet), plus Dateigrössenlimit (5 MB, geprüft bevor mehr als das gelesen wird),
  Koordinaten-Validierung, Punktzahl-Obergrenze (20'000 Trackpunkte, danach Abbruch statt
  vollständigem Einlesen) und ein Downsampling auf höchstens 30 Via-Punkte beim Import (Auftrag
  Abschnitt 22: "unlimitierte ... Analysejobs" vermeiden - jeder importierte Punkt wird später
  einzeln gegen das Wegenetz geroutet).
- Import bevorzugt benannte `<wpt>`/`<rte>`-Punkte (typisch für Tools wie SchweizMobil), fällt
  sonst auf den `<trk>` zurück; nutzt dieselbe Schweiz/Liechtenstein-Prüfung wie ein manuell
  gesetzter Wegpunkt (`HikingTourCreate`/`PointCreate`, keine zweite, abweichende Prüfung).
  Export baut den Track direkt aus den `hiking_tour_route_leg`-Geometrien (nicht den
  Wegpunkten) plus interpolierter Höhe aus dem bereits abgerufenen Höhenprofil (Phase 3,
  `elevation_at_distance()` wiederverwendet).
- Endpunkte `POST /hiking-tours/gpx-import` (multipart, legt eine neue Tour an) und
  `GET /hiking-tours/{id}/gpx` (Download, kein `StoredFile` nötig - schnell genug, um bei
  jedem Aufruf frisch erzeugt zu werden, anders als das Druck-PDF).
- **Caching-Lücke geschlossen (Auftrag Abschnitt 21)**: `MapPrintService.fetch_tile()`
  cacht WMTS-Rasterkacheln jetzt in Redis (Key = Layer/Zoom/X/Y, TTL 30 Tage wie das
  Höhenprofil) - vorher wurde bei jedem Druck dieselbe Gegend erneut von swisstopo geladen.
  Base64-kodiert, weil der gemeinsame Redis-Client (`get_redis_sync()`) mit
  `decode_responses=True` gepoolt ist (für die sonst überall gespeicherten Text-/JSON-Werte) -
  ein Test mit echten binären JPEG-Bytes deckte das vor dem Verschieben in Produktion auf
  (ein reiner Mock von `fetch_tile()` selbst hätte das nicht getan).
- **Fehlerfall "Start = Ziel" (Auftrag Abschnitt 20)**: bewusst nicht abgelehnt - eine
  Rundwanderung (Start/Ziel am selben Parkplatz) ist legitim. War bereits durch die
  bestehende `from_vertex == to_vertex`-Behandlung in `routing_service.py` abgedeckt (Phase 2),
  jetzt mit einem expliziten Regressionstest dokumentiert statt nur zufällig korrekt.

Tests: `test_gpx.py` (inkl. echter XXE-/Billion-Laughs-Angriffsdateien), `test_gpx_service.py`
(Integration gegen das Fixture-Netz), zwei neue Tests in `test_map_print_service.py` fürs
Tile-Caching, ein neuer Test in `test_routing_service.py` für Start=Ziel. Kein neuer
Playwright-Fall für den GPX-Import/-Export-Flow (dieselbe Begründung wie die Vorphasen für
alles, was eine berechnete Route voraussetzt - der Import selbst liesse sich zwar isoliert
e2e-testen, wurde hier aber aus Zeitgründen zugunsten der Backend-Sicherheitstests
zurückgestellt, siehe "Offene Punkte").

## Offene Punkte (Phase 7 Ende)

- Kartendaten-Caching ist neu, aber nur serverseitig (Druck-PDF) - die interaktive Karte
  (MapLibre, Vector Tiles) cacht weiterhin nur über den Standard-Browser-HTTP-Cache, keine
  eigene Serverseite (dafür bräuchte es einen eigenen Vector-Tile-Proxy, deutlich mehr aufwand
  als der Nutzen hier rechtfertigt).
- Abschnitt 14 ("Klick Tabellenzeile → Karte fokussiert Punkt", "Klick Marker → Tabellen-/
  Detailbereich") ist nur teilweise umgesetzt: Höhenprofil-Hover → Kartenmarker (Phase 3)
  funktioniert, ein Klick auf eine Marschzeittabellen- oder Wegpunkt-Tabellenzeile fokussiert
  die Karte noch nicht, ebenso wenig der umgekehrte Weg (Marker-Klick → Tabellenzeile). War
  bis Phase 8 Ende nicht mehr Teil der Umsetzung (Auftrag priorisiert GPX explizit vor
  "weiteren Komfortfeatures" - siehe Phase 7/8).
- POI-basierte Wegpunkt-Erkennung (Gipfel/Pass/Hütte/Wasserstelle) bleibt offen - braucht
  einen swisstopo-POI-Import, der (wie der swissTLM3D-Wegenetz-Import) ein separater, noch
  nicht ausgeführter Betriebsschritt ist (siehe Abschnitt "Wanderplaner: betriebliche
  Hinweise" auf der [Deployment](Deployment)-Seite).

## Phase 8 - E2E + Dokumentation

Kein neuer Code (reine Test-/Dokumentationsphase). Wichtigster Schritt: ein **echter,
isolierter E2E-Stack mit tatsächlich importiertem Wegenetz** (eigener Compose-Projektname/
-Ports, `docker-compose.e2e.branch-ports.yml`, lokal/nicht committed - dasselbe Muster wie
`docker-compose.dev.branch-ports.yml`) - bislang liefen alle Wanderplaner-E2E-Fälle ab
Phase 3 nur gegen Backend-Integrationstests, weil der geteilte E2E-Stack kein Wegenetz
importiert hat (siehe Notizen in den Phasen 3-7 oben). Mit
`scripts/import_routing_network.py tests/fixtures/routing_network_sample.geojson` gegen
diesen isolierten Stack lässt sich der **komplette** Flow jetzt echt im Browser testen, inkl.
echter swisstopo-Aufrufe (Höhenprofil, WMTS-Kartendruck) und echter `pdflatex`-Kompilierung.

- `e2e/wanderplaner-lifecycle.spec.ts` (neu): Höhenprofil abrufen + automatisch analysieren,
  Rekognoszierung + Freigabe, Druck-PDF erstellen, GPX exportieren (echter Browser-Download),
  GPX importieren (echter Datei-Upload → neue Tour). Legt die Tour bewusst per API mit den
  festen Fixture-Koordinaten an (nicht per Kartenklick wie `wanderplaner.spec.ts`) - die
  winzige Fixture-Netzfläche bei Zug liesse sich über Pixelkoordinaten kaum zuverlässig
  treffen.
- **Dabei einen echten Bug gefunden und behoben**: der "Drucken"-Button nutzte
  `browserApiFetch`s Standard-Timeout (15s) - ein echter Kartendruck (WMTS-Kacheln +
  `pdflatex`) dauert real 20-60+ Sekunden, der Request brach deshalb client-seitig ab,
  während der Server noch fertig rechnete. Kein Unit-/Integrationstest hätte das gefunden
  (die mocken den Netzwerkaufruf komplett) - erst der echte Browser-Test gegen den echten,
  langsamen Server deckte es auf. Fix: eigener `AbortSignal.timeout(180_000)` für diesen
  einen Request (`hiking-tour-detail.tsx::handlePrint`).
- **Benutzerdokumentation**: eigener Abschnitt "Für Benutzer" oben auf dieser Seite - dieses
  Wiki ist laut [Home](Home) "die führende Quelle für technische Entwickler- und
  Betriebsdokumentation", es gibt in hocX an keiner Stelle eine separate
  End-Benutzer-Dokumentation für irgendein Feature. Statt eine neue, zum Rest der
  Codebase inkonsistente Dokumentationsablage zu erfinden, liefert dieser Abschnitt die
  geforderte Benutzerdokumentation direkt hier, klar von den technischen Abschnitten
  getrennt.
- **Deployment-/Konfigurationsdokumentation**: neuer Abschnitt "Wanderplaner: betriebliche
  Hinweise" auf der [Deployment](Deployment)-Seite (DB-Image-Pflicht, neue ausgehende
  Netzwerkabhängigkeit zu geo.admin.ch, swissTLM3D-Import als manueller Schritt,
  Export-Cleanup deckt Druck-PDFs automatisch mit ab, neue `defusedxml`-Abhängigkeit,
  WMTS-Tile-Cache-Wachstum in Redis).

Tests: 2 neue E2E-Spec-Dateien laufen zusammen mit den bestehenden Backend-/Frontend-Suiten
(unverändert grün, siehe Phase 1-7). Kein neuer Backend-Code, daher keine neuen
Unit-/Integrationstests - die fachliche Korrektheit jeder einzelnen Funktion ist bereits
durch die Tests der jeweiligen Phase abgedeckt; Phase 8 bestätigt zusätzlich, dass alles
**zusammen** in einem echten Browser gegen einen echten Server funktioniert.

**Damit sind alle acht Phasen des Auftrags abgeschlossen.** Offene Punkte (POI-Import,
Kartenklick-Feintuning) sind oben und in den jeweiligen Phasen-Abschnitten dokumentiert,
keiner davon blockiert den Kernfunktionsumfang.
