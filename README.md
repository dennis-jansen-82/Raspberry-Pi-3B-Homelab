# Homelab auf dem Raspberry Pi 3B – Von Leer bis Dashboard

Pragmatisches, extrem ressourcenschonendes Homelab-Setup auf einem **Raspberry Pi 3B (1 GB RAM)** – dokumentiert für andere Einsteiger und für mein zukünftiges Ich, falls der Pi mal komplett neu aufgesetzt wird.

> **Motto:** Lieber schlank, verständlich und wartbar als over-engineered.

## Übersicht & Ressourcenverbrauch

Auf einem einzelnen Raspberry Pi 3B laufen dauerhaft und stabil:

* **Pi-hole** – Netzwerkweiter DNS-Werbeblocker
* **Unbound** – Eigener rekursiver DNS-Server (Port `5335`)
* **Uptime Kuma** – Monitoring & Statusseite für Heimnetz-Geräte
* **Homepage** – Zentrales Dashboard mit Live-Widgets

**Praxiswerte im laufenden Betrieb:**

| Metrik | Wert |
| :--- | :--- |
| CPU-Auslastung (Idle) | ca. **2–9 %** |
| Freier Arbeitsspeicher | ca. **380–400 MiB** (bei 1 GB RAM) |
| Freier Speicher (SD-Karte) | ~21,8 GB |

## Inhaltsverzeichnis

