# Tutorial: workflows agénticos en GitHub

Este tutorial resume el flujo completo de un workflow agéntico con GitHub Agentic Workflows, escrito para aplicarlo a cualquier repositorio. La idea es que un agente lea el repo, consulte fuentes, proponga un cambio y lo entregue como pull request para revisión humana.

> Antes de empezar: el motor Copilot necesita un plan que permita elegir modelo. Copilot Free y Copilot Student solo usan selección automática y pueden fallar en este flujo. Si tu plan es limitado, revisá la sección de problemas antes de invertir tiempo.

## 1. Requisitos

- Un repositorio con GitHub Actions habilitado y permisos de escritura.
- GitHub CLI instalado y autenticado.
- Un plan de Copilot con selección de modelo, o una API key de otro proveedor.
- Permiso para crear secretos y pull requests en el repositorio.

Comprobaciones útiles:

```bash
gh --version
gh auth status
```

## 2. Instalar gh-aw

```bash
gh extension install github/gh-aw
gh aw version
```

Si la instalación falla, el proyecto ofrece un instalador alternativo:

```bash
curl -fsSL https://raw.githubusercontent.com/github/gh-aw/main/install-gh-aw.sh | bash
```

## 3. Inicializar el repositorio

Desde la raíz del repo:

```bash
gh aw init --create-pull-request --engine copilot --completions
```

Si tu versión no acepta algún flag, alcanza con:

```bash
gh aw init --engine copilot
```

Esto prepara el repositorio y puede abrir un pull request de configuración. Revisalo y mergealo antes de seguir.

Archivos que genera o modifica:

| Archivo | Para qué sirve |
|---|---|
| `.github/skills/agentic-workflows/SKILL.md` | Instrucciones para que un agente de código sepa crear y depurar workflows. |
| `.github/agents/agentic-workflows.md` | Definición del agente especializado en agentic workflows. |
| `.github/mcp.json` | Configuración del servidor MCP de gh-aw para el editor. |
| `.github/workflows/copilot-setup-steps.yml` | Prepara el entorno de Copilot en Actions. |
| `.gitattributes` | Marca los archivos `.lock.yml` como generados. |
| `.github/aw/actions-lock.json` | Inventario de versiones de acciones; se genera solo. |
| `.vscode/settings.json` | Ajustes opcionales del editor. |

No edites a mano los archivos generados. Si necesitás cambiarlos, volvé a ejecutar el comando correspondiente.

Contenido mínimo esperado en `.gitattributes`:

```text
.github/workflows/*.lock.yml linguist-generated=true
```

Contenido mínimo de `.github/mcp.json`:

```json
{
  "mcpServers": {
    "github-agentic-workflows": {
      "type": "local",
      "command": "gh",
      "args": ["aw", "mcp-server", "--allow-write-tools"]
    }
  }
}
```

## 4. Crear el workflow

El archivo principal es `.github/workflows/<nombre>.md`. Tiene dos partes: un bloque de configuración arriba, entre `---`, y las instrucciones en lenguaje natural abajo.

Ejemplo genérico:

```markdown
---
name: update-docs
description: Actualiza la documentación con fuentes oficiales.
intent: Mantener la documentación útil y verificable.
on:
  workflow_dispatch:
  schedule:
    - cron: "0 9 * * 1"
permissions:
  contents: read
engine:
  id: copilot
  model: <modelo-disponible>
strict: true
network:
  allowed:
    - defaults
    - github.com
    - raw.githubusercontent.com
tools:
  edit:
  bash: false
  web-fetch:
safe-outputs:
  create-pull-request:
    max: 1
    allowed-files:
      - docs/example.md
---

# Objetivo

Leé la documentación actual y las notas del proyecto. Consultá las fuentes oficiales indicadas abajo. Si encontrás información nueva y verificable, actualizá únicamente `docs/example.md`.

Fuentes:

- https://github.com/
- https://raw.githubusercontent.com/

# Reglas

- Citá la fuente cuando agregues información.
- No copies texto completo.
- No inventes datos.
- Editá solo el archivo permitido.
- Si no hay nada útil, usá `noop` con un motivo breve.
- Si falta una fuente o no podés fundamentar el cambio, usá `report-incomplete`.

# Entrega

Abrí un pull request con el cambio para revisión humana. No escribas directo en la rama principal.
```

Qué significa cada bloque:

- `name`, `description`, `intent`: identifican el workflow y explican para qué existe.
- `on`: cuándo se ejecuta. `workflow_dispatch` permite probarlo a mano; `schedule` lo hace recurrente; también puede reaccionar a issues o pull requests.
- `permissions`: permisos base del workflow. Para este patrón alcanza con lectura; las escrituras van por salidas controladas.
- `engine`: quién ejecuta al agente. `copilot` es el motor por defecto. `model` debe ser un modelo que tu plan permita; si no lo sabés, revisá el catálogo antes de fijarlo.
- `strict`: activa validaciones de seguridad. En repos públicos conviene dejarlo en `true`.
- `network.allowed`: dominios que el agente puede consultar. `defaults` cubre la infraestructura básica; agregá solo las fuentes necesarias.
- `tools`: qué puede hacer el agente. `edit` permite modificar archivos; `web-fetch` permite leer páginas; `bash` se deja desactivado salvo necesidad real.
- `safe-outputs`: qué acciones puede pedir el agente. `create-pull-request` crea un PR, con límite y lista de archivos permitidos.
- El cuerpo en Markdown es la instrucción real. Cuanto más claro el objetivo, las fuentes, los límites y la salida esperada, mejor el resultado.

## 5. Compilar

