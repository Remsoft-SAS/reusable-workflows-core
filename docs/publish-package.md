# 📦 Publish Package (Node.js & Python)

Este workflow unificado permite publicar paquetes tanto en **GitHub Packages** como en **PyPI**, estandarizando el proceso de lanzamiento para diferentes lenguajes.

## 📋 Características
- **Multi-Lenguaje**: Soporta `nodejs` y `python`.
- **Auto-Versioning**: 
  - **Node.js**: Usa el `run_number` o un timestamp para versiones beta en `develop`.
  - **Python**: Genera versiones `.devTIMESTAMP` automáticamente en `develop`.
- **Múltiples Registros**:
  - **Node.js**: Publica en GitHub Packages.
  - **Python**: Publica en PyPI (si se provee el token) o en GitHub Packages.

## 🛠️ Configuración de Secretos

Utiliza `secrets: inherit`. Asegúrate de tener los siguientes secretos según el lenguaje:

| Secreto | Lenguaje | Descripción |
|---|---|---|
| **`NPM_SECRET`** | Node.js | Token de publicación (PAT) para GitHub Packages. |
| **`PYPI_TOKEN`** | Python | Token de API de PyPI (opcional). |
| **`BOT_APP_ID`** | Ambos | ID de la GitHub App para el checkout. |
| **`BOT_PRIVATE_KEY`** | Ambos | Key de la GitHub App para el checkout. |

## 🚀 Ejemplos de Uso

### Proyecto Node.js (Librería)
```yaml
jobs:
  publish:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/publish-package.yml@main
    with:
      language: "nodejs"
      package_name: "@remsoft-sas/my-lib"
    secrets: inherit
```

### Proyecto Python (Package)
```yaml
jobs:
  publish:
    uses: Remsoft-SAS/reusable-workflows-core/.github/workflows/publish-package.yml@main
    with:
      language: "python"
      package_name: "rempays-utils"
      python_version: "3.10"
    secrets: inherit
```

## ⚙️ Inputs Disponibles

| Input | Descripción | Defecto |
|---|---|---|
| `language` | `nodejs` o `python`. | `nodejs` |
| `package_name` | Nombre del paquete. | (Requerido) |
| `node_version` | Versión de Node.js. | `22` |
| `python_version` | Versión de Python. | `3.11` |
| `tag` | Tag de NPM (solo nodejs). | `latest` |
