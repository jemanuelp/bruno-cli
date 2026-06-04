# Bruno Endpoint Workflow

Usar este flujo para reflejar endpoints nuevos en `bruno/`.

1. Identificar módulo y endpoint (`method`, `path`, `query`, `body`, `auth`).
2. Verificar si existe `bruno/<module>/folder.yml`.
3. Calcular `seq` siguiente dentro de `bruno/<module>/*.yml`.
4. Crear `bruno/<module>/<action-name>.yml` desde `assets/request-template.yml`.
5. Completar `info.name`, `http.method`, `http.url`, `params` y `body`.
6. Mantener `settings` y `auth` consistentes con el resto del módulo.
7. Si hay casos de negocio, agregar request de soporte en `bruno/useCases/`.
8. Validar que el endpoint use variables de entorno (`{{baseUrl}}`, `{{apiKey}}`, etc.).

## Convención de nombre de archivo

- `GET /api/users/:id` -> `get-user-by-id.yml`
- `POST /api/messages/send-text` -> `send-text.yml`
- `PATCH /api/chats/:id/status` -> `update-chat-status.yml`

## Cálculo rápido de `seq`

```bash
rg -n "seq:" bruno/<module>/*.yml
```

Elegir `max(seq) + 1`.
