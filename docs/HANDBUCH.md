# 喫茶 kissa – Handbuch

Alles, was man für den Alltag mit kissa, für einen neuen Laptop und für die nächsten Schritte wissen muss.
Was im Image steckt und wie die Pipeline arbeitet, steht in der [README](../README.md).

- [Wie kissa funktioniert (in 5 Sätzen)](#wie-kissa-funktioniert-in-5-sätzen)
- [Neuer Laptop: Einrichtung Schritt für Schritt](#neuer-laptop-einrichtung-schritt-für-schritt)
- [Backup-Ziel: der Tower](#backup-ziel-der-tower)
- [Nach der Einrichtung prüfen](#nach-der-einrichtung-prüfen)
- [Befehle im Alltag](#befehle-im-alltag)
- [Hinweise und Stolperfallen](#hinweise-und-stolperfallen)
- [Wenn etwas klemmt](#wenn-etwas-klemmt)
- [Offene Punkte](#offene-punkte)

---

## Wie kissa funktioniert (in 5 Sätzen)

1. Das ganze Betriebssystem ist ein **Container-Image** (`ghcr.io/lauzedao/kissa`), gebaut aus diesem Repo von GitHub Actions – bei jedem Push und täglich.
2. Der Laptop holt sich das Image mit `kissa update`; aktiv wird es beim **nächsten Neustart**. Das alte Image bleibt daneben liegen → `kissa rollback`.
3. `/usr` ist schreibgeschützt. Eigene Änderungen am System gehören **ins Repo**, nicht per Hand auf den Laptop.
4. Apps kommen als **Flatpak** (Liste: `system_files/usr/share/kissa/flatpaks.list`), Kommandozeilen-Kleinkram per **brew**, ganze andere Linuxe per **distrobox** (`kissa box`).
5. Deine Daten (`/home`) und Einstellungen (`/etc`) bleiben bei Updates erhalten. Gesichert werden sie dreifach: stündliche Snapshots (`kissa rewind`, gleiche Platte), tägliches Backup auf den Windows-Tower (`kissa backup`), Dotfiles in Git (`kissa dotfiles`).

---

## Neuer Laptop: Einrichtung Schritt für Schritt

Ausgangslage: **nackter Laptop**, kissa kommt frisch drauf. Es gibt noch nichts zurückzuholen. Als Backup-Ziel dient der Windows-Tower zu Hause.

### 0. Vorher

- [ ] Wichtige Daten vom Laptop woanders sichern (die Installation löscht die ganze Platte).
- [ ] **Tower vorbereiten** – siehe [Backup-Ziel: der Tower](#backup-ziel-der-tower).
- [ ] **Bitwarden** ist eingerichtet (dort landen LUKS-Passwort und später weitere Schlüssel), GitHub-Zugang ist griffbereit.
- [ ] **Fingerabdrucksensor prüfen** (geht auch vom Live-Stick): `lsusb | grep -i 06cb` → ID notieren und mit der [libfprint-Liste](https://fprint.freedesktop.org/supported-devices.html) abgleichen.

### 1. Installationsmedium

Zwei Wege – **A ist einfacher**:

| | Weg A: kissa-ISO | Weg B: Aurora-ISO + Wechsel |
|---|---|---|
| Woher | GitHub → *Actions → iso kissa → Run workflow*, danach Artefakt `kissa-iso` laden (nur 3 Tage verfügbar) | [getaurora.dev](https://getaurora.dev), Variante für Intel/AMD-Grafik |
| Ergebnis | Installiert direkt kissa, Signaturprüfung ist schon an | Installiert Aurora, dann Schritt 3 |

USB-Stick (≥ 16 GB) mit **Fedora Media Writer** oder **Ventoy** beschreiben.

### 2. Installieren

- BIOS (HP: beim Start **F10**): vom USB-Stick starten. Secure Boot darf an bleiben.
- Im Installer:
  - **Ganze Platte**, Dateisystem **Btrfs** (Standard – wichtig für `kissa rewind`).
  - **Verschlüsselung (LUKS) einschalten** – Laptop. Passwort in Bitwarden.
  - Benutzer anlegen und **Administrator** ankreuzen (Gruppe `wheel` – brauchen sudo und `kissa rewind`).
- Kommt nach dem ersten Neustart ein blauer Bildschirm **„MOK management“**: *Enroll MOK* → *Continue* → Passwort `universalblue`. Das ist der Secure-Boot-Schlüssel von Universal Blue (Kernel-Module).

### 3. Nur Weg B: auf kissa wechseln

```bash
sudo bootc switch ghcr.io/lauzedao/kissa:latest
systemctl reboot
# nach dem Neustart: ab jetzt nur noch signierte Images annehmen
sudo bootc switch --enforce-container-sigpolicy ghcr.io/lauzedao/kissa:latest
```

Das Image ist öffentlich, ein Login bei ghcr.io ist nicht nötig.

### Backup-Ziel: der Tower

Einmalig am Windows-Tower (er muss **per LAN-Kabel** am Router hängen):

1. Repo-Datei `tools/tower/kissa-tower.ps1` auf den Tower kopieren.
2. PowerShell **als Administrator** öffnen, in den Ordner wechseln:
   ```powershell
   Set-ExecutionPolicy -Scope Process Bypass
   .\kissa-tower.ps1                         # Backups nach D:\kissa-backup (ohne D: nach C:\)
   .\kissa-tower.ps1 -BackupPfad E:\backup   # oder eigener Ort
   ```
   Das Skript lädt den restic rest-server (Checksumme geprüft), richtet ihn als Dienst ein (läuft ohne Anmeldung, nur hinzufügen, nichts löschen), öffnet Port 8000 nur fürs Heimnetz, schaltet Wake-on-LAN an der Netzwerkkarte ein und Windows-Schnellstart aus. Wurde der Tower nur fürs Backup geweckt, fährt er danach von selbst wieder herunter.
3. Am Ende zeigt es **IP, MAC, Benutzer und Passwort** – für `kissa backup setup` auf dem Laptop. Passwort in Bitwarden.
4. **Wake-on-LAN im BIOS/UEFI** des Towers einschalten (heißt je nach Board „Wake on LAN“, „Power On By PCI-E“ o. ä.) – das kann das Skript nicht.
5. Im Router dem Tower eine **feste IP** geben (DHCP-Reservierung), sonst findet ihn der Laptop irgendwann nicht mehr.

Ablauf danach – zwei Stufen, nur im Heimnetz und nicht bei Akku unter 30 %:
- **Tower läuft** (z. B. weil du am PC sitzt): Backup **jede Stunde** – kostet nichts extra. Abstand ändern: `kissa backup every 1h|3h|6h|12h|24h`.
- **Tower schläft**: Der Laptop weckt ihn **höchstens einmal am Tag** (wenn das letzte Backup 24 h her ist, 8–20 Uhr). Danach fährt der Tower von selbst wieder herunter.

**Wie die Daten rüberkommen:** restic auf dem Laptop liest `~`, zerlegt die Dateien in Stücke, lässt bekannte Stücke weg (nur Änderungen gehen raus), **verschlüsselt** alles mit dem Backup-Schlüssel und schickt es per HTTP über das Heimnetz an den rest-server auf dem Tower (Port 8000, Benutzer + Passwort). Der legt nur verschlüsselte Pakete in den Backup-Ordner – auf dem Tower ist davon nichts lesbar.

### 4. Erster Login – passiert von allein

- `kissa setup` läuft automatisch: Theme, Terminal, Prompt, Fenster-Raster, Transparenz.
- Im Hintergrund installiert `kissa-flatpaks.service` die Apps (Zen, Obsidian, Bitwarden, Spotify …). **Braucht Internet und ein paar Minuten** – Fortschritt: `journalctl -fu kissa-flatpaks`.
- `kissa-snapshots-setup.service` richtet die stündlichen Snapshots ein.
- Wenige Minuten nach den Flatpaks wird **Zen Standardbrowser** (über den 10-Minuten-Timer).

### 5. Persönliche Einrichtung (einmalig, in dieser Reihenfolge)

```bash
kissa mode location 53.55 9.99    # Standort für Hell/Dunkel nach Sonnenstand (Beispiel Hamburg)
gh auth login                     # GitHub: HTTPS, „Authenticate Git“ mit Ja
kissa dotfiles setup               # legt das private Repo „dotfiles“ auf GitHub an und lädt den ersten Stand hoch
kissa backup setup                # Tower-IP, MAC, Passwort; „schon ein Backup?“ → Nein; Schlüssel in Bitwarden speichern
kissa finger                      # nur wenn der Sensor unterstützt wird
kissa ai model                    # Sprachmodell wählen und laden (mehrere GB)
```

Bitwarden-Erweiterung in Zen anmelden (EU-Server: `vault.bitwarden.eu`), Bitwarden-App ebenso.

`kissa ai tower` erst, wenn auf dem Tower Ollama läuft (siehe Offene Punkte).

**Später auf einem weiteren Laptop** (nicht beim ersten Mal): `kissa dotfiles setup https://github.com/LauzeDao/dotfiles.git` holt die Einstellungen zurück.

---

## Nach der Einrichtung prüfen

| Was | Wie | Erwartet |
|---|---|---|
| Richtiges Image | `kissa status` | Läuft: `ghcr.io/lauzedao/kissa:latest` |
| Apps da | `flatpak list --app` | Zen, Obsidian, Bitwarden, Spotify, Pixelorama, LibreOffice, Podman Desktop – **kein** Firefox |
| Browser-Vorgaben | in Zen `about:policies` | Status „Aktiv“, uBlock + Bitwarden installiert, Suche DuckDuckGo |
| Snapshots | `kissa rewind` | Liste mit mindestens einem Stand |
| Fingerabdruck | `kissa finger status` | Finger gespeichert, „für Login und sudo aktiv“ |
| KI | `kissa ai chat` | Antwortet. `kissa ai status` zeigt, ob GPU oder CPU rechnet |
| Firewall | `sudo firewall-cmd --get-default-zone` | `kissa` |

---

## Befehle im Alltag

`kissa` ohne alles öffnet ein Menü. `kissa help` zeigt alle Befehle.

| Befehl | Wofür |
|---|---|
| `kissa update` / `kissa rollback` | Neues Image holen (aktiv nach Neustart) / zurück zum vorherigen |
| `kissa status` | Welches Image läuft, welches ist vorgemerkt |
| `kissa mode light\|dark\|auto` | Hell (Matcha), dunkel (Hojicha) oder nach Sonnenstand |
| `kissa theme matcha\|hojicha` | Theme direkt setzen |
| `kissa tile half\|focus\|center\|thirds\|grid\|stack` | Fenster-Raster, dann Fenster mit **Umschalt** ziehen |
| `kissa glass on\|off` | Leichte Transparenz |
| `kissa backup now\|status\|restore [pfad]` | Backup auf den Tower (weckt ihn per Wake-on-LAN) |
| `kissa backup every 1h\|3h\|6h\|12h\|24h` | Wie oft gesichert wird, wenn der Tower läuft |
| `kissa rewind [pfad]` | Alte Stände aus den stündlichen Snapshots holen |
| `kissa dotfiles save\|pull\|status\|add <datei>` | Einstellungen in Git sichern / holen |
| `kissa finger setup\|status\|off` | Fingerabdruck |
| `kissa ai on\|off\|chat\|model\|list\|status` | Lokale Sprachmodelle (API für Editoren: `http://127.0.0.1:11434`) |
| `kissa ai tower <ip>` / `kissa ai tower off` | KI auf dem Tower statt lokal |
| `kissa box ubuntu\|rocky\|fedora` | Anderes Linux im Terminal |
| `kissa lab up [gitops]` / `kissa lab down` | Lokaler Kubernetes-Cluster (kind, optional Flux) |
| `kissa tips [wort]` | Windows → Linux-Spickzettel |
| `kissa info` / `kissa say <text>` | fastfetch / Hoji sagt etwas |

Automatisch im Hintergrund: Hell/Dunkel und Jahreszeiten-Wallpaper (alle 10 Min.), Backup (stündlich, wenn der Tower läuft; sonst 1× am Tag mit Wecken – nur im Heimnetz), Snapshots (stündlich), Image-Updates (Aurora-Updater `uupd`).

---

## Hinweise und Stolperfallen

**System ändern**
- Neue App → Zeile in `flatpaks.list`. App loswerden → Zeile mit `-` davor (z. B. `-org.mozilla.firefox`).
- Neues Systempaket → `build_files/build.sh`, Tool-Versionen → `build_files/versions.env`. Danach pushen, Pipeline abwarten, `kissa update`.
- **Kein `rpm-ostree install`** auf dem Laptop – verträgt sich schlecht mit den Image-Updates. Stattdessen: Image, Flatpak, `brew install` oder `kissa box`.
- Schnell lokal ausprobieren: `podman build -t localhost/kissa:dev .` und in einer VM testen.

**Backup und Daten**
- Der **Backup-Schlüssel** existiert nur im Schlüsselbund und in Bitwarden. Ohne ihn ist das Backup verloren.
- Der Tower nimmt nur hinzu (append-only), löschen kann der Laptop dort nichts – Schutz gegen Ransomware. Alte Stände aufräumen geht nur am Tower selbst.
- Gesichert wird nur **zu Hause**. Die Verbindung ist HTTP im Heimnetz: Die Daten sind durch restic verschlüsselt, das rest-server-Passwort selbst geht aber unverschlüsselt durchs LAN – deshalb ist Port 8000 am Tower nur fürs Heimnetz offen. Unterwegs zählt kissa mit und erinnert nach 7 Tagen ohne Backup.
- Nicht im Backup: Caches, Container-Images, VMs, Ollama-Modelle (alles neu ladbar), siehe `backup-exclude.txt`.
- Der Systemstand (`/etc`-Änderungen, Image, App-Listen) liegt vor jedem Backup in `~/.local/state/kissa/system`. Das System selbst ist das Image und muss nicht gesichert werden.
- Snapshots (`kissa rewind`) liegen auf **derselben Platte** – schützen vor „versehentlich gelöscht“, nicht vor Plattentod oder Diebstahl. Dafür ist der Tower da.

**Geheimnisse**
- Passwörter für Tower und Backup liegen im KDE-Schlüsselbund (`secret-tool`), nicht in Dateien. `~/.config/kissa/backup.conf` enthält nur IP/MAC und darf in die Dotfiles.
- Keine privaten SSH-Schlüssel in die Dotfiles – nur `~/.ssh/config`.

**Befehlsnamen**
- Seit Dezember 2026 sind die kissa-Befehle englisch. Ältere gespeicherte Werte (`hell`, `dunkel`, `zeit`) versteht kissa weiter.

**Browser**
- Standardbrowser ist Zen, Firefox ist nicht installiert. Erweiterungen und Datenschutz-Vorgaben kommen zentral aus `browser-policies.json`.

**KI**
- Der Laptop schafft kleine Modelle (3–4 Mrd. Parameter). Ollama läuft nur nach `kissa ai on`/`chat` und hält Modelle 10 Minuten im Speicher – danach ist der RAM wieder frei. `kissa ai off` beendet sofort.

---

## Wenn etwas klemmt

| Problem | Erste Hilfe |
|---|---|
| Backup läuft nicht | `kissa backup status`, Log: `~/.local/state/kissa/backup.log`. Tower wacht nicht auf → WoL im BIOS? Kabel? Feste IP? |
| Nach Update startet etwas nicht richtig | `kissa rollback`, neu starten. Im Boot-Menü (GRUB) lässt sich auch direkt der ältere Eintrag wählen |
| Apps fehlen | `systemctl status kissa-flatpaks` · `journalctl -u kissa-flatpaks` · neu anstoßen: `sudo systemctl restart kissa-flatpaks` |
| Snapshots fehlen | `journalctl -b -u kissa-snapshots-setup` (Btrfs? `/var/home` eigenes Subvolume?) |
| KI startet nicht | `journalctl --user -u kissa-ollama` |
| Theme/Farben schief | `kissa theme matcha` bzw. `hojicha`, Leiste kaputt: `kissa layout` |
| Prompt kaputt | Wird beim nächsten Terminal automatisch repariert (alte Datei liegt daneben) |
| Ersteinrichtung nochmal | `kissa setup` (setzt auch das Leisten-Layout zurück) |
| Pipeline rot | GitHub → Actions → Lauf öffnen. Der Laptop bekommt nur grüne, signierte Images – es passiert also nichts |

---

## Offene Punkte

**Auf echter Hardware prüfen** (nach der Installation)
- [ ] Tower: erstes Backup, Wecken per Wake-on-LAN und Auto-Shutdown einmal live durchspielen.
- [ ] Fingerabdrucksensor: vermutlich Synaptics `06cb:00e9`, Unterstützung durch libfprint unklar. Wenn nicht unterstützt: `kissa finger` meldet das sauber, Feature bleibt einfach ungenutzt.
- [ ] Zen liest die Vorgaben (`about:policies`) – Weg über die systemconfig-Erweiterung ist aus dem Flathub-Manifest abgeleitet, noch nicht live getestet.
- [ ] Ollama über Vulkan auf der Iris Xe – experimentell, sonst CPU. Geschwindigkeit der Modelle vergleichen, Standardmodell ggf. ändern.
- [ ] Snapshots: Ist `/var/home` nach der Installation ein eigenes Btrfs-Subvolume?
- [ ] fastfetch, starship und kissa-CLI auf echter Hardware durchklicken.

**Noch zu bauen / zu entscheiden**
- [ ] **Zweite Backup-Kopie außer Haus** (3-2-1-Regel – Tower und Laptop stehen in derselben Wohnung). Z. B. Hetzner Storage Box als zweites restic-Ziel.
- [ ] **Renovate** für `build_files/versions.env` (Actions hält Dependabot schon aktuell).
- [ ] **KI auf dem Tower** (RTX 3090): Ollama dort einrichten → `kissa ai tower <ip>`. Gehört zur geplanten Self-Hosting-Plattform.
- [ ] Ollama-Version in `versions.env` regelmäßig mitziehen (läuft erst mit Renovate automatisch).

**Vielleicht später**
- [ ] LazyVim-Konfiguration für neovim (erst vim-Grundlagen: `vimtutor`).
- [ ] `spotify_player` (Spotify im Terminal, `brew install spotify_player`) im kissa-Theme.
- [ ] herdr (Terminal-Multiplexer für Agenten) anschauen – Vorschlag eines Kollegen, noch nicht geprüft.
- [ ] Vesktop (Discord) und Planify (Aufgaben), falls gebraucht → nur Zeile in `flatpaks.list`.

**Bewusst nicht übernommen** (aus der Sway-Liste eines Kollegen): fuzzel, dunst, swaylock, grim/slurp, cliphist, matugen, greetd, waybar/quickshell, kitty/alacritty, bluetuith, tiny-dfr – KDE bringt für all das schon etwas mit, bzw. es passt nicht zu den festen Matcha/Hojicha-Farben oder zum SDDM-Login.
