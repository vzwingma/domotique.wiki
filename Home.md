# Gestion domotique

Système domotique résidentiel basé sur **Domoticz** et scripts **dzVents**, déployé sur Raspberry Pi via Docker Compose. Cette wiki décrit la stack réellement déployée.

## Vue d'ensemble

```text
Internet (https://domatique.freeboxos.fr:38243/)
    │
    └─> Freebox (NAT 38243→8243)
        │
        └─> httpd-proxy (Apache :8243 TLS)
            │
            ├─> Domoticz :8443 (moteur central)
            │   ├─> dzVents scripts (Lua)
            │   ├─> tydom-bridge (volets, chauffage)
            │   └─> deCONZ plugin (Zigbee)
            │
            └─> Local :8280 (HTTP, CORS)
```

## Composants majeurs

| Composant | Rôle | Déploiement |
|---|---|---|
| **Domoticz** | Moteur central d'automatisation | Docker (ARM64) |
| **dzVents** | Scripts d'automatisation en Lua | Moteur événementiel Domoticz |
| **tydom-bridge** | Bridge HTTP vers box Tydom (volets, thermostat) | Docker Node.js (ARM64) |
| **deCONZ** | Passerelle Zigbee (capteurs, détecteurs) | Docker (ARM64) |
| **httpd-proxy** | Proxy Apache TLS frontal + accès local HTTP | Docker (Alpine) |

## Accès réseau

| Chemin | URL/Port | Protocole | Filtrage | Cible |
|---|---|---|---|---|
| **Externe public** | `https://domatique.freeboxos.fr:38243/` | HTTPS (TLS Apache) | Auth Domoticz | Domoticz :8443 |
| **Local LAN** | `:8280` | HTTP | Aucun (CORS *) | Domoticz :8080 |
| **Direct interne** | `:8080` | HTTP | Réseau Docker uniquement | — |
| **Direct interne TLS** | `:8443` | HTTPS | Réseau Docker uniquement | — |

**Certificat TLS :** Let's Encrypt (auto-renouvelé), stocké dans `/home/pi/appli/letsencrypt/`, monté en volume depuis le Pi.

## Documentation rapide

1. [**Architecture complète**](Architecture) – stack dzVents, couches, orchestration
2. [**Domoticz**](Domoticz) – moteur et configuration
3. [**Scripts dzVents**](Domoticz-Scripts-DzVents) – automatisation événementielle
4. [**Passerelle Tydom**](Tydom-Passerelle) – volets et thermostat
5. [**deCONZ & Zigbee**](Raspbee-II-deCONZ) – capteurs et détecteurs
6. [**Déploiement Docker**](Docker) – images et Compose
7. [**Raspberry Pi**](Raspberry-Pi) – configuration matérielle

## Scénarios journaliers

Les scènes orchestrent la journée (Matin, Jour, Soir, Nuit). État global `scenePhase` maintenu automatiquement.

![Orchestration](https://raw.githubusercontent.com/wiki/vzwingma/domotique/schema/scenarios/ScenariosDomoticz.svg)
