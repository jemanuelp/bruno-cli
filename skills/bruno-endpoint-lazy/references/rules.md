# Bruno Endpoint Rules

- No editar `bruno/opencollection.yml` salvo cambios globales de colección.
- Mantener `url` con `{{baseUrl}}/api/...`.
- Usar `auth` con `apikey` y `{{apiKey}}` salvo requisito explícito distinto.
- Incluir `params` para query string cuando aplique.
- Para métodos con payload, usar `body.type: json` y `body.data` con ejemplo mínimo válido.
- Reusar variables de `bruno/environments/*.yml`; no hardcodear secretos.
- Mantener `settings` estándar:
  - `encodeUrl: true`
  - `timeout: 0`
  - `followRedirects: true`
  - `maxRedirects: 5`
