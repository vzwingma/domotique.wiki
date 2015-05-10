### Description

Ce module [commandes] réalise toutes les commandes de Домаtique, que ce soit les commandes unitaires, ou bien les commandes groupées (recettes)

### Conception interne 

#### Interface REST

L'interface REST expose une liste de services REST. Le serveur REST est basé sur Jetty et écoute sur [http://localhost:9090/](http://localhost:9090/)

La liste des services est la suivante : 

- [/rest/tv/start](http://localhost:9090/rest/tv/start)

     Démarre la télévision et lance la chaine 102 (Appelle la route [direct-vm:itv-start-tv](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Freebox-TV#itv-start-direct-vmitv-start-tv))

- [/rest/tv/stop](http://localhost:9090/rest/tv/stop)

     Arrête la télévision (Appelle la route [direct-vm:itv-stop-tv](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Freebox-TV#itv-stop-direct-vmitv-stop-tv))