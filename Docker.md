# Docker — Déploiement et orchestration

> Dernière mise à jour : novembre 2026. Manifest dans `_docker/domotique-compose.yml`.

## Vue d'ensemble

Les services sont déployés en tant que conteneurs sur **Raspberry Pi** via Docker Compose. Chaque service est une image Docker personnalisée ou officielle, coordonnée dans le manifest `domotique-compose.yml`.

## Services

| Service | Image | Ports | Rôle | Host |
|---|---|---|---|---|
| **httpd-proxy** | `vzwingmadomatic/httpd` (Apache 2.4 Alpine) | `8243`, `8280`, `80` | TLS termination + proxy local + ACME | Pi |
| **domoticz** | `vzwingmadomatic/domoticz` | `8080`, `8443` | Moteur central + dzVents | Pi |
| **tydom-bridge** | `vzwingmadomatic/domoticz-tydom` (Node.js 26 ARM64) | `9101` | Bridge HTTP ↔ box Tydom | Pi |
| **deconz** | `deconzcommunity/deconz` | `9102`, `9143` | Passerelle Zigbee (Phoscon) | Pi |
| **watchtower** | `containrrr/watchtower` (optional) | — | Auto-update images | Pi |

## Ports exposés

### Pi (Raspberry Pi)
| Port | Service | Protocole | Rôle |
|---|---|---|---|
| `8243` | httpd-proxy | HTTPS | Accès externe (TLS, public) |
| `8280` | httpd-proxy | HTTP | Accès local LAN (CORS *) |
| `80` | httpd-proxy | HTTP | Challenge ACME Let's Encrypt |
| `8080` | domoticz | HTTP | Interne Docker (proxy) |
| `8443` | domoticz | HTTPS | Interne Docker (auth native) |
| `9101` | tydom-bridge | HTTP | Bridge Tydom (local LAN) |
| `9102` | deconz | HTTP | Phoscon Web UI |
| `9143` | deconz | HTTPS | Plugin Domoticz-deCONZ |

## Flux réseau

```
Internet
    │
    └─> Freebox NAT (38243→8243, 80→80)
        │
        └─> Raspberry Pi
            │
            ├─> httpd-proxy :8243 (HTTPS TLS)
            │   ├─> SSLProxy :8443 (Domoticz HTTPS)
            │   └─> ProxyPass :8080 (Domoticz HTTP local)
            │
            ├─> domoticz :8080 (HTTP local)
            │   ├─> callbacks dzVents
            │   └─> API interne
            │
            ├─> tydom-bridge :9101 (HTTP REST local)
            │   └─> appels depuis dzVents
            │
            └─> deconz :9102 (Phoscon Web UI)
                └─> plugin Domoticz (HTTPS :9143)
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

Le manifest `domotique-compose.yml` définit :
- Variables d'environnement (auth Freebox/Tydom, ServerName)
- Volumes bind-mount (certificats, config, données Domoticz)
- Networks (docker network privée)
- Ressources (CPU, mémoire)
- Politiques de redémarrage

```bash
# Démarrer la stack
docker compose -f _docker/envs/pi/domotique-compose.yml up -d

# Logs
docker compose -f _docker/envs/pi/domotique-compose.yml logs -f domoticz

# Arrêter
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
