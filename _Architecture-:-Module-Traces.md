### Description

Ce module [traces] enregistre les EventAdmin reçus

### Conception interne 

Il est composé de routes CAMEL : 

- ##### ITr-NetworkEvents (eventadmin)

     Ecoute le topic `com/terrier/domotique/interfaces/box/NetworkEvent/CONNECTED` et loggue l'événement