Cada cambio en el bloque de configuración necesita recompilar:

```bash
gh aw compile update-docs
```

Esto genera `.github/workflows/update-docs.lock.yml`. Ese archivo es el workflow real de GitHub Actions.

Reglas:

- No edites el `.lock.yml` a mano.
- Commiteá siempre el `.md` y el `.lock.yml` juntos.
- Antes de mergear, validá:

```bash
gh aw compile --validate
gh aw compile update-docs --dry-run
```

Si actualizaste gh-aw y el formato cambió:

```bash
gh aw fix --write
gh aw compile update-docs
```

## Archivos clave

| Archivo | ¿Manual o generado? | Para qué |
|---|---|---|
| `.github/workflows/<nombre>.md` | Manual | Definición del workflow y instrucciones del agente. |
| `.github/workflows/<nombre>.lock.yml` | Generado | Workflow real de GitHub Actions. Se commitea, no se edita. |
| `.github/skills/agentic-workflows/SKILL.md` | Generado | Ayuda a un agente de código a crear y depurar workflows. |
| `.github/agents/agentic-workflows.md` | Generado | Agente especializado en agentic workflows. |
| `.github/mcp.json` | Generado | Configuración MCP para el editor. |
| `.github/workflows/copilot-setup-steps.yml` | Generado | Prepara Copilot en Actions. |
| `.gitattributes` | Generado | Marca los lock files como generados. |
| `.github/aw/actions-lock.json` | Generado | Inventario de versiones de acciones. |
| `.github/aw/logs/` | Local | Logs de diagnóstico. No se commitean. |
| `.vscode/settings.json` | Opcional | Ajustes del editor. |

## 6. Configurar autenticación

Para un repositorio personal, usá un PAT fine-grained con el permiso de cuenta `Copilot Requests: Read`. Guardalo como secreto del repositorio:

```bash
gh aw secrets set COPILOT_GITHUB_TOKEN --value "TU_PAT"
```

También podés cargarlo desde la interfaz: Settings, Secrets and variables, Actions, New repository secret.

Reglas:

- Nunca pongas el token en el repositorio.
- El token debe pertenecer a tu cuenta, no a una organización.
- No sirven tokens OAuth, tokens clásicos ni tokens de GitHub App para la inferencia de Copilot.
- Para un repositorio de organización con facturación centralizada, se puede usar `copilot-requests: write` en lugar del PAT. En repos personales no está disponible.

Además, en Settings, Actions, General:

- Activá permisos de lectura y escritura para los workflows.
- Permití que GitHub Actions cree y apruebe pull requests.

## 7. Ejecutar y revisar

Para ejecutarlo a mano:

```bash
gh workflow run update-docs.lock.yml --ref main
```

También existe el atajo:

```bash
gh aw run update-docs
```

Para seguir el estado:

```bash
gh aw status
gh run watch
gh aw logs update-docs
```

Cuando termina, el agente no debería haber escrito en `main`. Debería haber creado un pull request. Revisá:

- que el diff toque solo los archivos permitidos;
- que las fuentes citadas existan;
- que no haya datos inventados;
- que el cambio tenga sentido para el proyecto.

Si el PR está bien, mergealo. Si no, cerralo y ajustá las instrucciones del workflow.

## 8. Problemas frecuentes

- **Error de modelo no soportado:** el modelo no está disponible para tu plan, tu token o la integración. Revisá el catálogo real del run con `gh aw audit <run> --models`. No alcanza con que el modelo aparezca en una lista.
- **Error 502 con `model_fallback_exhausted`:** el proxy del entorno aislado agotó sus alternativas. Puede ser un modelo no habilitado o un problema del proveedor. Revisá el mismo audit.
- **Error `no_route`:** no encontró ningún modelo elegible para ese plan e integración.
- **La red bloquea una fuente:** agregá el dominio exacto a `network.allowed` y recompilá.
- **Error 403 de licencia:** el dueño del PAT no tiene Copilot activo o el permiso está mal.
- **No se crea el PR:** revisá los permisos de Actions y la configuración de `safe-outputs`.
- **El lock quedó viejo:** volvé a compilar y commiteá el lock nuevo.

No cambies el identificador de integración ni falsees cabeceras para saltar el filtro de modelos. No es un workaround: viola las políticas de uso.

## 9. Checklist mínimo

- [ ] gh-aw instalado.
- [ ] Repositorio inicializado.
- [ ] Workflow en Markdown creado.
- [ ] Modelo disponible verificado.
- [ ] Red permitida para las fuentes.
- [ ] Secreto `COPILOT_GITHUB_TOKEN` configurado.
- [ ] Permisos de Actions configurados.
- [ ] Lock compilado y commiteado junto al Markdown.
- [ ] Run manual exitoso.
- [ ] Pull request revisado por una persona.

## Documentación oficial

- Quickstart: https://github.github.com/gh-aw/setup/quick-start/
- Estructura de workflows: https://github.github.com/gh-aw/reference/workflow-structure/
- Frontmatter: https://github.github.com/gh-aw/reference/frontmatter/
- Autenticación: https://github.github.com/gh-aw/reference/auth/
- Motor Copilot: https://github.github.com/gh-aw/reference/engines/copilot/
- Salidas controladas: https://github.github.com/gh-aw/reference/safe-outputs/
- Red: https://github.github.com/gh-aw/reference/network/
- CLI: https://github.github.com/gh-aw/setup/cli/
- Problemas comunes: https://github.github.com/gh-aw/troubleshooting/common-issues/
- Planes de Copilot: https://docs.github.com/en/copilot/get-started/plans
