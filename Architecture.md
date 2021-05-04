# Architecture physique

L'application est basée sur
- un [Raspberry Pi 3 b](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi) 
- une box DeltaDore Tydom

# Architecture logicielle

## Système central 

Le système central est exécuté autour de l'application Domoticz.

## Modules applicatifs : 
- [Domoticz](https://github.com/vzwingma/domotique/wiki/Domoticz) pour la gestion des équipements, des scénarios et des événements
- [Bridge Tydom](https://github.com/vzwingma/domotique/tree/master/tydom-bridge), une application NodeJS qui fait l'interface avec les API de la box Tydom

Les événements et les scénarios de Domoticz sont exécutés par des [scripts DzVents](../Domoticz-Scripts-DzVents)