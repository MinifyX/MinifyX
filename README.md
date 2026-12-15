<div align="center">

# Hi, I'm Mini (=^･ω･^=)

**Lorin · streamer · hobby app builder · cozy chaos with a lot of pink**

[![Twitch](https://img.shields.io/badge/Twitch-minifyx-9146FF?logo=twitch&logoColor=white)](https://twitch.tv/minifyx)
[![YouTube](https://img.shields.io/badge/YouTube-@MinifyX-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@MinifyX)
[![Discord](https://img.shields.io/badge/Discord-MinifyX_Lounge-5865F2?logo=discord&logoColor=white)](https://discord.gg/7hjT4J7arQ)
[![Website](https://img.shields.io/badge/minifyx.de-ff4d8d?logo=firefoxbrowser&logoColor=white)](https://minifyx.de)

</div>

## 🎥 Streaming

I stream on **[Twitch](https://twitch.tv/minifyx)**, in German: talks, reactions, horror games, games with friends and whatever sidequest the community comes up with. Twitch Affiliate, cozy at heart, chaos in the head.

- 📅 Schedule and next stream: [minifyx.de/schedule](https://minifyx.de/schedule)
- ▶️ Videos and stories on [YouTube](https://www.youtube.com/@MinifyX), short clips on [TikTok](https://www.tiktok.com/@minifyx) and [Instagram](https://www.instagram.com/minifyx/)
- 💬 Stream pings and community talk in the [Discord](https://discord.gg/7hjT4J7arQ)

My open stream tooling lives in **[Mini's Stream Suite](https://github.com/MinifyX/minis-stream-suite)**: Twitch alerts, channel points and commands as addons. The rest of my private repos are more of that kind: a Twitch ↔ Discord bot and stress tests for the streaming PC.

## 🐱 The UwUSuite

Next to streaming I build small apps for myself, because every other program annoyed me. Just for fun, mostly written with AI, no telemetry, no subscription, free to use and fork (GPL-3.0 for the apps, AGPL-3.0 for the servers). Every app comes with **Nyu**, the pink sticker cat, always with a round UwU face.

Stack: mostly Tauri 2 + React + TypeScript on the front (UwUNotes is native Rust since 1.0), Rust underneath, SQLite for storage, self-hosted servers where it makes sense.

<p align="center">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUMail-Client/main/brand/uwumail-app-icon.svg" width="56" alt="UwUMail">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUSSH-Client/main/brand/uwussh-app-icon.svg" width="56" alt="UwUSSH">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUSSH-Client/main/brand/uwukeygen-app-icon.svg" width="56" alt="UwUKeygen">
  <img src="https://raw.githubusercontent.com/MinifyX/UwURDP-Client/main/brand/uwurdp-app-icon.svg" width="56" alt="UwURDP">
  <img src="https://raw.githubusercontent.com/MinifyX/UwULock-Client/main/brand/uwulock-app-icon.svg" width="56" alt="UwULock">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUNotes-Client/main/brand/uwunotes-app-icon.svg" width="56" alt="UwUNotes">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUMirror/main/brand/uwumirror-app-icon.svg" width="56" alt="UwUMirror">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUPulse/main/assets/icon.svg" width="56" alt="UwUPulse">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUSync-Server/main/brand/uwusync-app-icon.svg" width="56" alt="UwUSync">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUAuth-Server/main/brand/uwuauth-app-icon.svg" width="56" alt="UwUAuth">
  <img src="https://raw.githubusercontent.com/MinifyX/UwUStatus/main/web/public/favicon.svg" width="56" alt="UwUStatus">
  <img src="https://uwu.minifyx.de/assets/img/brand/uwudocs-app-icon.svg" width="56" alt="UwUDocs">
</p>

**Apps**

| App | What it is |
| --- | --- |
| [UwUMail](https://github.com/MinifyX/UwUMail-Client) | Mail app for Windows, macOS, Linux, Android and iPhone: IMAP/SMTP/JMAP, Microsoft and Google accounts, calendar, contacts, labels, parcels and receipts with UwUMail Server, AI only if you want it |
| [UwUSSH](https://github.com/MinifyX/UwUSSH-Client) | SSH/SFTP client with an encrypted vault and sync, tunnels and AI commands in the beta, plus **UwUKeygen** for SSH keys |
| [UwURDP](https://github.com/MinifyX/UwURDP-Client) | Remote desktop client on IronRDP with RDCMan import, RD Gateway, file clipboard and drive redirection (beta) |
| [UwULock](https://github.com/MinifyX/UwULock-Client) | Password manager for UwULock Server, Vaultwarden and Bitwarden: desktop, Android, iPhone and a browser extension, with an SSH agent and canary items (beta) |
| [UwUNotes](https://github.com/MinifyX/UwUNotes-Client) | Native text and code editor with Notepad++ manners: tabs, find in files, compare, built-in plugins, SFTP on your servers |
| [UwUMirror](https://github.com/MinifyX/UwUMirror) | Screen mirroring receiver: AirPlay from iPhone, iPad and Mac, Android over wireless debugging (first beta) |
| [UwUPulse](https://github.com/MinifyX/UwUPulse) | Heart rate from Apple Watch and BLE chest straps to OBS overlays, session recordings and a local API: desktop for macOS, Windows and Linux or an OBS Studio plugin, plus iPhone and Apple Watch, fully local, no cloud (MIT) |

**Servers** (Docker, amd64 + arm64)

| Server | What it is |
| --- | --- |
| [UwUMail Server](https://github.com/MinifyX/UwUMail-Server) | Self-hosted mail server in one container, with spam filter, admin portal, [webmail](https://github.com/MinifyX/UwUMail-Webmail), parcels and receipts from mail, and an optional news reader for RSS/Atom/JSON feeds |
| [UwULock Server](https://github.com/MinifyX/UwULock-Server) | Bitwarden-compatible password server like Vaultwarden, with its own web vault and a honeypot; the official Bitwarden apps keep working (beta) |
| [UwUSync Server](https://github.com/MinifyX/UwUSync-Server) | The sync server for UwUSSH and UwURDP: a dumb, encrypted mailbox that can't read what it stores |
| [UwUAuth Server](https://github.com/MinifyX/UwUAuth-Server) | Identity server for a family or small office: OIDC, LDAP, SCIM and pairing with the suite (beta) |
| [UwUStatus](https://github.com/MinifyX/UwUStatus) | Uptime monitoring and status pages, a replacement for Uptime Kuma: many check types, alerts, satellites that check from outside (beta) |
| [UwUDocs](https://github.com/MinifyX/UwUDocs) | Encrypted document server for invoices, doctor's letters and contracts: recognition without AI, search, intake from UwUMail and scanner folders (in the works) |

Downloads, release notes and Nyu: **[uwu.minifyx.de](https://uwu.minifyx.de)**

## 📫 Reach me

- Mail: request@minifyx.de
- Everything else: [link.minifyx.de](https://link.minifyx.de)
