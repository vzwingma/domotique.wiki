# Docker

Les composants de la stack sont déployés sous forme de conteneurs Docker orchestrés par `docker compose`.

## Docker Compose

Le manifeste principal est [_docker/domotique-compose.yml](https://github.com/vzwingma/domotique/blob/master/_docker/domotique-compose.yml).

Services déployés :

- `httpd-proxy` : proxy frontal TLS et accès local `:8280`
- `domoticz` : moteur central `:8080` / `:8443`
- `tydom-bridge` : pont HTTP vers la box Tydom `:9101`
- `deconz` : passerelle Zigbee `:9102` / `:9143`
- `watchtower` : mise à jour automatique des images

## Watchtower

Watchtower supervise les images DockerHub et met à jour les conteneurs en place.

- `WATCHTOWER_CLEANUP=true`
- `WATCHTOWER_POLL_INTERVAL=60`

## Proxy HTTPD

Le proxy Apache est le seul point d'entrée HTTP(S) depuis Internet.

- accès externe `https://domatique.freeboxos.fr:38243/`
- terminaison TLS sur `:8243`
- accès local sans TLS sur `:8280`
- certificat auto-signé persistant entre rebuilds

La configuration Apache est dans [_docker/build_httpd/httpd.conf](https://github.com/vzwingma/domotique/blob/master/_docker/build_httpd/httpd.conf).
