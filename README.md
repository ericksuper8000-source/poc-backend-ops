# poc-backend-ops

Valores de despliegue del backend para el chart central `poc-central/charts/micro`.

## Estructura

```text
cr/uat/1/
├── params.yaml   # nombre de la Application, namespace, AppProject y cluster
└── values.yaml   # imagen, réplicas, probes, recursos y variables
```

## Uso

Desde el repo `poc-central`:

```bash
helm template poc-backend-uat1 charts/micro -n poc \
  -f ../poc-backend-ops/cr/uat/1/values.yaml
```

El pipeline del Objetivo 9 solo cambia la línea `image` de `values.yaml`.
