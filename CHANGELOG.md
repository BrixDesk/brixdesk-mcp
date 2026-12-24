# Changelog — BrixDesk MCP Server

## v3.0.0 (2026-12-24)

- **Tool-Konsolidierung & Clean Cut (`72 → 59` Tools, `0` deprecated):** Überlappende und veraltete Tool-Paare über alle Module hinweg zu eindeutigen, nicht-überlappenden Schnittstellen zusammengeführt (u. a. einheitliches `brixdesk_smart_import_deal` für URLs/Exposés/manuelle Eckdaten, `get_*`- und `upsert_*`-Muster für Bestand, Realisierung, Partner und Aufgaben sowie kombiniertes `manage_share_link`, `manage_negotiation` und `upload_large_document`).
- **Kontext- & Latenz-Optimierung:** Kompaktere Server-Instruktionen (`-66 %`) und deutlich verschlankte Tool-/Parameter-Beschreibungen (`-62 %`) für schnellere, präzisere Tool-Auswahl in Claude, ChatGPT, Gemini und Cursor — dauerhaft abgesichert über einen automatischen CI-Context-Budget-Guard.
- **Unveränderte Security-Garantien:** 100 % Mandanten- & Multi-Entity-Isolation, *0 % KI im Gesellschafts-Tresor*, Margenschutz, GoBD-WORM-Schutz und Human-in-the-Loop-Freigabe-Center (`/approvals`).

## v2.1.0 (2026-12-23)

- **Offizielle MCP-Registry-Veröffentlichung (`de.brixdesk/brixdesk`)** über Streamable HTTP (`https://app.brixdesk.de/api/mcp`) mit OAuth 2.1 Discovery.
- **Vollabdeckung aller BrixDesk-Module:** Akquise & Deal-Pipeline, deterministische Kalkulations-Simulation, Realisierung & Baustelle, Verkauf & Exit, Bestand (Buy & Hold), Aufgaben, Notizen, Partner, Dokumente und Share-Links.
- **Architektur- & Security-Hardening:**
  - Durchgängige Tresor-Firewall (*0 % KI im Gesellschafts-Tresor*) auf allen Dokument- und Exportpfaden.
  - Atomare Human-in-the-Loop-Freigaben mit Payload-Bindung, Deduplizierung und Entity-RBAC.
  - Multi-Entity-Isolation und Margenschutz über sämtliche Tools.
  - Persistente Idempotenz-Schlüssel, einheitliches maschinenlesbares Fehlerformat, Cursor-Pagination und strukturiertes Audit-Trail-Logging.
