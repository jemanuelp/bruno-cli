# Bruno CLI Skills

Repositorio de skills para mantener colecciones de [Bruno](https://www.usebruno.com/) sincronizadas con endpoints de API.

Estas skills ayudan a crear carpetas y requests en `bruno/` sin cargar todo el contexto de Bruno en cada tarea. La idea es que el agente cargue las reglas y templates solo cuando está editando una colección Bruno.

## Skills disponibles

| Skill | Cuándo usarla | Qué crea |
| --- | --- | --- |
| `bruno-module-lazy` | Cuando existe un módulo nuevo en la API y todavía no hay carpeta en `bruno/` | `bruno/<module>/folder.yml` |
| `bruno-endpoint-lazy` | Cuando hay que reflejar un endpoint HTTP nuevo o modificado en `bruno/` | `bruno/<module>/<request>.yml` |

## Estructura

```text
skills/
  bruno-endpoint-lazy/
    SKILL.md
    assets/request-template.yml
    references/rules.md
    references/workflow.md
  bruno-module-lazy/
    SKILL.md
    assets/folder-template.yml
    references/workflow.md
```

## Instalación

Instalá las skills con:

```bash
npx skills add jemanuelp/bruno-cli
```

Si necesitás instalarlas manualmente, copiá o enlazá las skills dentro del directorio de skills del agente que uses. Para OpenCode:

```bash
mkdir -p ~/.config/opencode/skills
ln -s /ruta/a/bruno-cli/skills/bruno-endpoint-lazy ~/.config/opencode/skills/bruno-endpoint-lazy
ln -s /ruta/a/bruno-cli/skills/bruno-module-lazy ~/.config/opencode/skills/bruno-module-lazy
```

Si las usás como skills de proyecto, dejá este repositorio dentro del workspace y asegurate de que el agente escanee `skills/`.

## Flujo de uso

### Crear un módulo Bruno

Usá `bruno-module-lazy` cuando un módulo de la API todavía no exista en la colección Bruno.

La skill indica al agente que:

1. Cree `bruno/<module>/`.
2. Cree `bruno/<module>/folder.yml` desde `assets/folder-template.yml`.
3. Calcule el siguiente `seq` de carpeta con los `folder.yml` existentes.
4. Cree el primer endpoint del módulo usando `bruno-endpoint-lazy`.

### Crear un endpoint Bruno

Usá `bruno-endpoint-lazy` cuando agregues o cambies un endpoint HTTP.

La skill indica al agente que:

1. Identifique `method`, `path`, `query`, `body` y `auth`.
2. Verifique que exista `bruno/<module>/folder.yml`.
3. Calcule el siguiente `seq` dentro de `bruno/<module>/*.yml`.
4. Cree el request desde `assets/request-template.yml`.
5. Complete `info.name`, `http.method`, `http.url`, `params` y `body`.
6. Mantenga `settings` y `auth` consistentes con el resto del módulo.

## Convenciones Bruno

Los requests generados siguen estas reglas:

- No editar `bruno/opencollection.yml` salvo cambios globales de colección.
- Usar URLs con `{{baseUrl}}/api/...`.
- Usar `auth` tipo `apikey` con `{{apiKey}}`, salvo requisito explícito distinto.
- Incluir `params` cuando el endpoint tenga query string.
- Para métodos con payload, usar `body.type: json` y un `body.data` mínimo válido.
- Reusar variables de `bruno/environments/*.yml`.
- No hardcodear secretos.

Settings estándar:

```yaml
settings:
  encodeUrl: true
  timeout: 0
  followRedirects: true
  maxRedirects: 5
```

## Nombres de requests

Convención recomendada para archivos:

| Endpoint | Archivo |
| --- | --- |
| `GET /api/users/:id` | `get-user-by-id.yml` |
| `POST /api/messages/send-text` | `send-text.yml` |
| `PATCH /api/chats/:id/status` | `update-chat-status.yml` |

## Comandos útiles

Listar carpetas Bruno y sus secuencias:

```bash
rg -n "type: folder|seq:" bruno/*/folder.yml
```

Listar requests de un módulo:

```bash
rg --files bruno/<module>
```

Calcular el siguiente `seq` de request:

```bash
rg -n "seq:" bruno/<module>/*.yml
```

Usá `max(seq) + 1` para el nuevo archivo.

## Mantenimiento

Cada skill tiene un `SKILL.md` mínimo y carga sus referencias solo bajo demanda. Si cambiás reglas o templates, actualizá primero los archivos en `references/` o `assets/` y mantené `SKILL.md` como punto de entrada liviano.
