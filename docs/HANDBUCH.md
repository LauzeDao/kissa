# 喫茶 kissa – Handbuch

Alles, was man für den Alltag mit kissa, für einen neuen Laptop und für die nächsten Schritte wissen muss.
Was im Image steckt und wie die Pipeline arbeitet, steht in der [README](../README.md).

- [Wie kissa funktioniert (in 5 Sätzen)](#wie-kissa-funktioniert-in-5-sätzen)
- [Neuer Laptop: Einrichtung Schritt für Schritt](#neuer-laptop-einrichtung-schritt-für-schritt)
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
5. Deine Daten (`/home`) und Einstellungen (`/etc`) bleiben bei Updates erhalten. Gesichert werden sie dreifach: stündliche Snapshots (`kissa rewind`), tägliches Backup auf den Tower (`kissa backup`), Dotfiles in Git (`kissa dotfiles`).

---

## Neuer Laptop: Einrichtung Schritt für Schritt

### 0. Vorher (am alten Rechner bzw. vor dem Wechsel)

- [ ] In **Bitwarden** liegen: Backup-Schlüssel (Notiz „kissa backup“), Tower-Passwort für den rest-server, GitHub-Zugang.
- [ ] Letztes Backup frisch: `kissa backup now`, Dotfiles hochgeladen: `kissa dotfiles save`.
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

### 4. Erster Login – passiert von allein

- `kissa setup` läuft automatisch: Theme, Terminal, Prompt, Fenster-Raster, Transparenz.
- Im Hintergrund installiert `kissa-flatpaks.service` die Apps (Zen, Obsidian, Bitwarden, Spotify …). **Braucht Internet und ein paar Minuten** – Fortschritt: `journalctl -fu kissa-flatpaks`.
- `kissa-snapshots-setup.service` richtet die stündlichen Snapshots ein.
- Wenige Minuten nach den Flatpaks wird **Zen Standardbrowser** (über den 10-Minuten-Timer).

### 5. Persönliche Einrichtung (einmalig, in dieser Reihenfolge)

```bash
kissa mode location 53.55 9.99    # Standort für Hell/Dunkel nach Sonnenstand (Beispiel Hamburg)
gh auth login                     # GitHub: HTTPS, „Authenticate Git“ mit Ja
kissa dotfiles setup https://github.com/LauzeDao/dotfiles.git   # vorhandene Dotfiles holen
                                  # (beim allerersten Mal ohne URL: legt das Repo neu an)
kissa backup setup                # Tower-IP/MAC + Passwort; „schon ein Backup?“ → Ja, Schlüssel aus Bitwarden
kissa finger                      # nur wenn der Sensor unterstützt wird
kissa ai model                    # Sprachmodell wählen und laden (mehrere GB)
```

Bitwarden-Erweiterung in Zen anmelden (EU-Server: `vault.bitwarden.eu`), Bitwarden-App ebenso.

Daten vom Tower zurückholen: `kissa backup restore ~/Dokumente` → landet in `~/kissa-wiederhergestellt/`, von dort zurückkopieren.

---

## Nach der Einrichtung prüfen

| Was | Wie | Erwartet |
|---|---|---|
| Richtiges Image | `kissa status` | Läuft: `ghcr.io/lauzedao/kissa:latest` |
| Apps da | `flatpak list --app` | Zen, Obsidian, Bitwarden, Spotify, Pixelorama, LibreOffice, Podman Desktop – **kein** Firefox |
| Browser-Vorgaben | in Zen `about:policies` | Status „Aktiv“, uBlock + Bitwarden installiert, Suche DuckDuckGo |
| Snapshots | `kissa rewind` | Liste mit mindestens einem Stand |
| Backup | `kissa backup status` | Letztes Backup mit Datum |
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
| `kissa rewind [pfad]` | Alte Stände aus den stündlichen Snapshots holen – ohne Tower |
| `kissa dotfiles save\|pull\|status\|add <datei>` | Einstellungen in Git sichern / holen |
| `kissa finger setup\|status\|off` | Fingerabdruck |
| `kissa ai on\|off\|chat\|model\|list\|status` | Lokale Sprachmodelle (API für Editoren: `http://127.0.0.1:11434`) |
| `kissa ai tower <ip>` / `kissa ai tower off` | KI auf dem Tower statt lokal |
| `kissa box ubuntu\|rocky\|fedora` | Anderes Linux im Terminal |
| `kissa lab up [gitops]` / `kissa lab down` | Lokaler Kubernetes-Cluster (kind, optional Flux) |
| `kissa tips [wort]` | Windows → Linux-Spickzettel |
| `kissa info` / `kissa say <text>` | fastfetch / Hoji sagt etwas |

Automatisch im Hintergrund: Hell/Dunkel und Jahreszeiten-Wallpaper (alle 10 Min.), Backup-Prüfung (stündlich, Sicherung 1× am Tag im Heimnetz), Snapshots (stündlich), Image-Updates (Aurora-Updater `uupd`).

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
- Nicht im Backup: Caches, Container-Images, VMs, Ollama-Modelle (alles neu ladbar), siehe `backup-exclude.txt`.
- Der Systemstand (`/etc`-Änderungen, Image, App-Listen) liegt vor jedem Backup in `~/.local/state/kissa/system`.
- Snapshots (`kissa rewind`) liegen auf **derselben Platte** – schützen vor „versehentlich gelöscht“, nicht vor Plattentod oder Diebstahl. Dafür ist der Tower da.

**Geheimnisse**
- Passwörter für Tower und Backup liegen im KDE-Schlüsselbund (`secret-tool`), nicht in Dateien. `~/.config/kissa/backup.conf` enthält nur IP/MAC und darf in die Dotfiles.
- Keine privaten SSH-Schlüssel in die Dotfiles – nur `~/.ssh/config`.

**Befehlsnamen**
- Seit Dezember 2026 sind die kissa-Befehle englisch. Ältere gespeicherte Werte (`hell`, `dunkel`, `zeit`) versteht kissa weiter.

**Browser**
- Firefox wurde durch Zen ersetzt. Alte Firefox-Daten liegen noch in `~/.var/app/org.mozilla.firefox` (Lesezeichen-Export: dort `places.sqlite`, oder Firefox kurz neu installieren und exportieren).

**KI**
- Der Laptop schafft kleine Modelle (3–4 Mrd. Parameter). Ollama läuft nur nach `kissa ai on`/`chat` und hält Modelle 10 Minuten im Speicher – danach ist der RAM wieder frei. `kissa ai off` beendet sofort.

---

## Wenn etwas klemmt

| Problem | Erste Hilfe |
|---|---|
| Nach Update startet etwas nicht richtig | `kissa rollback`, neu starten. Im Boot-Menü (GRUB) lässt sich auch direkt der ältere Eintrag wählen |
| Apps fehlen | `systemctl status kissa-flatpaks` · `journalctl -u kissa-flatpaks` · neu anstoßen: `sudo systemctl restart kissa-flatpaks` |
| Backup läuft nicht | `kissa backup status`, Log: `~/.local/state/kissa/backup.log` |
| Snapshots fehlen | `journalctl -b -u kissa-snapshots-setup` (Btrfs? `/var/home` eigenes Subvolume?) |
| KI startet nicht | `journalctl --user -u kissa-ollama` |
| Theme/Farben schief | `kissa theme matcha` bzw. `hojicha`, Leiste kaputt: `kissa layout` |
| Prompt kaputt | Wird beim nächsten Terminal automatisch repariert (alte Datei liegt daneben) |
| Ersteinrichtung nochmal | `kissa setup` (setzt auch das Leisten-Layout zurück) |
| Pipeline rot | GitHub → Actions → Lauf öffnen. Der Laptop bekommt nur grüne, signierte Images – es passiert also nichts |

---

## Offene Punkte

**Auf echter Hardware prüfen** (nach der Installation)
- [ ] Fingerabdrucksensor: vermutlich Synaptics `06cb:00e9`, Unterstützung durch libfprint unklar. Wenn nicht unterstützt: `kissa finger` meldet das sauber, Feature bleibt einfach ungenutzt.
- [ ] Zen liest die Vorgaben (`about:policies`) – Weg über die systemconfig-Erweiterung ist aus dem Flathub-Manifest abgeleitet, noch nicht live getestet.
- [ ] Ollama über Vulkan auf der Iris Xe – experimentell, sonst CPU. Geschwindigkeit der Modelle vergleichen, Standardmodell ggf. ändern.
- [ ] Snapshots: Ist `/var/home` nach der Installation ein eigenes Btrfs-Subvolume?
- [ ] fastfetch, starship und kissa-CLI auf echter Hardware durchklicken.

**Noch zu bauen / zu entscheiden**
- [ ] **Externes Backup** (3-2-1-Regel: zweite Kopie außer Haus). Anbieter wählen (EU, z. B. Hetzner Storage Box), dann `kissa backup` um ein zweites restic-Ziel erweitern.
- [ ] **Renovate** für `build_files/versions.env` (Actions hält Dependabot schon aktuell).
- [ ] **KI auf dem Tower** (RTX 3090): Ollama dort einrichten → `kissa ai tower <ip>`. Gehört zur geplanten Self-Hosting-Plattform.
- [ ] Ollama-Version in `versions.env` regelmäßig mitziehen (läuft erst mit Renovate automatisch).

**Vielleicht später**
- [ ] LazyVim-Konfiguration für neovim (erst vim-Grundlagen: `vimtutor`).
- [ ] `spotify_player` (Spotify im Terminal, `brew install spotify_player`) im kissa-Theme.
- [ ] herdr (Terminal-Multiplexer für Agenten) anschauen – Vorschlag eines Kollegen, noch nicht geprüft.
- [ ] Vesktop (Discord) und Planify (Aufgaben), falls gebraucht → nur Zeile in `flatpaks.list`.

**Bewusst nicht übernommen** (aus der Sway-Liste eines Kollegen): fuzzel, dunst, swaylock, grim/slurp, cliphist, matugen, greetd, waybar/quickshell, kitty/alacritty, bluetuith, tiny-dfr – KDE bringt für all das schon etwas mit, bzw. es passt nicht zu den festen Matcha/Hojicha-Farben oder zum SDDM-Login.
