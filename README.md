# HubAI MCP OAuth client

Public [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document) for the HubAI desktop app.

MCP authorization servers that advertise `client_id_metadata_document_supported: true` (and do not offer Dynamic Client Registration) fetch this document when HubAI starts an OAuth login.

Canonical `client_id` URL (jsDelivr, `application/json`):

`https://cdn.jsdelivr.net/gh/radim-suk/hubai-mcp-client@main/oauth-client.json`

Redirect URI matches HubAI's default loopback callback (`HUBAI_MCP_OAUTH_CALLBACK_PORT=8788`).
