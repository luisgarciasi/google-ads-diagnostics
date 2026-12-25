# API and MCP / Integraciones
Google Ads API access depends on OAuth authorization, developer token, account permissions and applicable access level. Manager-account context may be required. MCP tools vary by implementation: inspect tool schemas, permissions, supported operations and provenance before use. Do not assume that a connected tool exposes every API field or permits mutation.

Prefer official documentation and read-only queries. Never store credentials in repositories or prompts. Use a test account where available; do not generate artificial ad traffic. Distinguish documented capability from installed, authenticated and tested capability. No API/MCP integration is installed or verified by this repository.

Español: comprobar autenticación, permisos, versión y herramientas reales; probar consultas de lectura antes de cualquier escritura. Referencia: https://developers.google.com/google-ads/api/docs/start
