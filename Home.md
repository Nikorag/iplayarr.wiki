# 🧠 Welcome to the iPlayarr Wiki

> Your personal DVR for BBC iPlayer – built for seamless Sonarr/Radarr integration.

<img src="https://raw.githubusercontent.com/Nikorag/iplayarr/refs/heads/main/frontend/public/iplayarr.png" alt="Description" width="45" style="margin-right: 1rem;">

---

## 📚 About

**iPlayarr** is a bridge between the BBC iPlayer and automation tools like **Sonarr** and **Radarr**, functioning as both a **Newznab-compatible indexer** and a **SABnzbd-compatible download client**.

It uses `get_iplayer` under the hood to search and download content, allowing fully automated workflows for BBC content without relying on torrents or Usenet.

---

## 🚀 Key Features

- 🔎 Search and index iPlayer content through Sonarr/Radarr.
- ⬇️ Download content automatically using SABnzbd-compatible behavior.
- 🗂️ Handles full media lifecycle: search → download → move.
- 🧩 Native web interface for settings, logs, and management.
- 🔐 Secure with API key authentication.
- 🐳 Docker-ready with built-in Redis (or bring your own).

---

## 🧰 Quick Links

- 📥 [Installation & Setup](./Installation)
- 🌐 [Using the Web UI](./Web-Interface)
- 🤖 [Integrating with Sonarr/Radarr](./Sonarr-Radarr-Setup)
- 🧪 [Environment Variables](./Environment-Variables)
- 🧱 [Architecture Overview](./Architecture)
- 🐞 [Troubleshooting & FAQ](./Troubleshooting)
- 📸 [Screenshots](./Screenshots)
- 🔒 [Security Considerations](./Security)
- 💬 [Join our Discord](https://discord.com/channels/1359619754456907856)

---

## 🐳 TL;DR: Docker Example

```bash
docker run -d --name iplayarr \
  -v ./cache:/data \
  -v ./config:/config \
  -v /path/to/incomplete:/incomplete \
  -v /path/to/complete:/complete \
  --env-file=env-file \
  -p 4404:4404 \
  nikorag/iplayarr:latest
```

## 🤝 Contributing

Want to improve iPlayarr or file a bug report? Head over to:
* [Code Repository](https://github.com/Nikorag/iplayarr)
* [Issues](https://github.com/Nikorag/iplayarr/issues)
* [Pull Requests](https://github.com/Nikorag/iplayarr/pulls)

## 💡 Why Use iPlayarr?

BBC iPlayer has great content, but limited automation options. iPlayarr makes it easy to search, download, and organize shows and movies using tools you already love—without sketchy sources or complicated scripts.

## 🧠 Fun Fact

The name "iPlayarr" is a play on “iPlayer” + “Sonarr/Radarr” — merging the best of both worlds.

Ready to dive in? Start with the Installation & Setup page!