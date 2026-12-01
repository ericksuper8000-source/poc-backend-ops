# poc-backend-ops

Valores de despliegue del backend para el chart central `poc-central/charts/micro`. Este repo no contiene código ni imágenes: solo la configuración que ArgoCD usa para desplegar el backend en el namespace `poc`.

## Estructura

```text
cr/uat/1/
|-- params.yaml   # nombre de la Application, proyecto, namespace, server y opsRepo
`-- values.yaml   # imagen, appVersion, réplicas, probes, recursos, PDB y externalSecrets
```

## Cómo se comunica con los demás repos

```text
poc-backend (código + CI)
   |
   | tag cr-uat1-* -> build + Trivy + push a ghcr.io
   `-- actualiza image + appVersion en este repo
                              |
                              v
ArgoCD ApplicationSet (poc-central/appsets/appset.yaml)
   |-- generador git lee cr/uat/1/params.yaml de este repo
   |-- crea la Application poc-backend-uat1
   |-- source 1: chart de poc-central
   `-- source 2 ($ops): values.yaml de este repo
                              |
                              v
Deployment/Service poc-backend en namespace poc
   |
   |-- PostgreSQL Service postgres:5432 usando poc-db (ESO/Vault)
   `-- frontend nginx -> /api/ -> backend
```

- El `ApplicationSet` lee `params.yaml`; por eso este repo debe mantener `name`, `project`, `server`, `namespace` y `opsRepo`.
- ArgoCD combina el chart de `poc-central` con `values.yaml` de este repo; el chart no guarda valores de backend.
- El CI de `poc-backend` actualiza **solo** `image` (por digest) y `appVersion`; no cambia réplicas ni configuración manual.
- El backend usa el Secret `poc-db` generado por ESO desde Vault; aquí solo se referencian nombres de claves, nunca valores.
- El frontend se comunica con el backend por el Service `poc-backend`; no conoce este repo.

## Values principales

| Clave | Uso |
| --- | --- |
| `image` | Imagen por digest `@sha256:...` |
| `appVersion` | Versión legible mostrada por `/api/info` |
| `replicaCount` | 3 réplicas |
| `service.port` | 80 |
| `env` | `PGHOST=postgres`, `PGUSER`, `PGPASSWORD`, `PGDATABASE` desde `poc-db`, `PARTICIPANTE` |
| `probes` | `/health/live` y `/health/ready` |
| `pdb` | `minAvailable: 2` |
| `externalSecrets` | Activa `ExternalSecret/poc-db` contra `SecretStore/vault-poc` |

## Release 3

Al cierre de la PoC:

- Commit `70219c7` (`deploy cr-uat1-3 uat1-4-2d140cfd`).
- `appVersion: uat1-4-2d140cfd`.
- Imagen `ghcr.io/ericksuper8000-source/poc-backend@sha256:023c84c...`.

El número `4` es el run de GitHub Actions; el tag de release es `cr-uat1-3`.

## Uso local

Desde `poc-central`:

```bash
helm template poc-backend-uat1 charts/micro -n poc \
  -f ../poc-backend-ops/cr/uat/1/values.yaml
```

`yq` normaliza las líneas en blanco del `values.yaml`; el commit automático cambia `image`, `appVersion` y el espaciado, no la configuración funcional.

## Seguridad

- No hay secretos en este repo; solo nombres de claves y referencias a `poc-db`.
- La deploy key `OPS_DEPLOY_KEY` del CI solo puede escribir en este repositorio.
- El backend corre con Pod Security `restricted`; los values declaran el `securityContext` del chart.

## Repos relacionados

- [`poc-central`](https://github.com/ericksuper8000-source/poc-central): chart y ApplicationSet.
- [`poc-backend`](https://github.com/ericksuper8000-source/poc-backend): código y CI.
- [`poc-frontend`](https://github.com/ericksuper8000-source/poc-frontend): UI.
- [`poc-frontend-ops`](https://github.com/ericksuper8000-source/poc-frontend-ops): values del frontend.
