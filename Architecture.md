# Architecture physique

L'application est basée sur
- un [Raspberry Pi 3 b](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi) 
    - Les composants applicatifs sont déployées sous forme d'[images docker](https://hub.docker.com/u/vzwingmadomatic/), par [docker-compose](https://github.com/vzwingma/domotique/blob/master/_docker/domotique-compose.yml)
- une box DeltaDore [Tydom](https://www.deltadore.fr/domotique/pilotage-maison-connectee/box-domotique/tydom-1-0-ref-6700103)

# Architecture technique et logicielle

![Architecture ](https://github.com/vzwingma/domotique/wiki/images/Architecture.png)

## Système central 

Le système central est exécuté autour de l'application Domoticz.

## Modules applicatifs : 
- [Domoticz](https://github.com/vzwingma/domotique/wiki/Domoticz) pour la gestion des équipements, des scénarios et des événements
- [Bridge Tydom](https://github.com/vzwingma/domotique/tree/master/tydom-bridge), une application NodeJS qui fait l'interface avec les API de la box Tydom

Les événements et les scénarios de Domoticz sont exécutés par des [scripts DzVents](../Domoticz-Scripts-DzVents)