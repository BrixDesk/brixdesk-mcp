# Changelog — BrixDesk MCP Server

## v2.1.0 (2026-12-23)

- **Offizielle MCP-Registry-Veröffentlichung (`de.brixdesk/brixdesk`)** über Streamable HTTP (`https://app.brixdesk.de/api/mcp`) mit OAuth 2.1 Discovery.
- **Vollabdeckung aller BrixDesk-Module:** Akquise & Deal-Pipeline, deterministische Kalkulations-Simulation, Realisierung & Baustelle, Verkauf & Exit, Bestand (Buy & Hold), Aufgaben, Notizen, Partner, Dokumente und Share-Links.
- **Architektur- & Security-Hardening:**
  - Durchgängige Tresor-Firewall (*0 % KI im Gesellschafts-Tresor*) auf allen Dokument- und Exportpfaden.
  - Atomare Human-in-the-Loop-Freigaben mit Payload-Bindung, Deduplizierung und Entity-RBAC.
  - Multi-Entity-Isolation und Margenschutz über sämtliche Tools.
  - Persistente Idempotenz-Schlüssel, einheitliches maschinenlesbares Fehlerformat, Cursor-Pagination und strukturiertes Audit-Trail-Logging.
