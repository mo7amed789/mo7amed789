# Mohamed · [mo7amed789](https://github.com/mo7amed789)

I build **self-hosted backends and Arabic-first desktop tools** — the Nebula media
platform with its licensing server, pharmacy software, and .NET services. Most of
my work starts from a real workflow in an Arabic-speaking environment, so
right-to-left layout, Arabic labels and English/numeric input are designed in from
the start rather than patched on.

---

## Featured: Nebula — self-hosted media platform with built-in licensing

**[NepulaServer](https://github.com/mo7amed789/NepulaServer)** ·
**[NebulaLicensingServer](https://github.com/mo7amed789/NebulaLicensingServer)** ·
C# · ASP.NET Core (.NET 10) · SQL Server · EF Core

A complete, local-first media platform: one ASP.NET Core backend runs the media
workflows, the browser dashboard and the client API, while a separate licensing
service issues and validates signed licenses for managed deployments.

**Media backend — NepulaServer**

- **Queue-based media pipeline** — extraction, download jobs, progress snapshots,
  retries and transfer events, with YouTube/public-web workflows and extension
  points for authenticated sources.
- **Images & dashboard** — image extraction with cached delivery, a browser
  dashboard, setup flow and server-state endpoints.
- **Local-first by design** — run it on a Windows machine, connect clients over the
  LAN, keep every downloaded file under your own control; no cloud dependency.
- **Clients & companions** — device pairing, an optional Android companion
  (`NebulaMobileAndroid`) and Python media helpers (`Python/nebula`).
- **Operations** — startup, health and runtime monitoring services, plus recovery
  for interrupted jobs.

**Licensing & DRM — NebulaLicensingServer**

- **Cryptographic licences** — every issued licence and validation response is
  RSA-SHA256 signed, so a client cannot spoof or tamper with it.
- **Hardware binding** — keys bound to a machine fingerprint (CPU, motherboard,
  MAC) to stop unauthorised redistribution.
- **Full lifecycle** — trial / standard / lifetime / floating licences, online and
  offline activation, heartbeat checks, expiry and revocation.
- **Admin & audit** — Razor dashboard with live licence and session stats, JWT +
  refresh tokens with role-based permissions, and an audit trail over every
  activation and validation request.
- **Hardened for deployment** — pinned package versions, fail-closed configuration
  and a security-hardening branch.

<details>
<summary>Architecture</summary>

```text
Android / Browser / Client  ─┐
                             ├─>  NepulaServer  (ASP.NET Core API)
                             │        ├─ Job queue + media services
                             │        ├─ Image cache / storage
                             │        └─ FFmpeg + Python helpers
                             │
                             └─>  NebulaLicensingServer  (ASP.NET Core API)
                                      ├─ RSA signing + device binding
                                      ├─ JWT / RBAC admin dashboard
                                      └─ SQL Server + EF Core (audit log)
```
</details>

---

## Also built: Pharmacy Enterprise — صيدلية المؤسسة

**[Pharmacy-App](https://github.com/mo7amed789/Pharmacy-App)** · Python · PySide6 (Qt) · SQLite

A complete pharmacy management suite for Windows, built for a real shop floor:

- **POS / كاشير** — barcode and name search over a 55k-item catalog, per-box /
  per-strip / per-pill pricing, FEFO batch selection, receipt printing.
- **Inventory & expiry** — stock, batch and near-expiry tracking across the whole
  catalog (no silent row limits), shortage alerts with one-click purchase
  suggestions.
- **AI demand forecast** — usage history turned into reorder quantities, computed
  on a background thread so the UI never stalls.
- **Owner view** — dashboard cards for today's sales, profit, cash and stock value,
  plus a local web monitor and a LAN/mobile companion for offline shops.
- **RTL-first UI** — Arabic labels with left-aligned Latin/numeric input, fully
  readable price columns, centred notifications.

---

## Other projects

| Project | What it is |
| --- | --- |
| [BukhariAI](https://github.com/mo7amed789/BukhariAI) | AI-powered educational and research platform for Sahih al-Bukhari and classical heritage — Clean Architecture, .NET 10, vision AI. |
| [Ttube](https://github.com/mo7amed789/Ttube) | Arabic channel-first YouTube learning and viewing platform. |
| [Task_Manager_Mcp](https://github.com/mo7amed789/Task_Manager_Mcp) | Task-management MCP server for AI-assisted planning, tracking and automation. |
| [DownloadFetcher](https://github.com/mo7amed789/DownloadFetcher) | Smart web-search and direct-download assistant for Windows. |
| [MailAgent](https://github.com/mo7amed789/MailAgent) | AI-powered email assistant and automation platform built with .NET. |

---

<sub>Python · TypeScript · C# · Dart · Kotlin — ASP.NET Core, Qt/PySide6, React, Flutter.</sub>
