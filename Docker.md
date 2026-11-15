# Docker — Déploiement et orchestration

> Dernière mise à jour : novembre 2026. Domoticz fonctionne dans Docker sur le NAS ; deCONZ fonctionne dans Docker sur le Raspberry Pi 3.

## Vue d'ensemble

Les services sont déployés dans Docker. La passerelle deCONZ est sur le Raspberry Pi 3 ; Domoticz est sur le NAS et se connecte à deCONZ par WebSocket. Le compose de deCONZ en production se trouve dans `_docker/envs/pi/domotique-compose.yml`.

## Services

| Service | Image | Ports | Rôle | Host |
|---|---|---|---|---|
| **httpd-proxy** | `vzwingmadomatic/httpd` (Apache 2.4 Alpine) | `8243`, `8280`, `80` | TLS termination + proxy local + ACME | À vérifier |
| **domoticz** | `vzwingmadomatic/domoticz` | `8080`, `8443` | Moteur central + dzVents | NAS |
| **tydom-bridge** | `vzwingmadomatic/domoticz-tydom` (Node.js 26 ARM64) | `9101` | Bridge HTTP ↔ box Tydom | À vérifier |
| **deconz** | `deconzcommunity/deconz:latest` (version en service : `2.33.2`) | `9102`, `9143` | ConBee III / Phoscon | Raspberry Pi 3 |
| **watchtower** | `containrrr/watchtower` (optional) | — | Auto-update images | À vérifier |

## Ports exposés

### Raspberry Pi 3 — deCONZ
| Port | Service | Protocole | Rôle |
|---|---|---|---|
| `9102` | deconz | HTTP | Phoscon Web UI |
| `9143` | deconz | WebSocket | Plugin Domoticz-deCONZ (Smanar) |

## Flux réseau

```
Domoticz dans Docker sur NAS
    └─> Plugin Domoticz-deCONZ (Smanar) v1.0.35
         └─> WebSocket :9143
              └─> deCONZ 2.33.2 dans Docker sur Raspberry Pi 3
                   ├─> Phoscon :9102
                   └─> ConBee III USB (/dev/ttyUSB0 dans le conteneur)
```

## Certificat TLS

| Propriété | Valeur |
|---|---|
| **Type** | Let's Encrypt (signé CA publique) |
| **Durée** | 90 jours, renouvelé automatiquement |
| **Challenge** | HTTP-01 (port 80 public, NAT Freebox 80→80) |
| **Emplacement** | `/home/pi/appli/letsencrypt/` (bind-mount) |
| **Renouvellement** | Container `certbot` toutes les 12h |
| **ServerName** | `domatique.freeboxos.fr` (injecté du secret GitHub `SERVER_NAME`) |

**Setup initial :** voir `_docker/build_httpd/README.md`.

## Docker Compose

Le manifest `_docker/envs/pi/domotique-compose.yml` définit le service deCONZ. Le service utilise le lien USB stable de l'hôte
`/dev/serial/by-id/usb-dresden_elektronik_ConBee_III_DE03475794-if00-port0`, passé au conteneur sous `/dev/ttyUSB0`.
Il configure `DECONZ_DEVICE=/dev/ttyUSB0`, `DECONZ_BAUDRATE=115200`, `DECONZ_WEB_PORT=9102`, `DECONZ_WS_PORT=9143` et `DECONZ_UPNP=0`,
ajoute le groupe `dialout`, conserve `/opt/deCONZ` dans `/home/pi/appli/deCONZ` et redémarre avec la politique `unless-stopped`.
La version deCONZ observée en service est `2.33.2` ; l'image est référencée dans le compose par le tag `latest`.

Le service Domoticz sur NAS et ses paramètres réseau ne sont pas définis dans ce manifeste.

```bash
# Démarrer deCONZ
docker compose -f _docker/envs/pi/domotique-compose.yml up -d

# Vérifier le service deCONZ
docker compose -f _docker/envs/pi/domotique-compose.yml ps deconz
docker compose -f _docker/envs/pi/domotique-compose.yml logs -f deconz

# Arrêter deCONZ
docker compose -f _docker/envs/pi/domotique-compose.yml down
```

## Images personnalisées

### `vzwingmadomatic/httpd`
- Apache 2.4 (Alpine)
- Config `_docker/build_httpd/httpd.conf`
- Dois VirtualHosts (`:8243` externe + `:8280` local)
- Certificat TLS monté via volume

### `vzwingmadomatic/domoticz`
- Domoticz officiel + dzVents + plugins
- Build `_docker/build_domoticz/Dockerfile`
- Données persistées dans volume

### `vzwingmadomatic/domoticz-tydom`
- Node.js 26 ARM64
- Bridge HTTP Tydom
- Build `tydom-bridge/Dockerfile`

## CI/CD

### Workflows automatiques
- `build-domoticz.yml` : reconstruit et pousse `vzwingmadomatic/domoticz`
- `build-tydom.yml` : reconstruit et pousse `vzwingmadomatic/domoticz-tydom`
- `build-httpd.yml` : reconstruit et pousse `vzwingmadomatic/httpd`
- Triggers : push `master`, release tags

### Registres
- **Docker Hub** : `vzwingmadomatic/*`
- **Secrets GitHub** : `SERVER_NAME`, `MAC`, `PASSWD`, `AUTHAPI`, `PASSWDAPI`

## Watchtower (optionnel)

Container optionnel qui surveille et met à jour automatiquement les images tous les 60 secondes. À désactiver si mises à jour manuelles préférées.

## Ressources

- [httpd — Proxy Apache TLS](https://github.com/vzwingma/domotique/tree/master/_docker/build_httpd)
- [Domoticz — Build personnalisée](https://github.com/vzwingma/domotique/tree/master/_docker/build_domoticz)
- [tydom-bridge — Bridge Tydom](https://github.com/vzwingma/domotique/tree/master/tydom-bridge)
