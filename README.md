# helm-charts

Helm-Repository für kleine, eigene Charts von newtrition-data. Veröffentlicht über GitHub Pages unter `https://newtrition-data.github.io/helm-charts`.

## Charts

| Chart | Zweck | Genutzt von |
| --- | --- | --- |
| `embedded-postgresql` | Leichtgewichtiges PostgreSQL für Review- und kurzlebige Umgebungen | pantry |
| `embedded-rabbitmq` | Leichtgewichtiges RabbitMQ für Review- und kurzlebige Umgebungen | pantry |

## Nutzung

```sh
helm repo add newtrition-data https://newtrition-data.github.io/helm-charts
```

Als Abhängigkeit in einem `Chart.yaml`:

```yaml
dependencies:
  - name: embedded-postgresql
    version: 0.1.0
    repository: https://newtrition-data.github.io/helm-charts
```

## Veröffentlichen

Nach jeder Änderung an `charts/<name>/**` die `version` in `Chart.yaml` erhöhen, dann paketieren und den Index neu erzeugen:

```sh
helm lint charts/<name>
helm package charts/<name>
helm repo index --url https://newtrition-data.github.io/helm-charts/ --merge index.yaml .
```

`*.tgz` und `index.yaml` werden generiert und nicht von Hand bearbeitet.

## Renovate

Renovate aktualisiert die Images in `charts/*/values.yaml` und erhöht dabei die Chart-Version (`bumpVersion: patch`). Paketieren und Index bleiben Handarbeit, danach die Version im nutzenden Chart (pantry) anheben.
