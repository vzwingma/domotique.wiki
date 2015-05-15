# Architecture physique

L'application est basée sur un [Raspberry Pi 2](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi) et les modules radio [Emetteur/Recepteur 433MHz](http://add_links)

Les modules radio sont connectées à des [GPIO](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO) du Raspberry Pi pour recevoir les commandes radio.

Dans la maison, les prises électriques Chacon sont à l'écoute en 433 MHz.

# Architecture logicielle

## Système central 

Basé sur les applications Domoticz (HTML5, JQuery) et YANA (PHP5 + SQLLite).

Les commandes vocales des applications smartphones YANA sont envoyées à YANA-Serveur qui les renvoie vers Domoticz via l'[API JSON exposée](http://www.domoticz.com/wiki/Domoticz_API/JSON_URL's)

  
## Modules applicatifs : 
- [Domoticz](https://github.com/vzwingma/domotique/wiki/Domoticz) pour la gestion des équipements, des scénarios et des événements
- [YANA](https://github.com/vzwingma/domotique/wiki/Domoticz#application-yana-commande-vocale) pour la réception des commandes vocales issues des applications smartphones, et transmission des ordres vers Domoticz
- [Module radio](https://github.com/vzwingma/domotique/wiki/_Module-Radio) pour l'envoi de commandes radio vers les équipements (prises Chacon)

Les événements et les scénarios de Domoticz sont complétés par les scripts LUA suivants : 
- [Freebox](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Freebox)
- [Freebox TV](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Freebox-TV)
