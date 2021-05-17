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
 
     mkdir -p ~/appli/domoticz/scripts/dzVents
     chmod 777 ~/appli/domoticz/scripts/dzVents

- Copier les [scripts LUA](https://github.com/vzwingma/master/tree/domoticz/domoticz/scripts/dzVents) dans `~/appli/domoticz/scripts/dzVents`

- Dans Domoticz, ouvrir la page "User Variables", et ajouter les variables définies ci dessous : 

![](https://github.com/vzwingma/domotique/wiki/images/domoticz_vars.png)

Regarder les logs dans Domoticz pour vérifier qu'ils sont bien exécutés.


## Scripts Python

#### Description
Certaines intégrations sont réalisées à partir de scripts python, pré-intégrés dans l'image docker de domoticz.
C'est le cas pour l'intégration vers : 
- Linky (par le script Python [ici](https://github.com/vzwingma/DomoticzLinky))
- l'application [deCONZ](../Raspbee-II-deCONZ) (par le script Python [ici](https://github.com/vzwingma/Domoticz-deCONZ))

#### Installation des scripts

Les scripts sont déjà présents dans l'image docker, ils sont injectés au moment de la construction via le [DockerFile](https://github.com/vzwingma/domotique/blob/master/_docker/build_domoticz/Dockerfile)

#### Paramétrage des scripts 

##### Linky

Dans Domoticz, il suffit d'ajouter le hardware `Linky` à la liste d'équipement tel que décrit dans la procédure d'installation [ici](https://github.com/vzwingma/DomoticzLinky#configuration)

##### deCONZ

Avant d'utiliser le plugin dans Domoticz, il faut d'abord générer une API Key. 
Pour cela : 

- Se connecter à la Gateway Phoscon
- Dans `Passerelle\Avancée\` cliquer sur `Authentifier l'application`

- Dans un terminal, se connecter à l'image docker Domoticz : 

```
      docker exec -it docker_domoticz_1 /bin/sh

    # cd /opt/domoticz/userdata/plugins/Domoticz-deCONZ/
    # python3 API_KEY.py domatique.local:9102 create

```
et vous obtenez l'API Key 
```
  Your new API key is : 6C66FE0D7D
```

- Remarque : Si vous obtenez le message d'erreur `Please unlock the gateway first and retry !`, vous devez retourner sur la GW Phoscon et recliquer sur `Authentifier l'application`

Maintenant, dans Domoticz, il suffit d'ajouter un nouveau matériel de type `deCONZ Plugin` et rentrer les informations de connexion et l'api key

