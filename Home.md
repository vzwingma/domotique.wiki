# Gestion domotique

Cette installation domotique composée de plusieurs modules : 

![Architecture ](https://github.com/vzwingma/domotique/wiki/images/Architecture.png)

## Composants physiques 
1. La box Tydom qui pilote le thermostat de la chaudière centrale et les volets
2. La gateway [Raspbee II](wiki/RaspbeeII-Passerelle) qui pilote les ampoules et les robinets de radiateur
3. Le Raspberry 3 qui porte le système central 

## Système central
1. [Application de domotique](wiki/Domoticz) basée sur Domoticz
   1. [Scripts DzVents LUA](wiki/Domoticz-Scripts-DzVents)
   2. [Fonctions globales LUA](wiki/Domoticz-Global-LUA)
2. [Passerelle Tydom](wiki/Tydom-Passerelle) qui fait la passerelle entre l'application de domotique et la box Tydom
3. [Passerelle deCONZ](wiki/RaspbeeII-deCONZ) qui fait la passerelle entre l'application de domotique et la gateway RaspbeeII

-- [Deprecié]
-- 2. [Interface radio](wiki/_Module-Radio)
-- 3. [Interface Température et humidité](wiki/_Module-Température)
-- 4. [Interface capteur de présence](wiki/_Module-PIR)
