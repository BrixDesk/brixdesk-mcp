# Security Policy — BrixDesk MCP Server

## Sicherheitsarchitektur

Der BrixDesk MCP Server (`https://app.brixdesk.de/api/mcp`) wird als verwalteter Remote-Dienst in der EU betrieben:

- **Authentifizierung:** OAuth 2.1 mit PKCE oder mandantengebundene Bearer-Tokens (`bd_mcp_...`) mit getrennten Scopes (`read_only` vs. `read_write`) sowie optionaler Bindung an einzelne Gesellschaften.
- **Mandantentrennung:** Durchgängige Row-Level-Security (RLS) in PostgreSQL sowie serverseitige Multi-Entity- und Rollen-Guards (inkl. Margenschutz).
- **Tresor-Firewall (0 % KI im Tresor):** Dokumente im Gesellschafts-Tresor sind technisch für alle MCP-Lese-, Such-, Download- und Freigabepfade gesperrt.
- **Human-in-the-Loop:** Externe Aktionen (E-Mails, Datenraum-Links, Buchhaltungs-Exporte, GoBD-Festschreibungen, Deal-Übergaben) erfordern eine explizite, atomar abgesicherte Freigabe durch einen berechtigten Nutzer in der BrixDesk-App.
- **Revisionssicheres Audit-Log:** Sämtliche Tool-Aufrufe, Freigaben und Ablehnungen werden mandantenbezogen protokolliert.

## Sicherheitslücken melden

Wenn du eine Sicherheitslücke im BrixDesk MCP Server oder in der BrixDesk-Plattform entdeckst, melde sie bitte vertraulich direkt per E-Mail an:

- **E-Mail:** [info@brixdesk.de](mailto:info@brixdesk.de) (Betreff: `Security Report — BrixDesk MCP`)

Bitte erstelle für sicherheitsrelevante Funde **kein** öffentliches GitHub Issue. Wir bestätigen den Eingang kurzfristig und koordinieren die Behebung.
