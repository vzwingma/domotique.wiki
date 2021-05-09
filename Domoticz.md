# Domoticz

L'IHM de gestion domotique est basée sur l'application [Domoticz](http://www.domoticz.com/)

La documentation en [PDF](http://www.domoticz.com/DomoticzManual.pdf)

## Installation docker

L'image docker de DomoticZ dépoyable sur arm est disponible sur [DockerHub](https://hub.docker.com/r/vzwingmadomatic/domoticz).

Le fichier docker-compose pour créer le conteneur est [docker-compose.yml](https://github.com/vzwingma/domotique/blob/master/_docker/domotique-compose.yml).

Le script de démarrage est [re_start-domotique.sh](https://github.com/vzwingma/domotique/blob/master/_docker/re_start-domotique.sh)



## Scripts LUA

#### Conception 
La page de description des scripts est [ici](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA)

#### Installation des scripts

##### Scripts 
 
     mkdir -p ~/appli/domoticz/scripts/dzVents
     chmod 777 ~/appli/domoticz/scripts/dzVents

- Copier les [scripts LUA](https://github.com/vzwingma/master/tree/domoticz/domoticz/scripts/dzVents) dans `~/appli/domoticz/scripts/dzVents`

- Dans Domoticz, ouvrir la page "User Variables", et ajouter les variables définies ci dessous : 

![](https://github.com/vzwingma/domotique/wiki/images/domoticz_vars.png)

Regarder les logs dans Domoticz pour vérifier qu'ils sont bien exécutés.