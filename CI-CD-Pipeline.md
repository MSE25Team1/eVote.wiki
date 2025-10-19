# CI/CD Pipeline – Team-Handout

## Einführung in CI/CD

### Was ist CI/CD – in 2 Sätzen

* Continuous Integration (CI): Jede Codeänderung wird automatisch geprüft – Build, Tests, Qualitätssicherung.
* Continuous Deployment (CD): Änderungen, die Tests bestehen, werden automatisch (oder halbautomatisch) auf einen Zielserver oder Cloud-Dienst ausgeliefert.

### CI und CD – Grundlagen

* CI (Continuous Integration): Codeänderungen werden regelmäßig (mehrmals täglich) in das zentrale Repository integriert und automatisch getestet.
* CD (Continuous Deployment/Delivery): Der geprüfte Code wird automatisch auf Test- oder Produktionsserver bereitgestellt.

### Vorteile für eVote

* Schnellere Entwicklung: Änderungen werden sofort geprüft und integriert.
* Weniger Integrationsprobleme: Konflikte im Code werden früh erkannt.
* Stabile Releases: Durch automatisierte Tests und Builds wird die Qualität jedes Updates gesichert.
* Transparenz im Team: Jeder sieht den aktuellen Stand und Build-Status.

### Automatische Tests & Builds

* Automatische Builds: Prüfen, ob der Code kompiliert und das Projekt lauffähig ist.
* Unit- und Integrationstests: Entdecken Logikfehler und unerwartetes Verhalten direkt nach dem Commit.
* Früherkennung von Fehlern: Probleme werden identifiziert, bevor sie in die Live-Version gelangen.
* Zeitersparnis: Weniger manuelle Prüfungen, mehr Fokus auf neue Features.

## Einrichtung der CI/CD-Pipeline

Für das Einrichten der CI/CD-Pipeline gibt es zwei Möglichkeiten:

* Manuell: Erstellung einer `.yml-Datei` mit definierten Schritten und Parametern.
* Automatisch: Nutzung von GitHub-Vorlagen (Presets) für Standart-Workflows.

Diese vordefinierten Workflow-Vorlagen können direkt genutzt oder angepasst werden. Basierend auf dem Code im Repository schlägt GitHub passende Presets vor (z.B. für Node.js Projekte). Diese Vorlagen erleichtern den Einstieg und decken verschiedene Bereiche ab.
Beispielsweise:

* CI bzw. Erstellen und Testen von Pull Requests
* Bereitstellung von Releases
* Automatisierungen (Labeln neuer Issues)
* Code-Überprüfungen
* CD bzw. Page-Deployment (GitHub Pages)

Workflows werden in YAML-Datein im Ordner `.github/workflows` definiert. Sie können automatisch durch Ereignisse, manuell oder zeitgesteuert ausgelöst werden. GitHub Actions dient dabei als Plattform für CI/CD, um Build-, Test- und Deployment-Prozesse zu automatisieren.

Für mehr Informationen kann die [GitHub-Dokumentation](https://docs.github.com/de/actions/get-started/quickstart) verwendet werden.

## CI / Testing

## CD / Deployment-Konzepte

Continuous Delivery ist für eVote eine Voraussetzung für Betriebssicherheit und Vertrauen in gerechte Wahlprozesse. Automatisierte Prüfungen, reproduzierbare Artefakte und schnelle, kontrollierte Rollbacks reduzieren das Risiko fehlerhafter Releases und machen den Ablauf nachvollziehbar. Skalierbarkeit für Traffic‑Spitzen ist ein weiterer zentraler Bedarf im Hinblick auf Wahlperioden.

1. Abgeleitete Anforderungen
    1. Test‑Gates: Unit, Integration und automatisierte Akzeptanztests vor Merge/Promote.
    2. Environments: Stufenmodell \- `dev` → `staging` → `production` mit konfigurationsgetrennter Verwaltung.
    3. Deploy‑Strategien: Rolling, blue‑green oder canary-Strategien je nach Verfügbarkeits‑ und Risikoanforderung; Healthchecks und automatischer Rollback im Fehlerfall könnten Katastrophen vermeiden.
    4. Artefakte & Registry: Unveränderliche Artefakte (JAR, Container Images) in einer Registry ablegen, um Reproduzierbarkeit der Softwareversionen sicherzustellen.
    5. Datenbank‑Migrationen: Migrationen versioniert und kontrolliert ausführen als pre‑deploy Hook oder separater Job.
    6. Secrets & Identity: Keine Secrets im Repo; zentrale Secret‑Stores und kurzlebige Credentials nutzen; Identity, Rechete/und Rollenkonzepte über Keycloak/BundID o. ähnliches.
    7. Observability & Audit: Logs, Metriken, Traces und Release‑Audit für jede Deploy‑Aktion.

2. Kompakte Pipeline‑Abfolge
    1. PR → CI: `mvn package` + Tests; nur grüne Builds werden gemerged.
    2. Merge → Artefakt: Build → sign/tag → Push in Registry.
    3. CD → Staging: Automatischer Deploy in `staging` + Smoke/Integrationstests.
    4. Promote → Production: Manuell oder automatisiert, optional Canary/Blue‑Green mit Monitoring und automatischem Rollback bei Fehlern.

3. Entscheidungskriterien
    - Verfügbarkeit und unmittelbare Rückrollfähigkeit wichtig → Blue‑Green oder Canary.
    - Häufige, kleine Änderungen bei hohem Testgrad → Rolling‑Updates.
    - DB‑Schemata mit Migrationsbedarf → vorhersehbare Release‑Fenster und Backout‑Plan.

### Beispielhafte CI/CD-Pipeline

```mermaid
flowchart TB
  A[Developer: Push / PR] --> B[CI: mvn package + Tests]
  B --> C{Tests OK?}
  C -- Nein --> D[Fehler melden]
  C -- Ja --> E[Build Artefakt / Docker Image]
  E --> F[Push zu Registry]
  F --> G[CD: Deploy nach Staging]
  G --> H[Smoke Tests / Healthchecks]
  H --> I{OK?}
  I -- Nein --> J[Rollback]
  I -- Ja --> K[Promote zu Production]
```


## Branching und Pull Requests in Verbindung mit CI/CD
Grundlegend Umsetzung mit:
- **main-Branch** für stabilen Projektstand
- **feature-Branches** für neue Funktionen

Änderungen werden über Pull Requests in main nach einem 4-Augen-Prinzip gemergt.

CI/CD-Integration erfolgt mit **GitHub Actions** und GitHub Actions führt bei jedem Push in einem Branch automatisch die Pipeline aus.
Erst wenn alle Checks erfolgreich sind, kann der Pull Request gemergt werden.
Zusätzlich wird beim Merge in main automatisch eine (Test-)Website erzeugt und über **GitHub Pages** veröffentlicht.
Der Status der Pipeline und der Tests ist unter Actions des Repositories sichtbar.
