
## Introduction

La connexion entre DomoticZ et le Raspbee II est faite par la passerelle deCONZ

## Installation

deCONZ est une image docker directement paramétrée dans le fichier `docker compose` [domotique-compose.yml](https://github.com/vzwingma/domotique/blob/master/_docker/domotique-compose.yml)

## Démarrage de l'application

Lorsque l'image est instanciée par Docker Compose, l'application Phoscon deCONZ est disponible sur l'adresse `http://<adresse IP Pi>:9102`

La page firmware devrait présenter les informations sur le firmware de la passerelle

## Mise à jour du firmware

### Logs

La lecture des logs du conteneur se fait via la commande : 
`docker logs docker logs docker_deconz_1`

En lisant les logs, il est possible de lire les lignes suivantes : 
```
     COM timout query bootloader, assume application
     Device firmware version 0x26610700 RaspBee II
     unlocked max nodes: 200
[...]
     GW update firmware found: /usr/share/deCONZ/firmware/deCONZ_ConBeeII_0x26660700.bin.GCF
     GW firmware version: 0x26610700
```

Dans ce cas, il peut être utile de mettre à jour le firmware de la carte Raspbee II

### Mise à jour

Pour cela, exécuter les commandes suivantes : 

- `docker stop docker_deconz_1`
- `docker run -it --rm --entrypoint "/firmware-update.sh" --privileged --cap-add=ALL -v /dev/serial/by-id/usb-dresden_elektronik_ingenieurtechnik_GmbH_ConBee_II_DExxxxxxx-if00:/dev/ttyAMA0  -v /lib/modules:/lib/modules -v /sys:/sys marthoc/deconz`


