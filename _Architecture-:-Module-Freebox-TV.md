### Description

Ce module [interface-tv] pilote l'interface avec l'API de la TV Freebox.

### Conception interne 

Il est composé de 3 routes CAMEL : 

- ##### ITV-Start (direct-vm:itv-start-tv)

     Démarre la Freebox Player, active CanalSat, puis lance la chaine 102

- ##### ITV-Stop (direct-vm:itv-stop-tv)

     Arrête la télévision Freebox Player

- **ITV-Commande (direct:itv-process-tv)**

     Lance une commande HTTP de télécommande, touche par touche
