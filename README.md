# 喫茶 kissa

Mein eigenes Linux ([Handbuch](docs/HANDBUCH.md)): Fedora Atomic mit KDE Plasma, gebaut als bootc-Container-Image auf Basis von [Universal Blue Aurora](https://getaurora.dev). Japanischer Paperlook in zwei Teesorten, Maskottchen ist **Hoji**, ein roter Panda.

| Theme | Grundton | Akzent |
|---|---|---|
| **Matcha** (hell) | Washi `#FAF4ED`, Schrift `#575279` (an Rosé Pine Dawn angelehnt) | Matcha `#7A9A4F` |
| **Hojicha** (dunkel) | Hojicha `#2A211C`, Schrift `#EDE3D3` | Sakura `#F0B6C1` |

## Was drin ist

- **Desktop:** KDE Global Themes `org.kissa.matcha` / `org.kissa.hojicha` mit Seitenleiste links + Notch oben, Farbschemata, Hoji-Ladebildschirm nach dem Login
- **Jahreszeiten + Tag/Nacht:** Wallpaper-Pakete `Kissa-fruehling|sommer|herbst|winter` (je Tag = Matcha, Nacht = Hojicha). `kissa mode light|dark|auto` – bei `auto` wechselt ein Benutzer-Timer (`kissa-auto.timer`) nach Sonnenauf- und -untergang (`/usr/libexec/kissa-sun`, Standort per `kissa mode location <lat> <lon>`)
- **Icons:** `kissa-matcha` / `kissa-hojicha` – Papirus, Ordner beim Build auf Matcha-Grün bzw. Sakura-Rosa umgefärbt
- **Klänge:** Soundtheme `kissa` – leise Kalimba-Töne in japanischer Pentatonik und Papiergeräusche (`tools/gen_sounds.py`)
- **Fenster-Raster:** `kissa tile half|focus|center|thirds|grid|stack` schreibt KWin-Kachel-Layouts; Fenster mit Umschalt ziehen
- **Backup:** `kissa backup [now|setup|status|restore]` – restic auf den Windows-Tower (rest-server, append-only). Stündlich, wenn der Tower läuft (`kissa backup every`), sonst weckt kissa ihn per Wake-on-LAN höchstens einmal am Tag (8–20 Uhr) – nur im Heimnetz, der fährt danach selbst wieder herunter. Tower-Einrichtung: `tools/tower/kissa-tower.ps1`. Mit im Backup: der Systemstand (`/etc`-Änderungen, laufendes Image, Flatpak- und brew-Liste) unter `~/.local/state/kissa/system` – das System selbst ist ja das Image
- **Rewind (Zeitreise):** stündliche Btrfs-Snapshots von `/var/home` per snapper (12 Stunden, 7 Tage, 4 Wochen), eingerichtet beim ersten Start von `kissa-snapshots-setup.service`. `kissa rewind [pfad]` holt alte Stände ohne Tower
- **Dotfiles:** `kissa dotfiles` – chezmoi mit privatem GitHub-Repo (`setup`, `save`, `pull`, `status`, `add <datei>`)
- **Fingerabdruck:** `kissa finger [setup|status|off]` – fprintd, prüft zuerst, ob libfprint den Sensor kennt, dann Finger anlernen und per authselect für Login, sudo und Sperrbildschirm einschalten
- **Lokale KI:** `kissa ai [on|off|chat|model|list|status]` – Ollama als Podman-Quadlet (`kissa-ollama`, nur `127.0.0.1:11434`, Intel-Grafik per Vulkan), startet nur auf Wunsch. Kleine Modelle (Standard `qwen3:4b`), `kissa ai tower <ip>` nutzt stattdessen den Tower
- **Umstieg:** `kissa tips [wort]` – Windows → Linux-Spickzettel, im ersten Terminal ein Tipp des Tages
- **Mauszeiger:** eigenes Theme `kissa-cursors` – Pfeil, Pfötchen als Klick-Hand, Matcha-Schale beim Warten
- **Transparenz:** Fenster leicht durchscheinend (aktiv 96 %, inaktiv 88 %), Menüs 90 %, Blur – an/aus mit `kissa glass on|off`
- **Bootsplash:** Plymouth-Theme `kissa` mit Hoji, Laterne und Ladepunkten, inkl. Passwortabfrage für verschlüsselte Platten
- **Login:** SDDM mit Breeze und Hoji-Hintergrund (statt Plasma Login Manager, der keine eigenen Themes kann)
- **Terminal:** Konsole-Profile und -Farben, Starship-Prompt mit Git- und Kubernetes-Kontext, fastfetch mit Pixel-Hoji
- **CLI:** `kissa` (Menü, `status`, `update`, `rollback`, `mode`, `theme`, `tile`, `tips`, `info`, `say`, `box` für Ubuntu/Rocky per distrobox, K8s-Lab mit optionalem Flux) und `pandasay` / `ocha`
- **Apps:** VS Code (RPM), Podman mit Docker-Kompatibilität (`docker`, `docker compose`) + Podman Desktop, LibreOffice, Obsidian, Bitwarden, Zen Browser, Spotify, Pixelorama – Flatpaks installiert `kissa-flatpaks.service` beim Start aus `system_files/usr/share/kissa/flatpaks.list` (Zeile mit `-` davor entfernt eine App, so ist Firefox rausgeflogen)
- **Terminal-Werkzeuge:** uv, gh, neovim, chezmoi, mpv + yt-dlp, cava (in kissa-Farben), plocate, tree, smartmontools, compsize, usbutils
- **Zen Browser:** Standardbrowser. uBlock Origin, Bitwarden, DuckDuckGo als Suche, Telemetrie/Pocket/Werbung aus, strenger Tracking-Schutz (`browser-policies.json`, über die systemconfig-Erweiterung des Flatpaks – prüfen mit `about:policies`)
- **Tools:** starship, gum, kind, kubectl, k9s, OpenTofu, Helm, Flux, STACKIT, glab, JetBrainsMono Nerd Font (gepinnt in `build_files/versions.env`, mit Checksummenprüfung)

## Sicherheit

| Maßnahme | Umsetzung |
|---|---|
| Signierte Updates | Pipeline signiert mit cosign (Schlüssel als Secret `SIGNING_SECRET`, öffentlicher Teil `cosign.pub`). Das Image enthält eine Regel in `/etc/containers/policy.json`, die nur korrekt signierte Images von `ghcr.io/lauzedao/kissa` annimmt. |
| Firewall | Eigene Zone `kissa`: eingehend nur DHCPv6, mDNS und KDE Connect (1714–1764) |
| Kernel | `sysctl`-Härtung in `/usr/lib/sysctl.d/60-kissa-hardening.conf` |
| Dienste | SSH-Server deaktiviert |
| Lieferkette | Actions per Commit-Hash gepinnt (Dependabot hält sie aktuell), Tool-Downloads mit Checksummenprüfung |
| Passwörter | Bitwarden (EU-Server), Browser-Passwortspeicher aus |

Einmalig nach dem ersten Image mit Signaturregel auf geprüfte Updates umstellen:

```bash
sudo bootc switch --enforce-container-sigpolicy ghcr.io/lauzedao/kissa:latest
```

## Pipeline

`build.yml` läuft bei jedem Push auf `main`, täglich um 04:30 UTC und bei Pull Requests (dort nur bauen, testen, scannen):

| Schritt | Was passiert |
|---|---|
| Prüfen | `tools/check.sh`: Shell-Syntax, TOML, JSON, YAML, Plasma-Layout-JS |
| Bauen | `podman build` auf Basis von Aurora |
| Testen | `tests/image-test.sh` läuft im fertigen Image: Programme, Themes, Bootsplash, Login, Signaturregel, Firewall, Dienste. Schlägt ein Test fehl, wird nichts veröffentlicht. |
| Veröffentlichen | Push nach GHCR, Signatur mit cosign, Signaturprüfung wie auf dem Laptop |
| SBOM | Stückliste aller Pakete (syft, SPDX-JSON), signiert als Attestation am Image und als Artefakt `sbom` |
| Schwachstellen | trivy scannt das Dateisystem (HIGH/CRITICAL mit verfügbarem Fix), Ergebnisse unter *Security → Code scanning* |
| Änderungsprotokoll | Paketliste (`rpm -qa`) im Vergleich zum letzten erfolgreichen Build: neu, aktualisiert, entfernt – in der Zusammenfassung des Laufs |

SBOM, Scan und Änderungsprotokoll berichten nur, sie blockieren kein Update.

Signierte SBOM prüfen:

```bash
cosign verify-attestation --insecure-ignore-tlog=true --key cosign.pub --type spdxjson ghcr.io/lauzedao/kissa:latest > /dev/null
```

**Eigenes ISO:** `iso.yml` (manuell unter *Actions → iso kissa → Run workflow*) prüft die Signatur des aktuellen Images und baut daraus mit bootc-image-builder ein Installer-ISO (`disk_config/iso.toml`). Download als Artefakt `kissa-iso`, 3 Tage verfügbar. Nach der Installation zeigt das System direkt auf `ghcr.io/lauzedao/kissa` – mit Signaturprüfung.

## Aufbau

```
Containerfile              Basis-Image + Build-Ablauf
build_files/build.sh       Pakete, Tools, SDDM, Bootsplash, initramfs
build_files/versions.env   gepinnte Tool-Versionen
system_files/              wird 1:1 nach / ins Image kopiert
tests/image-test.sh        Rauchtest im fertigen Image (Pipeline)
disk_config/iso.toml       Installer-ISO (bootc-image-builder)
tools/                     Generatoren für Wallpaper, Pixel-Hoji, KDE-Farben, Bootsplash-Assets
assets/                    gerenderter Hoji, Design-Entwurf
```

## Bauen und testen

```bash
podman build -t localhost/kissa:dev .
```

Wechsel eines bestehenden Fedora-Atomic-/Aurora-Systems auf kissa:

```bash
sudo bootc switch ghcr.io/lauzedao/kissa:latest
systemctl reboot
```

Nach dem ersten Login richtet `kissa setup` Terminal, Prompt und Theme automatisch ein.

## Assets neu erzeugen

```bash
python tools/gen_wallpaper.py <ordner>        # SVGs: Wallpaper + freigestellter Hoji (im Browser zu PNG rendern)
python tools/render_wallpapers.py <ordner> system_files/usr/share/wallpapers   # Jahreszeiten-SVGs zu JPG-Paketen (Edge/Chromium headless)
python tools/gen_sounds.py system_files/usr/share/sounds/kissa
python tools/sprite.py <ordner>               # Pixel-Hoji fürs Terminal (.ansi)
python tools/gen_kde_colors.py system_files/usr/share/color-schemes
python tools/gen_cursors.py system_files/usr/share/icons/kissa-cursors
python tools/gen_lookandfeel.py system_files/usr/share/plasma/look-and-feel
python tools/gen_plymouth.py assets/hoji-hojicha.png system_files/usr/share/plymouth/themes/kissa
```

## Stand

- [x] Design, Wallpaper, CLI, KDE-Farben, Bootsplash, Login
- [x] GitHub-Repo + Actions (Build, Test, cosign-Signatur, SBOM, Scan, Push nach GHCR)
- [x] Zen, KI (Ollama), Rewind (Snapshots), Dotfiles, Fingerabdruck, englische Befehle
- [ ] Installation auf dem Laptop

Einrichtung auf einem neuen Laptop, Alltag, Stolperfallen und alle offenen Punkte: **[docs/HANDBUCH.md](docs/HANDBUCH.md)**
