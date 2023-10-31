# Docker 
Les modules applicatifs et techniques sont déployés sous la forme de conteneurs docker


# Docker Compose
Le déploiement des composants applicatifs et techniques est réalisé par [Docker-Compose](https://docs.docker.com/compose/).

Le fichier de description est [domotique-compose.yml](https://github.com/vzwingma/domotique/blob/master/_docker/domotique-compose.yml).

# Watch Tower
La supervision des versions déployées, vis à vis des images disponibles sur DockerHub, est réalisée par [WatchTower](https://containrrr.dev/watchtower/)

La configuration de WatchTower est dans le fichier [Docker Compose](https://github.com/vzwingma/domotique/blob/master/_docker/domotique-compose.yml#L52-L59).

Les paramètres sont : 

* Suppression des images inutilisées suite à la mise à jour

     - `WATCHTOWER_CLEANUP = true`

* Intervalle de supervision (en seconde)

     - `WATCHTOWER_POLL_INTERVAL = 60`

# Proxy HTTPD 
Le proxy est déployé en amont des modules Domoticz pour protéger l'accès depuis Internet. Les appels sont filtrés pour n'autoriser que les accès depuis les téléphones.
Les règles sont définies dans le fichier de configuration associé, [httpd.conf](https://github.com/vzwingma/domotique/blob/master/_docker/build_httpd/httpd.conf#L274), et les valeurs sont configurées en tant que Secret dans GitHub
![image](https://github.com/vzwingma/domotique/assets/10505762/aeb99da5-9b07-4dc0-a41d-bc1906eb9432)

**Attention :** comme il s'agit d'un remplacement de RegEx par `sed`, les patterns doivent être complétés avec les caractères d'échappement `\`

Exemple : `'Dalvik\/2\.1\.0 \(Linux; U; Android 9; SM-G950F Build\/PPR1\.180610\.011\)'`