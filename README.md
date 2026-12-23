# BrixDesk MCP Server

Offizieller Remote-MCP-Server (**Model Context Protocol**) für [**BrixDesk**](https://brixdesk.de/) – das Immobilien-ERP für **Fix & Flip**, **Aufteiler** und **Buy & Hold** in Deutschland.

Verbinde deinen KI-Assistenten (**Claude**, **ChatGPT**, **Cursor**, **VS Code** oder eigene MCP-Clients) direkt mit deinem BrixDesk-Account: Deals auswerten, deterministisch nachkalkulieren, Gewerke und Aufgaben vorbereiten – bei voller Kontrolle über Gesellschaften, Berechtigungen und kritische Freigaben.

- **Website:** [https://brixdesk.de/](https://brixdesk.de/)
- **App (Open Beta):** [https://app.brixdesk.de/](https://app.brixdesk.de/)
- **Praxis-Handbuch:** [https://brixdesk.de/handbuch/](https://brixdesk.de/handbuch/)
- **Remote MCP Endpoint (Streamable HTTP):** `https://app.brixdesk.de/api/mcp`
- **MCP Registry ID:** `de.brixdesk/brixdesk`

---

## Schnellstart

### 1. OAuth 2.1 (empfohlen für Claude & ChatGPT)

BrixDesk unterstützt **MCP OAuth 2.1 Discovery** (`/.well-known/oauth-protected-resource`) mit PKCE. Trage in deinem MCP-Client einfach die Remote-URL ein:

```text
https://app.brixdesk.de/api/mcp
```

Beim ersten Verbinden meldest du dich über dein BrixDesk-Konto an und wählst den gewünschten Berechtigungsumfang (*nur Lesen* oder *Lesen & Schreiben*, optional auf eine einzelne Gesellschaft beschränkt).

### 2. Persönlicher API-Token (Cursor, VS Code, CLI-Clients)

Alternativ kannst du unter **Einstellungen → Schnittstellen & MCP** in der BrixDesk-App einen persönlichen Token (`bd_mcp_...`) mit gewünschtem Scope erzeugen:

```json
{
  "mcpServers": {
    "brixdesk": {
      "url": "https://app.brixdesk.de/api/mcp",
      "headers": {
        "Authorization": "Bearer bd_mcp_DEIN_TOKEN"
      }
    }
  }
}
```

---

## Funktionsumfang

Über den BrixDesk-MCP-Server greifen KI-Agenten strukturiert auf deine freigegebenen Module zu:

- **Akquise & Deal-Pipeline:** Deals suchen, prüfen, Kaufpreis-Limit (`Kmax`), Gesamtkapitalbedarf (`GIK`) und Szenarien über die deterministische BrixDesk-Rechenlogik simulieren (keine Kopfrechnungen durch das Sprachmodell).
- **Realisierung & Baustelle:** Gewerke, Budget-Fortschritt, Angebote, Rechnungen, Bautagebuch-Einträge und offene Prüfpunkte auslesen oder vorbereiten.
- **Verkauf & Exit:** Vermarktungsstatus, Käufer-CRM, Besichtigungen und Datenraum-Links verwalten.
- **Bestand (Buy & Hold):** Portfolio-Übersicht, Darlehen, Zinsbindungsfristen, Restschuld-Projektionen und Cashflow-Kennzahlen abrufen.
- **Aufgaben, Notizen, Partner & Dokumente:** Fristen, Aufgaben, Notizen, Kontakte sowie freigegebene Objekt-Dokumente durchsuchen und organisieren.

---

## Sicherheit & Kontrollprinzipien

BrixDesk ist für operative Immobilien- und Buchhaltungsprozesse konzipiert:

1. **Human-in-the-Loop Freigabe-Center:** Kritische Aktionen mit Außenwirkung (z. B. E-Mail-Versand, Share-Links erstellen oder widerrufen, Phasen-Übergaben, GoBD-Festschreibungen oder Buchhaltungs-Übergaben) werden niemals blind ausgeführt, sondern als prüfbarer Vorschlag im BrixDesk-Freigabe-Center angelegt und erst nach deiner expliziten 1-Klick-Freigabe ausgeführt.
2. **0 % KI im Gesellschafts-Tresor:** Vertrauliche Gesellschaftsunterlagen im Tresor sind technisch vollständig vom MCP-Zugriff ausgeschlossen.
3. **Mandanten- & Multi-Entity-Isolation:** Jeder Zugriff unterliegt serverseitigen Rollen- und Mandantengrenzen (100 % Row-Level-Security) inklusive optionaler Einschränkung auf einzelne Gesellschaften sowie Margenschutz für Team-Rollen.
4. **Deterministische Berechnungen:** Sämtliche wirtschaftlichen und steuerlichen Kennzahlen stammen ausschließlich aus der deterministischen BrixDesk-Engine – niemals aus Schätzungen des Sprachmodells.
5. **Nachvollziehbarkeit & EU-Betrieb:** Jede MCP-Aktion wird im Aktivitätsprotokoll protokolliert; Hosting und Datenverarbeitung erfolgen vollständig in der EU.

Weitere Details findest du in [SECURITY.md](./SECURITY.md).

---

## Links & Support

- **Kostenlos testen (Open Beta):** [https://app.brixdesk.de/register](https://app.brixdesk.de/register)
- **Handbuch & Dokumentation:** [https://brixdesk.de/handbuch/](https://brixdesk.de/handbuch/)
- **Öffentliche Produkt-Roadmap:** [https://app.brixdesk.de/roadmap](https://app.brixdesk.de/roadmap)
- **Kontakt:** [info@brixdesk.de](mailto:info@brixdesk.de)
