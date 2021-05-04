# Architecture physique

L'application est basée sur un [Raspberry Pi 3 b](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi) et les modules radio [Emetteur/Recepteur 433MHz](http://add_links)

Les modules radio sont connectées à des [GPIO](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO) du Raspberry Pi pour recevoir les commandes radio.

Dans la maison, les prises électriques Chacon sont à l'écoute en 433 MHz.

# Architecture logicielle

## Système central 

Basé sur les applications Domoticz (HTML5, JQuery) .

## Modules applicatifs : 
- [Domoticz](https://github.com/vzwingma/domotique/wiki/Domoticz) pour la gestion des équipements, des scénarios et des événements
- [Module DHT11](https://github.com/vzwingma/domotique/wiki/_Module-Temp%C3%A9rature) pour la réception des valeurs de température et d'humidité
- [Module radio](https://github.com/vzwingma/domotique/wiki/_Module-Radio) pour l'envoi de commandes radio vers les équipements (prises Chacon)

Les événements et les scénarios de Domoticz sont complétés par des [scripts LUA](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-LUA)