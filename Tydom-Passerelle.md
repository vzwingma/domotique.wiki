# Passerelle Tydom

La passerelle Tydom est un service Node.js qui joue le rôle de proxy HTTP entre Domoticz et la box Delta Dore.

## Rôle

- exposer une API REST locale protégée par Basic Auth
- traduire les appels Domoticz en requêtes vers `tydom-client`
- propager les en-têtes de corrélation `X-CorrId`, `X-Request-DeviceId` et `X-Request-EndpointId`
- rester joignable en mode dégradé si la box est indisponible

## Endpoints principaux

- `GET /health/live`
- `GET /health/ready`
- `GET /health/status`
- `GET /_info`
- `POST /reconnect`
- `GET /info`
- `GET /devices/data`
- `GET|PUT /device/:devicenum/endpoints/:endpointnum`
- `POST /refresh/all`

## Configuration

Les variables utilisées par le bridge sont exposées via Docker Compose sur le port `9101`.

| Variable | Rôle |
|---|---|
| `MAC` | identifiant de la box Tydom |
| `PASSWD` | mot de passe Tydom |
| `AUTHAPI` | login Basic Auth du bridge |
| `PASSWDAPI` | mot de passe Basic Auth du bridge |
| `HOST` | hôte Tydom ou cloud |
| `PORT` | port HTTP du bridge |

Code source : [tydom-bridge](https://github.com/vzwingma/domotique/tree/master/tydom-bridge)
