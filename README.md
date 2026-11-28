<p align="center">
  <img src="assets/og-banner.webp" width="100%" alt="tinkea — One admin board for your Jellyfin server. Pixel kea on a mossy hill beside a home server under northern lights." />
</p>

<p align="center">
  <strong>Your media server, run from one admin board.</strong><br />
  <span>Dein Medienserver, gesteuert von einem Admin-Board.</span>
</p>

<p align="center">
  <a href="https://tinkea.app">Website</a> ·
  <a href="https://tinkea.app/docs">Docs (EN)</a> ·
  <a href="https://tinkea.app/de/docs">Doku (DE)</a> ·
  <a href="https://gitlab.com/scriptingbirds/tinkea">GitLab</a>
</p>

<p align="center">
  <a href="#english"><strong>English</strong></a> · <a href="#deutsch"><strong>Deutsch</strong></a>
</p>

<p align="center">
  <img src="assets/admin-board.webp" width="100%" alt="kea.portal admin board in English showing backups, active streams, pending tasks, and storage space" />
  <br />
  <sub><strong>kea.portal</strong> — Admin board · Admin-Board</sub>
</p>

<p align="center">
  <img src="assets/member-portal.webp" width="100%" alt="kea.portal member portal showing arrived requests, continue watching, and library navigation" />
  <br />
  <sub><strong>kea.portal</strong> — Member portal · Mitglieder-Portal</sub>
</p>

---

## English

Self-hosted open-source tools around an existing **Jellyfin** (or **Emby**) media server — built around one passkey-secured admin board instead of routine SSH sessions and five separate panels.

> [!IMPORTANT]
> **All development happens on GitLab:** [gitlab.com/scriptingbirds/tinkea](https://gitlab.com/scriptingbirds/tinkea)  
> This GitHub repository is a public overview and holds no source code. Source repositories, releases, issues, and merge requests live on GitLab.

### Projects

#### <img src="assets/project-portal.png" width="32" height="32" align="absmiddle" alt="" /> kea.portal
`Django · SvelteKit · Go` · `AGPL-3.0-only` · **[GitLab](https://gitlab.com/scriptingbirds/tinkea/kea.portal)** · **[Docs](https://tinkea.app/docs/portal)**

Passkey-secured admin board (members, invitations, approvals, backups, and Docker controls) paired with a themeable member portal to browse the catalogue, rate titles, and request new ones.

#### <img src="assets/project-chirp.png" width="32" height="32" align="absmiddle" alt="" /> kea.chirp
`Python · WhisperX · llama.cpp` · `Apache-2.0` · **[GitLab](https://gitlab.com/scriptingbirds/tinkea/kea.chirp)** · **[Docs](https://tinkea.app/docs/chirp)**

On-demand subtitle generation triggered straight from the portal. Speech recognition, word alignment, and translation run locally on your hardware — nothing is sent to external services.

### What makes it pleasant to run

- **One admin board, passkey-secured:** Invitations, request approvals, server status, backups, and an audit trail in one SvelteKit app — isolated from the member portal down to its own PostgreSQL role.
- **Docker without SSH:** Start, stop, and update containers from the admin board through an optional Go agent exposing a fixed, typed set of operations on a Unix socket.
- **A clean member portal:** Share an invite link; members pick a name and password, browse the library, rate titles, wish for new ones, or request missing subtitles.
- **Local-first & privacy-respecting:** `kea.chirp` runs offline with a network-isolated publisher process for media-folder writes; [tinkea.app](https://tinkea.app) sets no cookies and loads no third-party resources.

### Contributing & security

Open issues and merge requests in the [GitLab project](https://gitlab.com/scriptingbirds/tinkea) they concern — issues and pull requests on GitHub are not monitored. To report a vulnerability, follow the `SECURITY.md` of that GitLab project.

---

## Deutsch

Selbst gehostete Open-Source-Werkzeuge rund um einen bestehenden **Jellyfin**- (oder **Emby**-)Medienserver — gebündelt in einem per Passkey gesicherten Admin-Board statt ständiger SSH-Sitzungen und fünf getrennter Oberflächen.

> [!IMPORTANT]
> **Die gesamte Entwicklung findet auf GitLab statt:** [gitlab.com/scriptingbirds/tinkea](https://gitlab.com/scriptingbirds/tinkea)  
> Dieses GitHub-Repository dient als öffentliche Übersicht und enthält keinen Quellcode. Repositories, Releases, Issues und Merge Requests liegen auf GitLab.

### Projekte

#### <img src="assets/project-portal.png" width="32" height="32" align="absmiddle" alt="" /> kea.portal
`Django · SvelteKit · Go` · `AGPL-3.0-only` · **[GitLab](https://gitlab.com/scriptingbirds/tinkea/kea.portal)** · **[Doku](https://tinkea.app/de/docs/portal)**

Per Passkey gesichertes Admin-Board (Mitglieder, Einladungen, Freigaben, Sicherungen und Docker-Steuerung) plus themebares Mitglieder-Portal zum Stöbern, Bewerten und Wünschen von Titeln.

#### <img src="assets/project-chirp.png" width="32" height="32" align="absmiddle" alt="" /> kea.chirp
`Python · WhisperX · llama.cpp` · `Apache-2.0` · **[GitLab](https://gitlab.com/scriptingbirds/tinkea/kea.chirp)** · **[Doku](https://tinkea.app/de/docs/chirp)**

Untertitel-Generierung auf Knopfdruck direkt aus dem Portal. Spracherkennung, Wort-Alignment und Übersetzung laufen komplett lokal auf eigener Hardware — ohne externe Dienste.

### Warum es den Betrieb entspannt

- **Ein Admin-Board mit Passkey:** Einladungen, Wunsch-Freigaben, Server-Status, Sicherungen und Audit-Protokoll in einer SvelteKit-App — bis hinunter zur eigenen PostgreSQL-Rolle vom Mitglieder-Portal getrennt.
- **Docker ohne SSH:** Container direkt aus dem Admin-Board starten, stoppen und aktualisieren — über einen optionalen Go-Agenten mit fester Liste typisierter Operationen auf einem Unix-Socket.
- **Schlankes Mitglieder-Portal:** Einladungslink verschicken; Mitglieder wählen Name und Passwort, stöbern im Katalog, bewerten Titel, wünschen Nachschub oder stoßen fehlende Untertitel an.
- **Lokal & datensparsam:** `kea.chirp` arbeitet offline mit einem vom Netz getrennten Publisher-Prozess für den Schreibzugriff; auch [tinkea.app/de](https://tinkea.app/de) setzt keine Cookies und lädt keine Drittanbieter-Ressourcen.

### Mitwirken & Sicherheit

Issues und Merge Requests bitte direkt im jeweiligen [GitLab-Projekt](https://gitlab.com/scriptingbirds/tinkea) eröffnen — Issues und Pull Requests auf GitHub werden nicht bearbeitet. Sicherheitslücken bitte gemäß der `SECURITY.md` des betroffenen GitLab-Projekts melden.

---

<p align="center">
  <sub>
    Images &amp; artwork in <code>assets/</code>: CC0 1.0 Universal (<a href="LICENSE-ASSETS">LICENSE-ASSETS</a>) ·
    <a href="https://scriptingbirds.dev">scriptingbirds</a>
  </sub>
</p>
