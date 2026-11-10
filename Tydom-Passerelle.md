# Passerelle Tydom — Bridge HTTP

> Dernière mise à jour : novembre 2026. Repository : [tydom-bridge](https://github.com/vzwingma/domotique/tree/master/tydom-bridge).

## Rôle

La passerelle Tydom est un **bridge HTTP Node.js 26** qui traduit les commandes Domoticz en protocoles propriétaires Tydom (Delta Dore).

Responsabilités :
- exposer une **API REST locale** protégée par Basic Auth
- traduire appels Domoticz ↔ requêtes `tydom-client` (lib Tydom)
- maintenir la connexion persistante à la box Tydom
- propager headers de corrélation `X-CorrId`, `X-Request-DeviceId`, `X-Request-EndpointId`
- rester joignable en mode dégradé si la box est indisponible
- journaliser et corréler UUID sur tous les flux

## Points de contact

| Flux | Origine | Destination | Protocole |
|---|---|---|---|
| Domoticz → Bridge | dzVents (global_data.lua) | `:9101` (HTTP REST) | POST/GET + Basic Auth |
| Bridge → Tydom | tydom-client | Tydom UDP/TCP | Protocole propriétaire Tydom |
| Bridge → Logs | journalisation | domoticz logs (via heartbeat) | HTTP callback (correlé uuid) |

## Endpoints API

### Health & Status
| Endpoint | Rôle |
|---|---|
| `GET /health/live` | Liveness : Bridge actif |
| `GET /health/ready` | Readiness : Box Tydom joignable |
| `GET /health/status` | État détaillé + historique connexions |
| `GET /_info` | Version, commit, durée uptime |

### Orchestration
| Endpoint | Rôle |
|---|---|
| `POST /reconnect` | Force reconnexion à la box Tydom |
| `GET /info` | Métadonnées box (MAC, firmware, etc.) |
| `GET /devices/data` | Snapshot état tous les devices + endpoints |

### Contrôle équipements
| Endpoint | Rôle |
|---|---|
| `GET /device/:devicenum/endpoints/:endpointnum` | Lecture position/valeur |
| `PUT /device/:devicenum/endpoints/:endpointnum` | Écriture position/consigne |
| `POST /refresh/all` | Refresh global (appelé par dzVents) |

## Configuration

Variables d'environnement (via Docker Compose) :

| Variable | Rôle | Exemple |
|---|---|---|
| **`MAC`** | Identifiant unique box Tydom | `00:11:22:33:44:55` |
| **`PASSWD`** | Mot de passe box (déchiffrement tokens) | — (secret) |
| **`AUTHAPI`** | Login Basic Auth du bridge | `tydom` |
| **`PASSWDAPI`** | Mot de passe Basic Auth du bridge | — (secret) |
| **`HOST`** | Adresse box Tydom | `192.168.1.100` ou `tydom.direct.ovh` |
| **`PORT`** | Port écoute du bridge | `9101` |
| **`LOG_LEVEL`** | Niveau logs (optional) | `info` |

## En-têtes HTTP

Tous les appels incluent headers de corrélation :

```
X-CorrId: <uuid> (v4)
X-Request-DeviceId: <device_number> (optional)
X-Request-EndpointId: <endpoint_number> (optional)
X-Request-Name: <friendly_name> (optional, pour logs)
```

Domoticz passe ces headers via dzVents ; le bridge les propage dans logs et vers la box.

## Format réponses

### Succès (2xx)
```json
{
  "status": "ok",
  "devicenum": 123,
  "endpointnum": 456,
  "value": 25.5,
  "timestamp": "2026-11-11T00:20:51.463Z",
  "corrId": "a1b2c3d4..."
}
```

### Erreurs (4xx/5xx)
```json
{
  "error": "Device not found",
  "code": "ERR_DEVICE_NOT_FOUND",
  "status": 404,
  "corrId": "a1b2c3d4..."
}
```

## Modes de connexion

| Mode | Cible | Description |
|---|---|---|
| **Local** | `192.168.1.X` (LAN) | Connexion LAN directe à la box |
| **Cloud Tydom** | `tydom.direct.ovh` | Fallback si box inaccessible (cloud) |

Le bridge bascule automatiquement en mode cloud si la box LAN devient indisponible.

## Intégration Domoticz

### Appels depuis dzVents
```lua
-- Depuis global_data.lua :
domoticz.helpers.callTydomBridgePUT(path, data, uuid, callback, domoticz)
domoticz.helpers.getTydomBridgeGET(path, uuid, callback, domoticz)

-- Chemin source unique :
local tydomIds = domoticz.helpers.getTydomDeviceNumberFromDzItem(name, domoticz)
```

### Endpoints Tydom utilisés

| Équipement | Endpoint | Opérations |
|---|---|---|
| **Thermostat** | Device via `getTydomHeatURI()` | GET température, PUT consigne |
| **Volets** | Devices via `getTydomDeviceNumberFromDzItem()` | GET position, PUT montée/descente/position |

**Source unique des IDs :** table `TYDOM_DEVICES` dans `global_data.lua` (jamais hard-codé dans dzVents).

## Tests

```bash
# Tests Jest (Supertest)
npm test --prefix tydom-bridge

# Viser ≥ 80 % de couverture
npm test --prefix tydom-bridge -- --coverage
```

## Logs

Format des logs :
```
[Tydom] [<uuid>] <message> (device=123, endpoint=456)
```

Niveaux :
- `LOG_DEBUG` : détails connexion, parsing
- `LOG_INFO` : actions réussies
- `LOG_ERROR` : anomalies (timeouts, erreurs Tydom)

## Ressources

- [Repository tydom-bridge](https://github.com/vzwingma/domotique/tree/master/tydom-bridge)
- [README détaillé](https://github.com/vzwingma/domotique/blob/master/tydom-bridge/README.md)
- [Domoticz — intégration dzVents](Domoticz)
- [Architecture — Orchestration](Architecture)
