# Datenbank und Migrationen

## Verbindungen und Rollen

- `DATABASE_URL` ist die privilegierte Verbindung für Alembic.
- `APP_DATABASE_URL` ist die eingeschränkte Laufzeitverbindung des Haupt-Backends.
- `ABGABEBOX_DATABASE_URL` verwendet die stark eingeschränkte Rolle `hocx_abgabebox`.

Migrationen dürfen Berechtigungen der Laufzeitrollen nicht versehentlich erweitern.

## Neue Migration erstellen

Im laufenden Entwicklungs-Stack:

```bash
docker compose -p hocx-dev exec backend \
  alembic revision --autogenerate -m "kurze_beschreibung"
```

Die generierte Datei unter `backend/alembic/versions/` muss immer manuell geprüft werden.
Autogenerate erkennt keine fachlichen Backfills, sicheren Rollout-Reihenfolgen oder
gewünschten Rollenrechte.

## Migration prüfen

```bash
docker compose -p hocx-dev exec backend alembic current
docker compose -p hocx-dev exec backend alembic heads
docker compose -p hocx-dev exec backend alembic upgrade head
./scripts/test.sh backend
bash scripts/tests/test_release_config.sh
```

Die CI führt `alembic upgrade head` zusätzlich gegen eine vollständig frische
PostgreSQL-16-Datenbank aus.

## Regeln

