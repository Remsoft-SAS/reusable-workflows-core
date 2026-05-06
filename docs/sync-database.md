# 🗄️ Database Sync Workflow (Drizzle)

Este workflow automatiza la sincronización de esquemas de base de datos utilizando **Drizzle ORM**. Está diseñado para trabajar de forma independiente o como parte de un proceso de lanzamiento unificado.

## 📋 Características
- Soporte para **pnpm**, **yarn** y **npm**.
- Sincronización automática basada en el comando `db:push` o `db:migrate`.
- Integración con **GitHub Environments** para aislamiento de base de datos.
- Autenticación segura mediante **GitHub Apps** para el checkout de código.

## 🛠️ Configuración de Secretos

Este workflow utiliza el método `secrets: inherit`. Debes configurar el siguiente secreto en tu repositorio o entorno:

| Secreto | Descripción |
|---|---|
| **`DATABASE_URL`** | URL de conexión completa (ej: `postgresql://user:pass@host:port/db`). |

## 🌐 Uso de Entornos (Recomendado)

Para una arquitectura profesional, crea los entornos `develop` y `production` en tu repositorio y define un secreto `DATABASE_URL` diferente para cada uno.

## 🚀 Ejemplo de Uso

### Uso Independiente
Ideal para repositorios que solo gestionan la base de datos.

```yaml
jobs:
  sync:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/sync-database.yml@main
    with:
      command: "pnpm db:push"
    secrets: inherit
```

### Uso en el flujo de Release (Unificado)
Ideal para librerías como `data-core` donde el código y el esquema van de la mano.

```yaml
jobs:
  # Detectar si hay cambios en la carpeta drizzle/
  changes:
    runs-on: ubuntu-latest
    outputs:
      drizzle: ${{ steps.filter.outputs.drizzle }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            drizzle:
              - 'drizzle/**'

  # Solo ejecutar si el filtro detectó cambios
  sync:
    needs: [changes]
    if: needs.changes.outputs.drizzle == 'true'
    environment: ${{ github.ref_name == 'main' && 'production' || 'develop' }}
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/sync-database.yml@main
    secrets: inherit
```

## ⚙️ Inputs Disponibles

| Input | Descripción | Defecto |
|---|---|---|
| `node_version` | Versión de Node.js a utilizar. | `22` |
| `command` | Comando exacto a ejecutar para la sincronización. | `pnpm db:push` |
