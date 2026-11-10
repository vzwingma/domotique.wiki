# Fonctions globales LUA — `global_data.lua`

> Dernière mise à jour : novembre 2026. Fichier source : `domoticz/scripts/dzVents/global_data.lua`.

## Vue d'ensemble

`global_data.lua` est le **cœur du socle dzVents**. Il centralise :
- Constantes nommage Domoticz (devices, groupes, scènes, variables)
- Table `TYDOM_DEVICES` (**source unique** des IDs Tydom)
- État global `scenePhase` + `joursFeries`
- Helpers HTTP réutilisables (Tydom, Freebox, callback)
- Utilitaires métier (présence, moments de journée, groupes)
- Fonctions de supervision et notification

**Aucun ID Tydom ne doit être hard-codé** : toujours utiliser les helpers ou la table `TYDOM_DEVICES`.

## Helpers Tydom

### Mappages
```lua
getTydomHeatURI(domoticz)
  → URI du thermostat Tydom (ex: "/devices/123/endpoints/1/data")

getTydomDeviceNumberFromDzItem(itemName, domoticz)
  → Récupère device ID Tydom à partir d'un nom Domoticz
  → Utilise table TYDOM_DEVICES

getDzItemFromTydomDeviceId(deviceId, endpointId, domoticz)
  → Récupère nom device Domoticz à partir de Tydom IDs
```

### Appels HTTP vers Bridge
```lua
callTydomBridgeGET(path, uuid, callbackName, domoticz)
  → GET http://tydom-bridge:9101/path
  → Headers : X-CorrId, X-Request-DeviceId, X-Request-EndpointId
  → Callback async : global_HTTP_response.lua

callTydomBridgePUT(path, data, uuid, callbackName, domoticz)
  → PUT http://tydom-bridge:9101/path (JSON body)
  → Même headers + X-Request-Name

callTydomBridgePOST(path, uuid, domoticz)
  → POST http://tydom-bridge:9101/path
```

**Exemple dzVents :**
```lua
local path = "/device/" .. deviceNum .. "/endpoints/" .. endpointNum
domoticz.helpers.callTydomBridgePUT(path, {value = 25.5}, uuid, "Tydom_heat_setPoint", domoticz)
```

## Helpers Freebox

### Appels HTTP
```lua
callFreeboxGET(path, sessionToken, uuid, callbackName, domoticz)
  → GET http://192.168.1.254/path (auth token)
  → Headers : X-CorrId
  → Callback async
```

### Métier présence
```lua
getPresenceDomicile(domoticz)
  → Suffixe pour noms devices : "" (présence) ou "_Vacs" (vacances)

getModeDomicile(domoticz)
  → Mode courant : Normal | Été | Vacances

getMomentJournee(domoticz)
  → Retourne "matin" | "soir" | nil si scenePhase indisponible
```

### Jours fériés
```lua
isJourFerie(domoticz)
  → true si date d'aujourd'hui dans joursFeries

isWeekEnd(domoticz)
  → true si samedi ou dimanche
```

## Helpers Groupes

```lua
verifyGroupeFromItem(groupe, items, uuid, domoticz)
  → Réalignement bidirectionnel groupe ↔ items
  → Si un item change, met à jour groupe
  → Si groupe change, met à jour items
  → Utilisé par Groupes_Lampes.lua, Groupes_Volets.lua
```

## Helpers Génériques

```lua
uuid()
  → Génère UUID v4 pour corrélation logs/HTTP

httpErrorClass(statusCode)
  → Classification : "client" (4xx) | "server" (5xx) | "network"

getLevelFromState(device)
  → Niveau abstrait (0-100) d'un device

getNodeFromJSonTreeByName(jsonData, nodeName)
  → Recherche récursive dans arbre JSON

tabContainsItem(table, item, domoticz)
  → Test d'appartenance dans table

notify(message, uuid, domoticz)
  → Dispatcher notifications (Signal + SMS si configuré)

notifySignal(message, uuid, domoticz)
  → Webhook Signal

notifySMS(message, uuid, domoticz)
  → Webhook SMS
```

## Constantes et nommage

### Variables Domoticz critiques
```lua
VAR_TYDOM_BRIDGE       -- Adresse bridge Tydom
VAR_TYDOM_BRIDGE_AUTH  -- Auth bridge (login:password)
VAR_FREEBOX_HOST       -- Adresse Freebox
VAR_FREEBOX_APP_TOKEN  -- Token API Freebox

VAR_TEMPERATURE_MATIN  -- Consigne matin
VAR_TEMPERATURE_SOIR   -- Consigne soir
VAR_PRCENT_VOLET_REVEIL    -- % volet à réveil
VAR_PRCENT_VOLET_MATIN     -- % volet matin
VAR_PRCENT_VOLET_SOIR      -- % volet soir
VAR_PRCENT_LUMIERE_SALON_SOIR
```

### Noms devices standard
```lua
DEVICE_PHASE       -- Device "Phase" (scenePhase + horodatage)
DEVICE_MODE        -- Device "Mode" (Normal|Été|Vacances)
DEVICE_PRESENCE    -- Device "Presence Domicile"
DEVICE_FREEBOX     -- Device "Freebox" (dernier statut)

GROUPE_LAMPES_SALON  -- Groupe lampes salon
GROUPE_VOLETS        -- Groupe volets
-- etc. (complet dans le code)
```

### Identifiants Tydom centralisés
```lua
TYDOM_DEVICES = {
  [1] = { deviceNum = 123, endpointNum = 1, name = "Thermostat_Salon" },
  [2] = { deviceNum = 124, endpointNum = 2, name = "Volets_Salon" },
  -- ... tous les équipements Tydom
}
```

**Règle obligatoire :** Chaque nouveau device Tydom doit être enregistré ici avant son utilisation métier.

## État global (`domoticz.globalData`)

```lua
globalData.scenePhase        -- Phase courante (Matin|Jour|Soir|Nuit|Inconnue)
globalData.joursFeries       -- Table {YYYY-MM-DD = true} jours fériés français
globalData.lastPresenceCheck -- Timestamp dernier check présence
globalData.freebox_session   -- Token session Freebox actif
```

**Accès :** `domoticz.globalData.scenePhase`  
**Mise à jour `scenePhase`** : **JAMAIS directement** — utiliser événement `Scene Phase` uniquement.

## API Externe

```lua
JOURS_FERIES_API_URL = "https://calendrier.api.gouv.fr/calendriers/Francais/jours-feries/2026.json"
  → Rechargement annuel (1/1 05:00)
  → Failsafe mensuel (1er du mois 10:00)
  → À la demande via événement JoursFeries Refresh
```

## Conventions de code obligatoires

1. **Nil, jamais null** : utiliser `if x == nil then` ou `tostring(x)`
2. **Variables temporaires locales** : toujours préfixer `local`
3. **État partagé uniquement** : via `domoticz.globalData`, jamais variables globales
4. **Logs** : `[Domaine] [uuid] message`, utiliser `tostring()` pour nil
5. **Erreurs HTTP** : classifier avec `httpErrorClass()`, not escalade, passer à callback
6. **UUID** : généré une fois au début du script, propagé partout (logs, headers HTTP)

## Ressources

- [Scripts dzVents — inventaire complet](Domoticz-Scripts-DzVents)
- [Domoticz — moteur central](Domoticz)
- [Architecture — orchestration](Architecture)
