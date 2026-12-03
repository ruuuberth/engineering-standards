# Documentación de OpenCode Review en este repositorio central.

## Integración reutilizable

Este workflow (`opencode-review.yml`) invoca la acción oficial
`alibaba/open-code-review@891df1b` (v1.13.6) para proporcionar revisiones de código
basadas en LLM en los PRs.

### Configuración requerida

El consumidor debe definir estos `secrets` en `Settings → Secrets and variables → Actions`:

- `OCR_LLM_URL`: Endpoint del proveedor LLM (OpenAI-compatible, Anthropic, etc.).
- `OCR_LLM_AUTH_TOKEN`: Token de autenticación (la acción lo mapea a `OCR_LLM_TOKEN`).

Y estas `variables` de repositorio (en `Settings → Variables de repositorio`):

- `OCR_LLM_MODEL`: Nombre del modelo (p. ej. `claude-3-5-sonnet-20240620`).
- `OCR_LLM_USE_ANTHROPIC`: `'true'` para Anthropic, `'false'` para OpenAI-compatible.

### Eventos admitidos

- `pull_request_target`: revisión automática al abrir/sincronizar un PR.
- `workflow_run`: revisión automática al terminar otro workflow (p. ej. el PR check).
  Útil cuando el consumidor necesita un evento distinto de `pull_request_target`.
- `issue_comment`: relanzamiento manual con `/open-code-review`.

**Limitación conocida de GitHub:** un workflow reutilizable de **otro repositorio** no se
resuelve bajo el evento `pull_request_target` (la llamada falla con `startup_failure` y
`referenced_workflows` vacío). Los eventos `workflow_run` e `issue_comment` sí lo resuelven,
también con secrets del repositorio consumidor. Si el consumidor necesita el disparo
automático por PR, use `workflow_run` sobre el workflow de CI del consumidor.

### Cómo funciona

1. El workflow se dispara en `pull_request_target` (abierto, sincronizado, reopened),
   en `workflow_run` (workflow indicado por el consumidor) o cuando un comentario comienza
   con `/open-code-review` o `@open-code-review`
   (solo por usuarios con `author_association: MEMBER|OWNER|COLLABORATOR`).

2. Resuelve `base_ref` y `head_sha` (para `workflow_run` busca el PR por `head_sha` si el
   payload no lo lista; para `issue_comment` consulta la API del PR).

3. Ejecuta `ocr review` con los parámetros pasados como inputs.

4. Publica comentarios inline y un comentario resumen sticky.

5. Soporta modos `sticky` (actualizar un solo comentario) e `incremental`
   (solo comentarios nuevos).

### Seguridad

- Nunca se ejecuta código del PR bajo `pull_request_target`; la acción OCR hace
  checkout de la rama base y accede a los blobs del head como objetos git.
- Los secrets nunca se imprimen en los logs (la acción los inyecta como variables
  de entorno).
- `route_severity_below` y `route_channels` controlan qué hallazgos van al resumen
  y cuáles permanecen inline.