# Gestion domotique

Cette wiki décrit la stack réellement déployée autour de Domoticz, des scripts dzVents, de la passerelle Tydom, de deCONZ et du proxy HTTPD.

## Vue d'ensemble

```text
Internet -> Freebox NAT -> httpd-proxy -> Domoticz -> dzVents
                                  │
                                  ├-> tydom-bridge -> Box Tydom
                                  └-> deCONZ -> Raspbee II / Zigbee
```

![Architecture ](https://github.com/vzwingma/domotique/wiki/images/Architecture.png)

## Composants physiques

1. La box Tydom pilote le chauffage et les volets Delta Dore.
2. La gateway Raspbee II pilote les équipements Zigbee via deCONZ.
3. Le NAS Asustor héberge le proxy HTTPD, Domoticz et le bridge Tydom sur une instance Docker.
4. Le Raspberry Pi conserve deCONZ sur une seconde instance Docker.
5. Portainer assure le pilotage des deux instances Docker.

## Système central

1. [Domoticz](Domoticz) pour le moteur d'automatisation.
2. [Scripts DzVents LUA](Domoticz-Scripts-DzVents) pour les scénarios, le métier et les intégrations.
3. [Fonctions globales LUA](Domoticz-Script-global-LUA) pour les helpers partagés et les variables.
4. [Passerelle Tydom](Tydom-Passerelle) pour les commandes chauffage / volets.
5. [deCONZ](Raspbee-II-deCONZ) pour le Zigbee.
6. [Docker](Docker) pour le déploiement réparti des conteneurs et leur pilotage par Portainer.
7. [Proxy HTTPD](Docker#proxy-httpd) pour l'accès externe TLS.

## Scénarios

Les scénarios journaliers sont décrits dans la documentation d'architecture et le schéma associé.

![Scénarios](https://raw.githubusercontent.com/wiki/vzwingma/domotique/schema/scenarios/ScenariosDomoticz.svg)
