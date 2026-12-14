# Gestion domotique

Système domotique résidentiel basé sur **Domoticz** et scripts **dzVents**, avec Domoticz dans Docker sur NAS et la passerelle Zigbee deCONZ dans Docker sur un Raspberry Pi 3. Cette wiki décrit le système en service.

## Vue d'ensemble

```text
Internet (https://domatique.freeboxos.fr:38243/)
    │
    └─> Freebox (NAT 38243→8243)
        │
        └─> httpd-proxy (Apache :8243 TLS)
            │
            ├─> Domoticz :443 (moteur central)
            │   ├─> dzVents scripts (Lua)
            │   ├─> tydom-bridge (volets, chauffage)
            │   └─> Plugin Domoticz-deCONZ (Smanar) → deCONZ sur Raspberry Pi 3
            │
            └─> Local :8280 (HTTP, CORS)
```

## Composants majeurs

| Composant | Rôle | Déploiement |
|---|---|---|
| **Domoticz** | Moteur central d'automatisation | Docker sur NAS |
| **dzVents** | Scripts d'automatisation en Lua | Moteur événementiel Domoticz |
| **tydom-bridge** | Bridge HTTP vers box Tydom (volets, thermostat) | Docker Node.js (ARM64) |
| **deCONZ** | Passerelle Zigbee ConBee III (capteurs, détecteurs) | Docker sur Raspberry Pi 3 |
| **httpd-proxy** | Proxy Apache TLS frontal + accès local HTTP | Docker (Alpine) |

## Accès réseau

| Chemin | URL/Port | Protocole | Filtrage | Cible |
|---|---|---|---|---|
| **Externe public** | `https://domatique.freeboxos.fr:38243/` | HTTPS (TLS Apache) | Auth Domoticz | Domoticz :443 |
| **Local LAN** | `:8280` | HTTP | Aucun (CORS *) | Domoticz :8080 |
| **Direct interne** | `:8080` | HTTP | Réseau Docker uniquement | — |
| **Direct interne TLS** | `:443` (publié en `:8043`) | HTTPS | Aucun | — |

**Certificat TLS :** auto-signé, généré au premier démarrage du proxy et conservé sur un volume (Let's Encrypt non actif : domaine personnel requis).

## Documentation rapide

1. [**Architecture complète**](Architecture) – stack dzVents, couches, orchestration
2. [**Domoticz**](Domoticz) – moteur et configuration
3. [**Scripts dzVents**](Domoticz-Scripts-DzVents) – automatisation événementielle
4. [**Passerelle Tydom**](Tydom-Passerelle) – volets et thermostat
5. [**ConBee III & deCONZ**](Raspbee-II-deCONZ) – passerelle, dépannage et capteurs
6. [**Maillage Zigbee**](Maillage-Zigbee) – carte et lecture du réseau Zigbee
7. [**Déploiement Docker**](Docker) – images et Compose
8. [**Raspberry Pi**](Raspberry-Pi) – configuration matérielle

## Scénarios journaliers

Les scènes orchestrent la journée (Matin, Jour, Soir, Nuit). État global `scenePhase` maintenu automatiquement.

![Orchestration](https://raw.githubusercontent.com/wiki/vzwingma/domotique/schema/scenarios/ScenariosDomoticz.svg)
