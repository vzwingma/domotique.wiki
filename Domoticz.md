# Domoticz — Moteur central

## Rôle

Domoticz est le cœur du système domotique. Il :
- exécute les scripts d'automatisation en **dzVents (Lua)**
- orchestre les **4 phases quotidiennes** (Matin, Jour, Soir, Nuit) via l'état global `scenePhase`
- pilote les équipements externes (Tydom, deCONZ, Freebox), dont la ConBee III via le plugin Domoticz-deCONZ sur le NAS
- expose les devices, groupes et scènes au travers d'une API HTTP

## Accès

- **Interne Docker** : `http://domoticz:8080` ou `https://domoticz:8443`
- **Local LAN** : `http://localhost:8280` (via proxy Apache)
- **Externe (Internet)** : `https://domatique.freeboxos.fr:38243/` (via proxy Apache + TLS)

## Authentication

- Authentification native Domoticz (login/password) gérée par Domoticz lui-même
- Le proxy Apache délègue l'authentification à Domoticz (aucune couche supplémentaire)

## Architecture dzVents

La logique métier s'organise en couches :

### 1. Socle (`global_*`)
- **`global_data.lua`** — constantes, table `TYDOM_DEVICES` (source unique des IDs Tydom), helpers HTTP, état global `scenePhase`
- **`global_HTTP_response.lua`** — traitement générique des réponses HTTP et journalisation
- **`Config_check.lua`** — vérification des prérequis au boot

### 2. Intégration externe
- **`Freebox_*`** — authentification et sondage de la présence réseau (LAN, WAN, mobiles)
- **`Tydom_*`** — lectures/écritures pour volets et thermostat
- **`JoursFeries_API.lua`** — chargement calendrier jours fériés français

### 3. Orchestration
- **`Scene_*`** — déclenche les 4 phases et orchestration horaire
- **`Device_Label_Scene_Phase.lua`** — restauration `scenePhase` au boot (événement `system start`)

### 4. Métier
- **`Device_*/Devices_*`** — comportement par type (lampes, volets, thermostat, présence, etc.)
- **`Groupes_*`** — synchronisation groupe ↔ items (bidirectionnelle)
- **`Health_check_dzVents.lua`** — supervision quotidienne (8:00) : 5 indicateurs

## État global

| État | Rôle | Source unique |
|---|---|---|
| **`scenePhase`** | Phase journalière (Matin \| Jour \| Soir \| Nuit \| Inconnue) | Événement custom `Scene Phase` uniquement (jamais écriture directe) |
| **`joursFeries`** | Table lookup jours fériés français `{YYYY-MM-DD : true}` | API gouv + rechargement annuel |

## Prérequis Domoticz

La liste complète des devices, groupes, scènes et variables critiques est vérifiée dans `Config_check.lua`.

## Monitoring

- **Health check quotidien** (8:00) : vérification `scenePhase`, timing du device Phase, Freebox, Tydom Temperature, jours fériés
- **Logs** : marker au format `[Domaine]`, uuid pour traçabilité, niveaux `LOG_DEBUG`, `LOG_INFO`, `LOG_ERROR`
- **Notifications** : Signal pour les alertes critiques

## Scripts dzVents

Voir [Scripts dzVents](Domoticz-Scripts-DzVents) pour la documentation complète de chaque script.

## Intégrations

- [Passerelle Tydom](Tydom-Passerelle) pour chauffage et volets
- [ConBee III et deCONZ](Raspbee-II-deCONZ) pour les capteurs Zigbee (WebSocket `9143`)
- [Freebox API](Domoticz) pour la présence