1. [Grundsystem & SD-Karte vorbereiten](#1-grundsystem--sd-karte-vorbereiten)
2. [Pi-hole installieren](#2-pi-hole-installieren)
3. [Unbound (Rekursiver DNS) einrichten](#3-unbound-rekursiver-dns-einrichten)
4. [Docker & Docker Compose installieren](#4-docker--docker-compose-installieren)
5. [Uptime Kuma installieren](#5-uptime-kuma-installieren)
6. [Homepage (Dashboard) installieren](#6-homepage-dashboard-installieren)
7. [Prüf- & Wartungsbefehle](#7-prüf---wartungsbefehle)
8. [Optionale Erweiterungen](#8-optionale-erweiterungen)

> **Hinweis zu den Platzhaltern:** Ersetze in den Beispielen `192.168.178.XX` durch die IP-Adresse deines Raspberry Pi, `DEIN_USER` durch deinen Linux-Benutzernamen und `DEIN_PIHOLE_PASSWORT` durch dein eigenes Passwort bzw. deinen API-Key.

---

## 1. Grundsystem & SD-Karte vorbereiten

1. Im **Raspberry Pi Imager** das Image **Raspberry Pi OS Lite (64-bit oder 32-bit)** ohne Desktop wählen.
2. In den Einstellungen festlegen:
   * Hostname: `pi`
   * Benutzername: `DEIN_USER` + sicheres Passwort
   * SSH aktivieren (Passwort-Authentifizierung)
   * Zeitzone: `Europe/Berlin`, Tastaturlayout: `de`
3. Nach dem ersten Boot per SSH verbinden:
   ```bash
   ssh DEIN_USER@192.168.178.XX
   ```
4. System aktualisieren:
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo reboot
   ```
5. **Feste IP-Adresse:** Im Router (z. B. FRITZ!Box unter *Heimnetz → Netzwerk*) dem Pi dauerhaft dieselbe IPv4-Adresse zuweisen.

## 2. Pi-hole installieren

1. Offizielles Installationsskript ausführen:
   ```bash
   curl -sSL https://install.pi-hole.net | bash
   ```
2. Im Assistenten die statische IP bestätigen, einen beliebigen Upstream-DNS wählen (wird in Schritt 3 auf Unbound umgestellt) und das Webinterface mitinstallieren.
3. Passwort für das Webinterface setzen:
   ```bash
   pihole setpassword
   ```
4. Aufruf im Browser: `http://192.168.178.XX/admin`

## 3. Unbound (Rekursiver DNS) einrichten

1. Unbound installieren:
   ```bash
   sudo apt install unbound -y
   ```
2. Konfiguration anlegen:
   ```bash
   sudo nano /etc/unbound/unbound.conf.d/pi-hole.conf
   ```
   Inhalt:
   ```conf
   server:
       verbosity: 0
       interface: 127.0.0.1
       port: 5335
       do-ip4: yes
       do-udp: yes
       do-tcp: yes
       do-ip6: no
       prefer-ip6: no
       harden-glue: yes
       harden-dnssec-stripped: yes
       use-caps-for-id: no
       edns-buffer-size: 1232
       prefetch: yes
       num-threads: 1
       so-rcvbuf: 1m
       private-address: 192.168.0.0/16
       private-address: 169.254.0.0/16
       private-address: 172.16.0.0/12
       private-address: 10.0.0.0/8
   ```
3. Neu starten und Funktion prüfen:
   ```bash
   sudo systemctl restart unbound
   dig pi-hole.net @127.0.0.1 -p 5335
   ```
   *(Bei `status:` sollte `NOERROR` stehen.)*
4. **In Pi-hole eintragen:** Unter *Settings → DNS* alle anderen Upstream-Haken entfernen und bei *Custom 1 (IPv4)* `127.0.0.1#5335` speichern.

## 4. Docker & Docker Compose installieren

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```
Einmal ausloggen (`exit`) und neu per SSH verbinden, dann prüfen:
```bash
docker --version && docker compose version
```

## 5. Uptime Kuma installieren

```bash
mkdir -p ~/uptime-kuma && cd ~/uptime-kuma
cat <<'EOF' > docker-compose.yml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    container_name: uptime-kuma
    volumes:
      - ./data:/app/data
    ports:
      - "3001:3001"
    restart: unless-stopped
EOF
docker compose up -d
```
* Browser öffnen: `http://192.168.178.XX:3001`
* Admin-Konto und gewünschte Monitore anlegen (z. B. Router, Drucker, DNS, Pi-hole, Raspberry Pi).
* Für das Dashboard oben rechts auf **Statusseiten** → neue Statusseite mit Slug `default` anlegen, eine Gruppe erstellen, Monitore zuordnen und speichern.

## 6. Homepage (Dashboard) installieren

```bash
mkdir -p ~/homepage/config && cd ~/homepage
```

**`docker-compose.yml`:**
```bash
cat <<'EOF' > docker-compose.yml
services:
  homepage:
    image: ghcr.io/gethomepage/homepage:latest
    container_name: homepage
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Berlin
      - HOMEPAGE_ALLOWED_HOSTS=localhost:3000,192.168.178.XX:3000
    volumes:
      - ./config:/app/config
    mem_limit: 384m
EOF
```

**`config/settings.yaml`:**
```bash
cat <<'EOF' > config/settings.yaml
title: Pi 3B Dashboard
language: de
theme: dark
layout:
  Netzwerk & Monitoring:
    style: row
    columns: 3
  Hardware:
    style: row
    columns: 1
EOF
```

**`config/services.yaml`:**
```bash
cat <<'EOF' > config/services.yaml
- Netzwerk & Monitoring:
    - Pi-hole:
        icon: pi-hole.png
        href: http://192.168.178.XX/admin
        description: DNS + Unbound (Port 5335)
        widget:
          type: pihole
          url: http://192.168.178.XX
          version: 6
          key: DEIN_PIHOLE_PASSWORT
    - Uptime Kuma:
        icon: uptime-kuma.png
        href: http://192.168.178.XX:3001
        description: 5 Monitore aktiv
        widget:
          type: uptimekuma
          url: http://192.168.178.XX:3001
          slug: default
    - FRITZ!Box:
        icon: fritzbox.png
        href: http://fritz.box
        description: Router & Gateway

- Hardware:
    - Raspberry Pi 3B:
        icon: raspberry-pi.png
        description: Pi-hole, Unbound & Uptime Kuma
EOF
```

Starten:
```bash
docker compose up -d
```
Aufruf im Browser: `http://192.168.178.XX:3000`

## 7. Prüf- & Wartungsbefehle

| Aufgabe | Befehl |
| :--- | :--- |
| Laufende Container prüfen | `docker ps` |
| RAM/CPU-Verbrauch live | `docker stats` |
| YAML-Syntax von `services.yaml` testen | `python3 -c "import yaml; yaml.safe_load(open('/home/' + __import__('os').environ['USER'] + '/homepage/config/services.yaml')); print('OK')"` |
| Homepage-Logs ansehen | `docker logs -n 50 homepage` |
| Unbound-Status prüfen | `sudo systemctl status unbound` |
| Backup der `services.yaml` anlegen | `cp ~/homepage/config/services.yaml ~/homepage/config/services.yaml.ok` |

## 8. Optionale Erweiterungen

* **Log2RAM:** Schont die SD-Karte durch deutlich weniger Schreibzugriffe.
* **WireGuard (via PiVPN):** Pi-hole + Unbound unterwegs im Mobilfunknetz nutzen.
* **ntfy:** Schlanke Push-Benachrichtigungen für Uptime-Kuma-Ausfälle.
