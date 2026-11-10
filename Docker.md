# Docker

Les composants sont déployés sous forme de conteneurs sur deux instances Docker, pilotées par Portainer.

## Répartition du déploiement

| Instance Docker | Services |
|---|---|
| NAS Asustor | `httpd-proxy`, `domoticz`, `tydom-bridge` |
| Raspberry Pi | `deconz` |

Domoticz communique avec deCONZ sur le Raspberry Pi via le réseau local.

## Docker Compose

Les services sont décrits avec Docker Compose. Le manifeste de référence est [_docker/domotique-compose.yml](https://github.com/vzwingma/domotique/blob/master/_docker/domotique-compose.yml) ; la répartition effective entre les deux instances est indiquée ci-dessus.

Services déployés :

- `httpd-proxy` : proxy frontal TLS et accès local `:8280`
- `domoticz` : moteur central `:8080` / `:8443`
- `tydom-bridge` : pont HTTP vers la box Tydom `:9101`
- `deconz` : passerelle Zigbee `:9102` / `:9143`

## Portainer

Portainer permet de piloter les deux instances Docker : celle du NAS Asustor et celle du Raspberry Pi.

Watchtower n'est plus utilisé pour la mise à jour automatique des conteneurs.

## Proxy HTTPD

Le proxy Apache est déployé sur le NAS Asustor et constitue le seul point d'entrée HTTP(S) depuis Internet.

- accès externe `https://domatique.freeboxos.fr:38243/`
- terminaison TLS sur `:8243`
- accès local sans TLS sur `:8280`
- certificat auto-signé persistant entre rebuilds

La configuration Apache est dans [_docker/build_httpd/httpd.conf](https://github.com/vzwingma/domotique/blob/master/_docker/build_httpd/httpd.conf).
