# Agent Guidelines (helm-charts)

Helm-Chart-Repository, keine Anwendung. Charts liegen unter `charts/<name>/`; veröffentlicht wird über GitHub Pages (`index.yaml` + `<name>-<version>.tgz` im Repo-Root).

## Charts
- `charts/embedded-postgresql`: PostgreSQL für Review-/kurzlebige Umgebungen (pantry).
- `charts/embedded-rabbitmq`: RabbitMQ für Review-/kurzlebige Umgebungen (pantry).

## Prüfen
- `helm lint charts/<name> --strict`
- `helm template my-release charts/<name>`
- Einzelnes Template: `helm template my-release charts/<name> --show-only templates/<file>.yaml`

## Veröffentlichen
Bei jeder Änderung an `charts/<name>/**`:
1. `version` in `charts/<name>/Chart.yaml` erhöhen (SemVer). `appVersion` folgt der Upstream-Version, in Anführungszeichen.
2. `helm package charts/<name>`
3. `helm repo index --url https://newtrition-data.github.io/helm-charts/ --merge index.yaml .`
4. In pantry die Abhängigkeitsversion anheben.

`index.yaml` und `*.tgz` nie von Hand bearbeiten.

## Regeln
- Keine destruktiven Git-Operationen (kein Force-Push, kein Hard-Reset).
- Keine echten Secrets in `values.yaml`; Secret-Werte über `existingSecret` oder `required`.
- Templates deterministisch halten (keine Cluster-Lookups); Defaults in `values.yaml` müssen rendern.
- Selector-Labels und PVC-Namen nicht leichtfertig ändern, das bricht Upgrades.
- Kleine, gut reviewbare Diffs.
