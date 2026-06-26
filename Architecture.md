# Architecture physique et logique

## Matériel

- [Raspberry Pi](Raspberry-Pi) qui héberge la stack Docker.
- [Raspbee II / deCONZ](Raspbee-II) pour le Zigbee.
- Box Tydom pour les volets et le chauffage Delta Dore.

## Déploiement Docker

Les composants applicatifs sont déployés via `docker-compose` depuis `_docker/domotique-compose.yml`.

| Service | Rôle | Ports |
|---|---|---|
| `httpd-proxy` | frontal Apache TLS et proxy vers Domoticz | `8243`, `8280` |
| `domoticz` | moteur central d'automatisation | `8080`, `8443` |
| `tydom-bridge` | API locale pour la box Tydom | `9101` |
| `deconz` | passerelle Zigbee / Phoscon | `9102`, `9143` |
| `watchtower` | mise à jour des images Docker | - |

## Flux réseau

```text
Internet -> Freebox NAT -> httpd-proxy :8243 -> Domoticz :8443
Local LAN -> httpd-proxy :8280 -> Domoticz :8080
Domoticz -> tydom-bridge -> box Tydom
Domoticz -> deCONZ -> Raspbee II
```

## Point d'entrée externe

- L'URL publique est `https://domatique.freeboxos.fr:38243/`.
- La Freebox redirige `38243` vers `8243` sur le Raspberry Pi.
- Le proxy Apache termine le TLS et relaie vers Domoticz.
- Le certificat est auto-signé mais persistant entre rebuilds via un volume Docker.

## Couche applicative

- `Domoticz` contient le moteur d'automatisation et les scripts dzVents.
- `tydom-bridge` traduit les appels HTTP en commandes Tydom.
- `deCONZ` expose le réseau Zigbee via le plugin Domoticz-deCONZ.
- `Watchtower` surveille les images Docker et les met à jour.