1. Jede Schemaänderung erhält eine Alembic-Migration.
2. Runtime-Code darf Tabellen oder Spalten nicht beim Start erzeugen.
3. Constraints und Indizes werden explizit benannt.
4. Fremdschlüssel und häufige Tenant-/Sortierabfragen erhalten passende Indizes.
5. Neue mandantenbezogene Tabellen tragen `tenant_id` oder besitzen eine eindeutig
   tenant-gescopte Beziehung. Tabellen mit `tenant_id` bekommen im selben Change eine
   RLS-Policy (siehe [Row-Level-Security](#row-level-security)).
6. Datenmigrationen sind deterministisch und wiederholbar zu prüfen.
7. Grosse Backfills werden in Batches oder kontrollierten Schritten ausgeführt.
8. Rollen/GRANTs der Hauptanwendung und Abgabebox werden mitgetestet.

## Row-Level-Security

Die Laufzeitrolle `hocx_app` ist nicht Eigentümerin der Tabellen, deshalb greifen die
RLS-Policies aus `0132_tenant_rls` (Ablauf und Ausnahmen: [Sicherheit](Sicherheit#row-level-security)).
Für eine neue Tabelle mit `tenant_id`:

```sql
CREATE POLICY tenant_isolation ON public.<tabelle> FOR ALL
  USING ((SELECT public.hocx_rls_tenant()) IS NULL OR tenant_id = (SELECT public.hocx_rls_tenant()))
  WITH CHECK ((SELECT public.hocx_rls_tenant()) IS NULL OR tenant_id = (SELECT public.hocx_rls_tenant()));
ALTER TABLE public.<tabelle> ENABLE ROW LEVEL SECURITY;
```

- `hocx_rls_tenant()` in `(SELECT …)` einschliessen: PostgreSQL wertet es dann einmal je
  Abfrage aus (InitPlan) statt je Zeile. Arrays aus Hilfsfunktionen mit
  `= ANY ((SELECT f())::typ[])` vergleichen.
- Policies, die andere RLS-Tabellen lesen, über `SECURITY DEFINER`-Funktionen
  (`SET search_path = public, pg_temp`) - sonst droht Rekursion.
- `tenant_id` ist Pflicht (`NOT NULL`). Daten, die nur über eine Beziehung zum Mandanten
  gehören, bekommen die Spalte trotzdem, gefüllt per Trigger. Beispiel: `protocol_todo` - seit
  `0131_todo_tenant_id` trägt jedes Todo `tenant_id`; bei Todos mit Protokollblock setzt
  `trg_protocol_todo_tenant_from_block` den Wert aus dem Protokoll und lehnt Widersprüche ab.
- Untertabelle ohne eigene `tenant_id`: Policy über die Elterntabelle, Vorlage
  `0134_child_table_rls.py` (`… OR EXISTS (SELECT 1 FROM public.<eltern> p WHERE p.id = <tabelle>.<spalte>)`),
  und die Tabelle in deren Liste aufnehmen - `tests/test_tenant_rls.py` prüft sie.
- Prüfen mit dem RLS-Testmodus (siehe [Testprozess](Testprozess#rls-testmodus)).

## Performance-Regeln

- **Keine Abfrage je Listeneintrag (N+1).** Fremdschlüssel in Antworten über den Session-Cache
  auflösen und vor dem Umwandeln einer Liste vorladen: `Model.prime_public_ids(db, rows)`
  (`PublicIdModel`) bzw. `public_id_service.prime_public_ids(db, Model, ids)`; fachliche Zusatzdaten
  gesammelt laden (Beispiel `photo_album_share_service.list_shares_for_albums`).
  `tests/test_list_query_counts.py` schlägt fehl, wenn eine Liste mit der Zahl der Einträge mehr
  Abfragen macht - neue Listen-Endpunkte dort aufnehmen.
- **Fremdschlüssel bekommen einen Index**, wenn die Elternzeile gelöscht werden kann (`ON DELETE
  SET NULL/CASCADE`) oder nach ihm gesucht wird; bei meist leeren Spalten als Teilindex
  (`WHERE spalte IS NOT NULL`, Beispiele in `0135_db_performance.py`).
- **Timeouts der Laufzeitrollen** (`0135`): `hocx_app` 30 s je Abfrage und 30 min Leerlauf in einer
  Transaktion, Abgabebox 30 s/15 min, Fotoworker 60 s/15 min. Ein Full-Restore setzt dieselben
  Werte (`restore_core.APP_ROLE_SETTINGS`). Langlaufende Arbeit committet zwischendurch statt eine
  Transaktion offen zu halten.
- Langsame Abfragen in Produktion: `pg_stat_statements` (in `docker-compose.release.yml` aktiv).

## Rückwärtskompatible Schemaänderungen

Riskante Änderungen werden über zwei Releases verteilt:

1. neue Spalte/Tabelle ergänzen und Code kompatibel mit alt und neu ausrollen;
2. Daten backfillen und verifizieren;
3. Leser auf das neue Schema umstellen;
4. erst in einem späteren Release alte Spalten/Constraints entfernen.

Ein Code-Rollback kann eine destruktive Migration nicht rückgängig machen. Vor jedem
Deployment wird deshalb ein Datenbankbackup erstellt; Restore steht im
[Deployment-Runbook](Deployment#5-rollback).

## Datenmodell-Konventionen

- interne Primärschlüssel bleiben intern;
- APIs verwenden `public_id`;
- Geldwerte verwenden `Numeric`/`Decimal`, nicht Float-Persistenz;
- Zeitpunkte werden eindeutig und timezone-bewusst behandelt;
- Unique-Constraints sichern fachliche Eindeutigkeit auch bei Nebenläufigkeit;
- konkurrierende Buchungs-/Quota-Abläufe verwenden Locks oder atomare SQL-Operationen.

## Migration testen

Mindestens prüfen:

- Upgrade von der vorherigen Revision;
- Upgrade einer leeren Datenbank bis `head`;
- vorhandene Daten nach einem Backfill;
- Constraints und Indizes;
- Laufzeitzugriff mit `hocx_app`, bei mandantenbezogenen Tabellen auch unter RLS;
- erlaubte und verbotene Aktionen mit `hocx_abgabebox`;
- Anwendungstest für das geänderte Verhalten.

Produktive Migrationen werden nicht nachträglich verändert. Korrekturen erfolgen in
einer neuen Revision.
