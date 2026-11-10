# Architecture — Système domotique 2026

> Dernière mise à jour : novembre 2026. Documentation complète dans `docs/ARCHITECTURE.md`.

## Vue d'ensemble

Le système domotique repose sur :
- **Domoticz** : plateforme centrale d'automatisation
- **dzVents (Lua)** : scripts d'orchestration événementielle
- **Deux intégrations externes** : Tydom Bridge (volets, thermostat) et Freebox API (présence)
- **Déploiement Docker Compose** : sur Raspberry Pi
- **Accès distant** : proxy Apache HTTPD avec TLS Let's Encrypt

## Architecture complète

```
https://domatique.freeboxos.fr:38243/
     │  (DNS Free → IP publique)
     └─> Freebox (NAT 38243→8243 Pi LAN)
         │
         └─> httpd-proxy (Apache :8243 TLS, :8280 HTTP local)
             │
             └─> Domoticz :8443 (moteur central)
                 │
                 ├─> dzVents scripts
                 │   ├─ Scene_* (orchestration phases)
                 │   ├─ Device_*/Devices_* (logique métier)
                 │   ├─ Freebox_* (présence réseau)
                 │   ├─ Tydom_* (volets, chauffage)
                 │   └─ global_* (socle + helpers)
                 │
                 ├─> tydom-bridge :9101 (HTTP REST local)
                 │   └─> Box Tydom (Delta Dore)
                 │
                 └─> deCONZ :9102/9143 (Zigbee plugin)
                     └─> Raspbee II (capteurs Zigbee)
```

## Accès réseau

| Chemin | URL/Port | Protocole | Auth | Cible |
|---|---|---|---|---|
| **Accès externe** | `https://domatique.freeboxos.fr:38243/` | HTTPS (TLS Apache) | Domoticz natif | Domoticz :8443 |
| **Local LAN** | `:8280` | HTTP | Aucun (CORS *) | Domoticz :8080 |
| **Docker interne** | `:8080` | HTTP | Réseau Docker | — |
| **Docker interne TLS** | `:8443` | HTTPS | Réseau Docker | — |

**Certificat TLS :**
- Type : Let's Encrypt (signé CA publique, 90 jours)
- Challenge : HTTP-01 sur port 80 public (NAT Freebox 80→80)
- Renouvellement : Automatique (container `certbot` toutes les 12h)
- Stockage : `/home/pi/appli/letsencrypt/` (volume bind-mount)

## Couches dzVents

### Socle (`global_*`)
- `global_data.lua` — constantes, `TYDOM_DEVICES`, état global `scenePhase`, helpers HTTP
- `global_HTTP_response.lua` — réception et journalisation des réponses HTTP
- `Config_check.lua` — vérification prérequis Domoticz au boot

### Intégration externe
- `Freebox_*` — authentification et sondage présence réseau
- `Tydom_*` — lectures/écritures volets et thermostat
- `JoursFeries_API.lua` — calendrier officiel français

### Métier
- `Scene_*` — orchestration des 4 phases (Matin, Jour, Soir, Nuit)
- `Device_*/Devices_*` — comportement événementiel par type (lampes, volets, présence, etc.)
- `Health_check_dzVents.lua` — supervision quotidienne (8:00)

## État global

- **`scenePhase`** : phase journalière (Matin|Jour|Soir|Nuit|Inconnue) — alimentée **uniquement** via événement `Scene Phase` (jamais écriture directe)
- **`joursFeries`** : table lookup `{YYYY-MM-DD : true}` jours fériés français, rechargée annuellement

## Composants Docker

| Service | Image | Ports | Rôle |
|---|---|---|---|
| `httpd-proxy` | `vzwingmadomatic/httpd` (Apache 2.4 Alpine) | `8243`, `8280`, `80` | TLS termination + accès local + ACME |
| `domoticz` | `vzwingmadomatic/domoticz` | `8080`, `8443` | Moteur automatisation + dzVents |
| `tydom-bridge` | `vzwingmadomatic/domoticz-tydom` (Node.js 26 ARM64) | `9101` | Bridge HTTP ↔ Tydom |
| `deconz` | `deconzcommunity/deconz` | `9102`, `9143` | Passerelle Zigbee |
| `watchtower` | `containrrr/watchtower` | — | Auto-update images (optional) |

## Intégrations externes

| Intégration | Type | Rôle | Endpoint |
|---|---|---|---|
| **Tydom Bridge** | HTTP REST (local) | Volets + thermostat Delta Dore | `http://tydom-bridge:9101` |
| **Freebox API** | HTTP REST (local) | Détection présence LAN, WAN, réseaux mobiles | `http://192.168.1.254:80` |
| **API Jours Fériés** | HTTPS REST (public) | Calendrier officiel français | `https://calendrier.api.gouv.fr/` |

## Ressources

- [dzVents — Rétroconception technique](Domoticz-Scripts-DzVents)
- [Passerelle Tydom](Tydom-Passerelle)
- [Raspberry Pi — Configuration](Raspberry-Pi)
- [Docker — Déploiement](Docker)
- [deCONZ — Capteurs Zigbee](Raspbee-II-deCONZ)
