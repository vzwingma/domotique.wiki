# Architecture physique et logique

## Matériel

- NAS Asustor qui héberge l'instance Docker du proxy HTTPD, de Domoticz et du bridge Tydom.
- [Raspberry Pi](Raspberry-Pi) qui héberge l'instance Docker de deCONZ.
- [Raspbee II / deCONZ](Raspbee-II) pour le Zigbee.
- Box Tydom pour les volets et le chauffage Delta Dore.

## Déploiement Docker

Le déploiement est réparti sur deux instances Docker, pilotées par Portainer :

| Instance Docker | Services |
|---|---|
| NAS Asustor | `httpd-proxy`, `domoticz`, `tydom-bridge` |
| Raspberry Pi | `deconz` |

Les services sont décrits avec Docker Compose. Watchtower n'est plus utilisé.

| Service | Rôle | Ports |
|---|---|---|
| `httpd-proxy` | frontal Apache TLS et proxy vers Domoticz | `8243`, `8280` |
| `domoticz` | moteur central d'automatisation | `8080`, `8443` |
| `tydom-bridge` | API locale pour la box Tydom | `9101` |
| `deconz` | passerelle Zigbee / Phoscon | `9102`, `9143` |

## Flux réseau

```text
Internet -> Freebox NAT -> httpd-proxy (NAS Asustor) :8243 -> Domoticz (NAS Asustor) :8443
Local LAN -> httpd-proxy (NAS Asustor) :8280 -> Domoticz (NAS Asustor) :8080
Domoticz (NAS Asustor) -> tydom-bridge (NAS Asustor) -> box Tydom
Domoticz (NAS Asustor) -> LAN -> deCONZ (Raspberry Pi) -> Raspbee II
```

## Point d'entrée externe

- L'URL publique est `https://domatique.freeboxos.fr:38243/`.
- La Freebox redirige `38243` vers le port `8243` du proxy Apache sur le NAS Asustor.
- Le proxy Apache termine le TLS et relaie vers Domoticz.
- Le certificat est auto-signé mais persistant entre rebuilds via un volume Docker.

## Couche applicative

- `Domoticz` contient le moteur d'automatisation et les scripts dzVents.
- `tydom-bridge` traduit les appels HTTP en commandes Tydom.
- `deCONZ` expose le réseau Zigbee via le plugin Domoticz-deCONZ.
- `Portainer` assure le pilotage des deux instances Docker.
