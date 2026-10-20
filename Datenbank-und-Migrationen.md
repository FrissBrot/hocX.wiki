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
- Prüfen mit dem RLS-Testmodus (siehe [Testprozess](Testprozess#rls-testmodus)).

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
