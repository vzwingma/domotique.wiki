# Architecture — Système domotique 2026

> Dernière mise à jour : novembre 2026. Documentation complète dans `docs/ARCHITECTURE.md`.

## Vue d'ensemble

Le système domotique repose sur :
- **Domoticz** : plateforme centrale d'automatisation
- **dzVents (Lua)** : scripts d'orchestration événementielle
- **Deux intégrations externes** : Tydom Bridge (volets, thermostat) et Freebox API (présence)
- **Déploiement Docker** : Domoticz sur NAS ; passerelle deCONZ sur Raspberry Pi 3
- **Accès distant** : proxy Apache HTTPD avec TLS (certificat auto-signé)

## Architecture complète

![Architecture du système domotique](images/Architecture.png)

### Architecture Zigbee

![Architecture Zigbee en service : Domoticz sur NAS, plugin Domoticz-deCONZ, deCONZ sur Raspberry Pi 3 et ConBee III USB](images/Architecture-Zigbee.svg)

Le réseau Zigbee existant (canal `15`, bridgeid `00212EFFFF064CFD`) a été repris sans réappairage lors du remplacement du RaspBee II.

## Accès réseau

| Chemin | URL/Port | Protocole | Auth | Cible |
|---|---|---|---|---|
| **Accès externe** | `https://domatique.freeboxos.fr:38243/` | HTTPS (TLS Apache) | Domoticz natif | Domoticz :443 |
| **Local LAN** | `:8280` | HTTP | Aucun (CORS *) | Domoticz :8080 |
| **Docker interne** | `:8080` | HTTP | Réseau Docker | — |
| **Docker interne TLS** | `:443` (publié en `:8043`) | HTTPS | Aucun | — |

**Certificat TLS :**
- Type : auto-signé (CN/SAN `domatique.freeboxos.fr`, 10 ans)
- Génération : au premier démarrage du proxy (`httpd-cert-init.sh`)
- Stockage : volume monté sur `/usr/local/apache2/conf/ssl_conf`
- Let's Encrypt : non actif (domaine personnel requis)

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
| `httpd-proxy` | `vzwingmadomatic/httpd` (Apache 2.4 Alpine) | `8243`, `8280` | TLS termination + accès local |
| `domoticz` | `vzwingmadomatic/domoticz` | `8080`, `8043` → `443` | Moteur automatisation + dzVents |
| `tydom-bridge` | `vzwingmadomatic/domoticz-tydom` (Node.js 26 ARM64) | `9101` | Bridge HTTP ↔ Tydom |
| `deconz` | `vzwingmadomatic/deconz` (deCONZ 2.33.2 + plugin REST `/topology`) | `9102`, `9143` | ConBee III sur Raspberry Pi 3 |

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
- [ConBee III & deCONZ — Capteurs Zigbee](Raspbee-II-deCONZ)
- [Maillage Zigbee](Maillage-Zigbee)
