# Bruno Module Bootstrap Workflow

Aplicar cuando un módulo nuevo de `api/src/*` no existe en `bruno/`.

1. Crear carpeta `bruno/<module>/`.
2. Crear `bruno/<module>/folder.yml` desde `assets/folder-template.yml`.
3. Asignar `seq` del folder como `max(seq folder actual) + 1`.
4. Crear primer endpoint del módulo con la skill `bruno-endpoint-lazy`.
5. Verificar que los nombres sean consistentes con el recurso (`users`, `chats`, etc.).

## Comandos útiles

```bash
rg -n "type: folder|seq:" bruno/*/folder.yml
rg --files bruno/<module>
```
