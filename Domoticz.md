# Domoticz

Domoticz est le moteur central d'automatisation de la stack.

## Rôle

- exécuter les scénarios journaliers
- orchestrer les scripts dzVents
- exposer les devices, groupes et scènes utilisés par le métier

## Scripts dzVents

La logique actuelle est détaillée dans [Domoticz-Scripts-DzVents](Domoticz-Scripts-DzVents) et [Domoticz-Script-global-LUA](Domoticz-Script-global-LUA).

## Intégrations

- [Tydom-Passerelle](Tydom-Passerelle) pour chauffage et volets
- [Raspbee-II-deCONZ](Raspbee-II-deCONZ) pour le Zigbee

## Déploiement

Le conteneur Domoticz est construit et déployé via `_docker/domotique-compose.yml`.

Les variables critiques et les prérequis sont vérifiés au boot par `Config_check.lua`.

## Scénarios

Les phases journalières sont : `PreparationChauffage`, `Reveil`, `Journee`, `Journee Ete`, `Journee Vacs`, `Soiree`, `Nuit`, `Nuit 2`.

