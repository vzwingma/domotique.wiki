# Gestion domotique

L'installation domotique est composée de plusieurs modules : 

![Architecture ](https://github.com/vzwingma/domotique/wiki/images/Architecture.png)

## Composants physiques 
1. La box Tydom qui pilote le thermostat de la chaudière centrale et les volets
2. La gateway [Raspbee II](wiki/Raspbee-II) qui pilote les ampoules et les robinets de radiateur
3. Le Raspberry 3 qui porte le système central 

## Système central
1. [Application de domotique](wiki/Domoticz) basée sur Domoticz
   1. [Scripts DzVents LUA](wiki/Domoticz-Scripts-DzVents)
   2. [Fonctions globales LUA](wiki/Domoticz-Script-global-LUA)
2. [Passerelle Tydom](wiki/Tydom-Passerelle) qui fait la passerelle entre l'application de domotique et la box Tydom
3. [Passerelle deCONZ](wiki/Raspbee-II-deCONZ) qui fait la passerelle entre l'application de domotique et la gateway Raspbee II
4. [WatchTower](wiki/Docker#watch-tower) qui surveille et exécute la mise à jour des versions des images Docker
5. [Proxy HTTPD](wiki/Docker#proxy-httpd) qui sert de proxy à l'accès externe (via Internet) pour intercepter les requêtes et valider que les requêtes proviennent bien des équipements autorisés

## Scénariis

Les scénarios automatiques sont décrits dans le diagramme suivant : 

<a href="https://raw.githubusercontent.com/wiki/vzwingma/domotique/schema/scenarios/ScenariosDomoticz.svg" target="_blank">Cliquer ici pour ouvrir dans un nouvel onglet</a>

![Scénarios](https://raw.githubusercontent.com/wiki/vzwingma/domotique/schema/scenarios/ScenariosDomoticz.svg)