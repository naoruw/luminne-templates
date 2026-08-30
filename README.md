# Luminne Templates

<div align="center">

![Luminne](https://capsule-render.vercel.app/api?type=waving&height=120&section=header&text=Luminne%20Templates&fontSize=38&fontColor=ffffff&color=000000&animation=fadeIn)

**Template gallery for [Luminne](https://github.com/naoruw) — girly • minimal • sharp**

</div>

---

Templates are organized like BetterDiscord themes — each folder contains a preview, info and assets.

```
templates/
├── terminal/
│   ├── preview.png      # how the Rich Presence looks
│   ├── info.json        # name, author, description, details, files, templates, assets
│   └── assets/
│       ├── terminal.png
│       └── parrot.png
├── ida/
│   ├── preview.png
│   ├── info.json
│   └── assets/idapro.png
├── c2/
└── maltego/
```

### Available templates

| Template | Description | Author |
|---|---|---|
| **Terminal** | Red Team Ops — terminal + parrot, ParrotOS vibes | naoruw |
| **IDA Pro** | Malware Dev — reverse engineering | naoruw |
| **C2 Framework** | C2 — teamserver, beacons & pivots | naoruw |
| **Maltego** | OSINT Recon — transforms & entities | naoruw |

Each `info.json`:

```json
{
  "name": "Terminal",
  "author": "naoruw",
  "description": "Red Team Ops — terminal + parrot",
  "details": "Red Team Ops",
  "large_image": "terminal",
  "large_text": "zoulp on tt",
  "small_image": "parrot",
  "files": ["exploit.py", "pivot.py", "..."],
  "templates": ["Exploiting {file}", "Pivoting via {file}"],
  "assets": ["terminal.png", "parrot.png"]
}
```

- `large_image` / `small_image` are keys uploaded to the Discord Developer Portal (Art Assets)
- `details` is the Rich Presence top line — Luminne will prompt if you want to change it on download
- `assets/` contains the images to upload to the Portal

### Usage with Luminne

1. Open Luminne → Rich Presence → Templates
2. Choose a card (preview, author, description)
3. Download — if logged in, Luminne can auto-create the Discord application and upload `assets/` for you (requires user token, shows ban-risk warning)
4. Otherwise create the app manually at https://discord.com/developers/applications and upload assets from the template folder

---

<div align="center">

<sub>Made with ♡ by naoruw for Luminne</sub>

</div>
