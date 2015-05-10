### Description

Ce module [traces] enregistre les EventAdmin reçus

### Conception interne 

Il est composé de routes CAMEL : 

- ##### ITr-NetworkEvents (eventadmin)

     - Ecoute le topic `com/terrier/domotique/interfaces/box/NetworkEvent/CONNECTED` 
     - Loggue l'événement
     - Enregistre le statut de présence

- ##### ITr-BundleEvent (eventadmin)

     - Ecoute les topics `org/osgi/framework/BundleEvent/*`
     - Loggue l'événement
     - Enregistre les statuts des bundles

