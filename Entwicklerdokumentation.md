# Entwicklerdokumentation

Dieser Bereich richtet sich an alle, die hocX betreiben, weiterentwickeln oder technisch
verstehen möchten.

## Grundlagen

| Thema | Inhalt |
|---|---|
| [Architektur](Architektur) | Stack, Services, Multi-Tenancy und Snapshot-Prinzip |
| [Big Picture](Big-Picture) | Container, Datenflüsse, Domains und Zugriffsgrenzen |
| [Platform-Admin-Panel](Platform-Admin-Panel) | Mandantenübergreifende Betreiberoberfläche |
| [Mandanten-Export und -Import](Mandanten-Export-und-Import) | Portabler Transfer von Vereinsdaten |

## Betrieb und Qualität

| Thema | Inhalt |
|---|---|
| [Testprozess](Testprozess) | Backend, Frontend, E2E, CI und Release-Verifikation |
| [Deployment-Runbook](Deployment) | Candidate-Build, Test, Promotion, Produktion, Rollback, Provisionierung und Backups |
| [Sicherheit](Sicherheit) | Sicherheitsmodell, Schutzmassnahmen und Audit-Historie |
| [Bekannte offene Punkte](Bekannte-offene-Punkte) | Technische Schulden und bereits erledigte Punkte |

## Quellcode-Struktur

```text
frontend/              Hauptanwendung und Platform-Admin-UI
backend/               API, Geschäftslogik und Alembic-Migrationen
abgabebox-frontend/    öffentliche Upload-Oberfläche
abgabebox-backend/     eingeschränkte API der Abgabebox
docs-site/             bisherige MkDocs-Dokumentation
infra/traefik/         Traefik-Konfiguration
scripts/               Entwicklung, Deployment, Backups und Verifikation
storage/               lokale Uploads, Exporte und Dokumentvorlagen
```

Für den lokalen Einstieg und die vollständigen Befehle siehe die
[README im Hauptrepository](https://github.com/FrissBrot/hocX/blob/main/README.md).
