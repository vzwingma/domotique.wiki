# Raspberry Pi — Configuration matérielle

> Dernière mise à jour : novembre 2026. Le Pi héberge Domoticz, tydom-bridge, httpd-proxy et deCONZ.

## Équipement

- **Modèle** : Raspberry Pi 4 (recommandé ARM64)
- **Système** : Raspberry Pi OS Lite (Debian-based, 64-bit)
- **Stockage** : microSD 64 GB minimum (usure via écritures logs + DB SQLite)
- **Réseau** : Gigabit Ethernet (brancher en câble, pas WiFi)
- **Alimentation** : 27W minimum (alim officielle Pi 4)
- **Refroidissement** : dissipateurs passifs suffisants à charge normale

## Installation initiale

1. **Flasher l'OS** : Raspberry Pi Imager → Raspberry Pi OS Lite 64-bit
2. **SSH & réseau** : Activer SSH, définir mot de passe non par défaut
3. **Fuseau horaire** : `Europe/Paris` via `raspi-config`
4. **Mises à jour** : `apt update && apt upgrade`

## Port série pour Raspbee II

Le Raspbee II (Zigbee) utilise `/dev/ttyAMA0`. Configuration requise :

```ini
# /boot/firmware/config.txt
[all]
dtoverlay=pi3-disable-bt
enable_uart=1
```

Redémarrer et vérifier :
```bash
ls -la /dev/serial*
# Doit afficher : serial0 -> ttyAMA0
```

## Docker & Docker Compose

```bash
# Installer Docker
curl -fsSL https://get.docker.com -o get-docker.sh | sh

# Ajouter l'utilisateur pi au groupe docker
sudo usermod -aG docker pi

# Installer Docker Compose (si < v2)
sudo apt install docker-compose
```

## Dossiers persistants

Créer les dossiers pour les volumes bind-mount :

```bash
mkdir -p /home/pi/appli/letsencrypt    # Certificats TLS
mkdir -p /home/pi/appli/domoticz-data  # DB + config Domoticz
mkdir -p /home/pi/appli/deconz-data    # Config deCONZ
mkdir -p /home/pi/appli/logs           # Logs partagés
```

## Réseau

- **IP locale** : Assigner IP statique via routeur (ex: 192.168.1.10)
- **NAT Freebox** : Configurer règles de redirection
  - Port 38243 (public HTTPS) → 192.168.1.10:8243 (Pi HTTPS)
  - Port 80 (public HTTP pour ACME) → 192.168.1.10:80 (Pi HTTP)
- **DNS** : `domatique.freeboxos.fr` pointe sur IP publique domicile

## Démarrage stack Docker

```bash
cd /home/pi/appli
git clone https://github.com/vzwingma/domotique.git
cd domotique

# Éditer _docker/envs/pi/domotique-compose.yml
# Renseigner : MAC, PASSWD, AUTHAPI, PASSWDAPI (secrets Freebox/Tydom)

# Démarrer
docker compose -f _docker/envs/pi/domotique-compose.yml up -d
```

## Supervision

```bash
# Logs temps réel
docker compose -f _docker/envs/pi/domotique-compose.yml logs -f

# Status services
docker compose -f _docker/envs/pi/domotique-compose.yml ps

# Arrêter
docker compose -f _docker/envs/pi/domotique-compose.yml down
```

## Performance

- **CPU** : Pi 4 suffisant pour Domoticz + dzVents (< 30 % charge moyenne)
- **Mémoire** : 4 GB RAM suffisants (2-3 GB utilisés)
- **Disque** : Surveiller usure SD (logs quotidiens ~50-100 MB)

## Sauvegardes

```bash
# Sauvegarder DB Domoticz
docker compose -f _docker/envs/pi/domotique-compose.yml exec domoticz \
  sqlite3 /root/domoticz/domoticz.db .dump > domoticz-backup.sql

# Sauvegarder config + certificats
tar -czf domotique-backup.tar.gz \
  /home/pi/appli/letsencrypt \
  /home/pi/appli/domoticz-data/domoticz.db
```

## Ressources

- [Docker — Déploiement](Docker)
- [Architecture — Overview](Architecture)
- [README du projet](https://github.com/vzwingma/domotique/blob/master/README.md)
