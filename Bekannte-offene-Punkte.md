# Bekannte offene Punkte

## Noch offen

- **Keine zentral ausgewertete Coverage-Metrik:** Die Suite ist inzwischen umfangreich
  (Stand 2026-08-27: 56 Backend-Testdateien, 9 Abgabebox-Backend-Testdateien, 5
  Vitest-Dateien und 9 Playwright-Szenarien), aber CI publiziert noch keinen
  Coverage-Bericht und erzwingt keinen Schwellenwert. Aussagekräftige Fach- und
  Sicherheitsfälle sind wichtiger als eine blosse Prozentzahl; trotzdem fehlt damit ein
  systematischer Hinweis auf unbeabsichtigt ungetestete Bereiche.
- **Audit-Log-Coverage muss bei neuen Mutationen aktiv geprüft werden:** Viele kritische
  Aktionen sind erfasst, es gibt aber noch kein automatisches Inventar, das alle
  schreibenden Endpunkte gegen erwartete Audit-Events abgleicht. Die API-Review-Checkliste
  behandelt dies deshalb als Pflichtpunkt.
- **Kein nachgewiesenes Offsite-Backup:** Lokale Dumps liegen standardmässig auf demselben
  Host wie die Datenbank. `backup_db.sh` unterstützt rclone, ein Remote muss aber
  organisatorisch ausgewählt, eingerichtet und durch regelmässige Restore-Tests geprüft
  werden.
- **Observability ist überwiegend host- und logbasiert:** Healthchecks, Error-Logs und
  `pg_stat_statements` existieren, aber zentrale Metriken, Alarmierung und eine definierte
  On-Call-/Eskalationskette sind noch nicht vollständig dokumentiert bzw. umgesetzt.
- **`focused-element-editor.tsx`** ist weiterhin eine sehr grosse Frontend-Datei und ein
  Kandidat für eine weitere fachliche Aufteilung, wenn sie weiter wächst.
- **Doppelte Dokumentationssysteme:** Das Wiki ist nun die führende technische Quelle;
  `docs-site/docs/technik/` existiert jedoch weiterhin und wird nicht automatisch
  synchronisiert. Die Übergangsregeln stehen unter
  [Dokumentationspflege](Dokumentationspflege).

## Erledigt

- **Pagination auf List-Endpoints** (2026-07-29): Alle Haupt-Listen (Protokolle, Todos,
  Termine, Finanz-Transaktionen, Bussen, Teilnehmer) laden serverseitig per `skip`/`limit`
  und im Frontend automatisch beim Scrollen nach (`useInfiniteScroll`-Hook,
  IntersectionObserver). Dabei einen Bug gefixt: der laufende Kontosaldo wurde clientseitig
  aus Floats aufsummiert, was mit Pagination sofort falsche Werte gezeigt hätte — jetzt
  server-seitig per SQL-Window-Function über die volle Kontohistorie berechnet.
- **ProtocolEditor aufgeteilt** (2026-07-29): von 6214 auf 1124 Zeilen, aufgeteilt in
  `protocol-editor-shared.tsx`, `matrix-embedded-block-editor.tsx`,
  `chart-block-renderer.tsx`, `focused-element-editor.tsx` und `session-todos-section.tsx`
  (alle unter `frontend/components/protocol/`). Reine Verschiebung ohne Logikänderung.
  `AppShell` (555 Zeilen) wurde bewusst nicht angefasst, war schon klein genug.
- ~~Keine automatisierten Tests~~ — Backend, Abgabebox, beide Frontends, Migrationen,
  Deploy-Skripte und zentrale Browserflüsse laufen in CI. Siehe [Testprozess](Testprozess).
- ~~Async PDF-Export~~ — bei Überprüfung stellte sich heraus, dass der Export bereits
  `asyncio.create_subprocess_exec` nutzt und den Worker-Prozess nicht blockiert.
- ~~Finanzbeträge als `float` statt `Decimal`~~ — bei Überprüfung stellte sich heraus, dass
  die DB-Spalten bereits `Numeric(15,2)` sind und Pydantic intern mit `Decimal` rechnet; nur
  die JSON-Serialisierung rundet zu `float` (Branchenstandard für die Übertragung, kein
  Datenintegritätsproblem).
- ~~N+1-Query in `FinanceRepository.list_accounts`~~ — bei Überprüfung stellte sich heraus,
  dass bereits eine Subquery-Aggregation in einer einzigen Query verwendet wird.
- ~~Protokoll-Todo-Query mit vielen JOINs~~ — per `EXPLAIN ANALYZE` gegen die Produktivdaten
  geprüft: alle Join-Spalten sind sauber indiziert, Ausführungszeit unter 2ms, kein N+1.
  Bei der aktuellen und absehbaren Datenmenge kein Performanceproblem.

> **Pflegehinweis:** Wenn ein Punkt hier umgesetzt wird, bitte diese Seite entsprechend
> aktualisieren.
