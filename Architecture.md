# Architecture physique

Le système de domotique est basée sur
- un [Raspberry Pi 3 b](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi) 
    - Une passerelle [Raspbee2](https://phoscon.de/en/raspbee2/), branché sur les connecteurs GPIO du Pi, et qui permet de communiquer avec les équipements en Zigbee
    - Les [composants applicatifs](https://github.com/vzwingma/domotique/wiki/Architecture#modules-applicatifs) sont déployées sous forme d'[images docker](https://hub.docker.com/u/vzwingmadomatic/), par [docker-compose](https://github.com/vzwingma/domotique/blob/master/_docker/domotique-compose.yml). La mise à jour automatique des images docker est supervisée et exécutée par [WatchTower](wiki/watchtower)
- une box [Tydom](https://www.deltadore.fr/domotique/pilotage-maison-connectee/box-domotique/tydom-1-0-ref-6700103), qui permet de communiquer avec les équipements DeltaDore de l'appartement


# Architecture technique et logicielle

![Architecture ](https://github.com/vzwingma/domotique/wiki/images/Architecture.png)

## Système central 

Le système central est exécuté autour de l'application Domoticz.

## Modules applicatifs
- [Domoticz](https://github.com/vzwingma/domotique/wiki/Domoticz) pour la gestion des équipements, des scénarios et des événements

Les événements et les scénarios de Domoticz sont exécutés par des [scripts DzVents](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-DzVents)

- [Bridge Tydom](https://github.com/vzwingma/domotique/tree/master/tydom-bridge), une application NodeJS qui fait l'interface avec les API de la box Tydom
- [Gateway deCONZ](https://phoscon.de/en/raspbee2/install#docker), une application Phoscon qui fait l'interface avec le composant [Raspbee II](https://phoscon.de/en/raspbee2), qui communique avec les équipements Zigbee, notamment les ampoules Philips Hue

## Module technique
- [Watchtower](wiki/watchtower), le composant surveille les mises à jour des images docker sur [dockerHub](https://hub.docker.com/) et mets à jour les conteneurs en conséquence
