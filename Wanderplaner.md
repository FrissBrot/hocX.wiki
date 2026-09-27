# Wanderplaner

Mandantenfähiger Bereich zur Planung von Wanderungen (Schweiz/Liechtenstein) mit
serverseitigem Routing, automatischer Marschzeitberechnung und mehrseitigem
Kartendruck. Feature-Flag `wanderplaner` (siehe [Architektur](Architektur) → Feature-Gating).
Branch `feature/wanderplaner`, Datenmodell ab Migration `0097`.

Diese Seite hält die in Phase 0 getroffenen Architekturentscheidungen fest, bevor die
Implementierung began. Für den Stand der Umsetzung siehe
[Bekannte offene Punkte](Bekannte-offene-Punkte).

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

- `postgres:16` → `postgis/postgis:16-3.x` in allen Compose-Dateien (dev/e2e/release).
- Routen-Geometrie wird als echter PostGIS-`geometry`-Typ gespeichert, nicht als
  WKT/GeoJSON-Text.
- Das Wegenetz (swissTLM3D-Wanderwege + sonstige begehbare Wege) wird per Import-Skript
  in `routing_ways`/`routing_ways_vertices_pgr`-Tabellen geladen; Reimport bei
  swissTLM3D-Jahresupdate ist ein periodischer, mandantenübergreifender Wartungsjob
  (kein Tenant-Bezug – Basisdaten).
- Eine berechnete Route wird inklusive der verwendeten Routingparameter und der
  Wegenetz-Version gespeichert, damit ein späteres Datenupdate bestehende Touren nicht
  rückwirkend verändert (siehe Auftrag: „Route und Routingparameter müssen gespeichert
  werden").
- Rechenintensive Berechnungen (Routing, Höhenprofil, Kartendruck) laufen in einem
  eigenen `wanderplaner-worker`-Service nach dem Vorbild `photo-analysis-worker`
  (eigene minimal-privilegierte DB-Rolle, Job-Tabelle mit Status-Polling), nicht
  synchron im Request-Handler des Hauptbackends.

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
WMTS-Rasterkacheln serverseitig zu einem Bild pro Kartenblatt kompositieren, eigene
Overlays (Route, Marker, Massstabsleiste, Nordpfeil, Blattnummer, Attribution) darauf
zeichnen, und über eine neue LaTeX-Vorlage in die bestehende PDF-Pipeline
(`export_service.py`, `xelatex`/`pdflatex`) einspeisen. Kein neues PDF-Framework.

## Sicherheitsrelevante Informationen

Automatisch erkannte sicherheitsrelevante Punkte (Ausstiege, Wasserstellen, kritische
Wegpunkte, Alternativrouten) erhalten einen Verifizierungsstatus
(`AUTO_DETECTED` / `NEEDS_VERIFICATION` / `VERIFIED` / `REJECTED`) und werden im
Frontend nie als geprüfte Tatsache dargestellt. Details siehe Auftrag Abschnitt 10–11.

## Offene Punkte

- Exakte swissTLM3D-Objektklassen/Layer-IDs für Hütten, Parkplätze, Wasserstellen,
  ÖV-Haltestellen noch nicht bis auf Layer-ID-Ebene verifiziert.

## Stand Phase 1

Umgesetzt: PostGIS-Extension, `hiking_tour`/`hiking_tour_waypoint` (Migration 0097),
Feature-Flag `wanderplaner` (Opt-in, kein Backfill), Tour-CRUD inkl. Start/Ziel/Via-Punkten
über `/api/hiking-tours` (Backend-Tests: `test_hiking_tour_service.py`,
`test_feature_gating.py`), Basis-UI unter `/wanderplaner` (Liste + Detail, DataTable/Modal,
Koordinaten vorerst als Zahlenfelder statt Karte) mit Playwright-E2E-Test
(`e2e/wanderplaner.spec.ts`). Kein Routing, keine Karte, keine Marschzeit/Analyse/Druck -
das sind Phase 2 (Karte + Routing), 3 (Höhenprofil + Marschzeit) und 6 (Print).
