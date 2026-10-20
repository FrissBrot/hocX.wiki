# Sicherheit

## Grundprinzipien

- **Tenant-Scoping**: Jeder schreibende Endpoint muss den Tenant der referenzierten
  Ressource laden und gegen `user.current_tenant_id` prüfen. Das ist das zentrale
  Muster, an dem sich alle neuen Endpoints orientieren müssen.
- **Row-Level-Security als zweites Netz**: Zusätzlich prüft PostgreSQL die
  Mandantentrennung selbst (siehe [Row-Level-Security](#row-level-security)). Sie ersetzt
  das Tenant-Scoping im Code nicht, sondern fängt einen vergessenen Filter ab.
- **Getrennte Isolationsgrenzen**: Die Abgabebox ist über eine eigene, stark
  eingeschränkte Datenbankrolle isoliert (siehe [Architektur](Architektur#abgabebox)),
  nicht nur über Applikationslogik.
- **Zwei unabhängige Login-Systeme**: Kunden-Login und Platform-Admin-Login sind
  vollständig getrennt (eigene Tabellen, eigene Session-Secrets).

Verbindliche Regeln für jede Änderung (auch durch AI-Agents): `SECURITY-RULES.md` im Repository,
Durchsetzung siehe [Beitragen und Qualität](Beitragen-und-Qualitaet#sicherheitsregeln-und-ai-agents).

## Row-Level-Security

Seit Migration `0132_tenant_rls` (Release 1.2.0, Security-Audit SEC-008) sind alle Tabellen mit
`tenant_id` per PostgreSQL-RLS geschützt.

**Ablauf**

- `get_optional_current_user` (`backend/app/core/security.py`) bindet die Request-Session nach
  erfolgreicher Anmeldung an den Mandanten des Kontos (`bind_tenant_scope`,
  `backend/app/core/tenant_scope.py`). Der Collaboration-WebSocket macht dasselbe.
- Ein `after_begin`-Hook setzt bei jeder Transaktion dieser Session
  `set_config('app.tenant_id', …, true)`. Der Wert gilt nur bis zum Ende der Transaktion; eine
  Verbindung im Pool trägt nie den Mandanten einer früheren Anfrage weiter.
- Die Policies (`tenant_isolation`, bei Sonderfällen zusätzlich `tenant_isolation_read`) lassen
  dann nur Zeilen dieses Mandanten zu, für Lesen und Schreiben (`WITH CHECK`).
- Die Policies gelten für die Rollen `hocx_app` und `hocx_photo_worker`. **Ohne gebundenen
  Mandanten gilt für sie keine Einschränkung**: Plattform-Admin, Hintergrundjobs, Worker,
  Anmeldung und öffentliche Links arbeiten bewusst mandantenübergreifend und prüfen selbst.
  Migrationen und Restore laufen als Superuser und umgehen RLS ohnehin.

**Abgabebox** (`0133_abgabebox_rls`): Die öffentlich erreichbare Rolle `hocx_abgabebox` ist
*fail-closed* - ohne Upload-Link sieht sie keine Zeile. Gesetzt wird nicht die Mandanten-ID,
sondern das geheime Link-Token (`app.abgabebox_link`, `abgabebox-backend/app/link_scope.py`,
gebunden in `repository.get_link_by_token`); `hocx_rls_abgabebox_tenant()` leitet den Mandanten
daraus ab. Auch ein übernommener Abgabebox-Dienst erreicht so nur Mandanten, deren gültiges
Token er kennt. Tabellen ohne `tenant_id` (Listeneinträge, Upload-Tabellen, Verknüpfungen) prüfen
für diese Rolle über ihre Elterntabelle. Von `stored_file` liest die Rolle nur noch `id`,
`tenant_id`, `checksum_sha256` und `perceptual_hash` (keine Namen, Pfade, GPS-Daten).

**Untertabellen** (`0134_child_table_rls`): Mandantendaten ohne eigene `tenant_id` (Traktanden,
Blöcke, Texte, Listeneinträge, Buchungen, Bussen, Vorlagen-Elemente, Album-Einträge,
Dokumentversionen …) sind sichtbar und änderbar, wenn ihre Elternzeile es ist - die RLS der
Elterntabelle wirkt mit, bis zur Tabelle mit `tenant_id`. MFA-Faktoren prüfen den Mandanten des
Kontos direkt.

**Ausnahmen in den Policies**

- *Gemeinsame Fotoalben*: Mitglieder eines Albums (Besitzer und angenommene Partner) sehen
  `stored_file`, `gallery_image` und `app_user` der anderen Mitglieder sowie deren Freigaben
  (`photo_album_tenant_share`), ändern aber nur eigene Zeilen. Eingeladene sehen vor dem
  Annehmen nur das Album. Der Album-Besitzer sieht und widerruft auch Partner-Links auf sein
  Album (`share_link`). Die Hilfsfunktionen `hocx_rls_*` sind `SECURITY DEFINER`, damit sich
  die Policies nicht gegenseitig rekursiv auswerten.
- *Systemvorlagen* (`document_template.tenant_id IS NULL`) sind lesbar, aber nicht änderbar.
- *Ohne RLS*: `audit_log`, `system_error_log`, `tenant_charge` (nur Plattform; Schreiben in
  Fehlerpfaden darf nie scheitern) und `tenant_domain` (öffentliche DNS-Daten,
  mandantenübergreifende Eindeutigkeit). Ein Test (`test_every_table_with_tenant_id_has_row_level_security`)
  schlägt fehl, sobald eine neue Tabelle mit `tenant_id` ohne RLS dazukommt.

**Bewusst mandantenübergreifende Prüfungen** im Request laufen in
`with tenant_scope_suspended(db):` und geben nur Ja/Nein oder eine Zahl zurück: Eindeutigkeit der
Login-E-Mail (`UserService.ensure_login_email_available`) und Mitgliederzahl vertrauter Mandanten
(`tenants.py::_lookup_read`). Neue Ausnahmen nur nach diesem Muster und mit Begründung im Code.

**Folgen und Grenzen**

- Ein Zugriff auf eine fremde ID findet die Zeile nicht: viele Routen antworten dann `404`
  statt `403`.
- RLS ist keine Grenze gegen SQL-Injection, die Anwendung darf `app.tenant_id` selbst setzen.
- Neue Tabelle mit `tenant_id`: in `0132_tenant_rls` bzw. einer neuen Migration mit Policy
  versehen (siehe [Datenbank und Migrationen](Datenbank-und-Migrationen#row-level-security)).

## Betriebsmassnahmen

- Rate-Limiting auf Login-Endpoints (Kunde und Admin) via Traefik.
- Postgres nur an `127.0.0.1` gebunden, nicht öffentlich erreichbar.
- Datei-Uploads: Grössenlimit, MIME-Whitelist, Magic-Byte-Prüfung (nicht nur
  Client-Content-Type), Pfad-Traversal-Schutz.
- ClamAV-Scan für Abgabebox-Uploads.
- CI: Dependency-Audit (`pip-audit` für alle Python-Dienste, `npm audit` ab HIGH für beide
  Frontends), Secret-Scan (`gitleaks`) und auf Pull-Requests die Semgrep-Regel
  `.semgrep/tenant-scope.yml` (neue `public_id`-Lookups ohne `tenant_id=`) als harte Gates.
- Images: Die Release-Promotion scannt alle Images mit Trivy und bricht bei kritischen,
  behebbaren Schwachstellen ab (Notfall-Option `allow_critical_vulnerabilities`);
  `image-scan.yml` prüft die `latest`-Images wöchentlich und meldet fällige Neubauten.
- Domain-Bridge: Das Einmal-Token steht im URL-Fragment (`/auth/bridge#token=…`), nicht in der
  Query, und wird nur im Request-Body an das Backend geschickt - es landet in keinem Access-Log
  und keinem Referer.
- Mandanten-Exporte verlassen den Server nur verschlüsselt (Server-Schlüssel oder Passwort,
  siehe [Mandanten Export/Import](Mandanten-Export-und-Import#verschlüsselung)).
- Lokales S3 (Garage): RPC und Admin-API lauschen nur auf `127.0.0.1` im Garage-Container;
  `storage-init` teilt sich dessen Netz-Namespace. Backend und Worker erreichen nur die S3-API.
- Security-Header (CSP, HSTS, X-Frame-Options, nosniff) in beiden Next.js-Anwendungen.
- Anwendungsseitiges Audit-Log (`audit_log`-Tabelle, `AuditService`): protokolliert Login,
  Protokoll-Status-Wechsel, User-Rollenänderungen, Finanz-Transaktionen, Bussen,
  Todo-Statuswechsel/-Löschungen, Exporte und die wichtigsten Admin-Panel-Aktionen. Noch
  nicht vollständig, siehe [Bekannte offene Punkte](Bekannte-offene-Punkte).

## Audit-Historie

Am 2026-07-26 wurde ein vollständiger Sicherheitsaudit durchgeführt (Backend, Frontend,
Abgabebox, Admin-Panel, Infra, CI, DB). Alle kritischen Funde (Cross-Tenant-IDOR,
Account-Takeover via Teilnehmer-Merge, OIDC-Lücken, offener Postgres-Port, Stored XSS
via Content-Type-Confusion, fehlendes Rate-Limit auf Admin-Login) wurden am selben Tag
gefixt. Die verbleibenden mittleren/niedrigen Funde wurden im Anschluss ebenfalls
abgearbeitet.

Details zu offenen, bewusst zurückgestellten Punkten siehe
[Bekannte offene Punkte](Bekannte-offene-Punkte).
