# Fonctions
Ce module gère les commandes envoyées du Raspberry Pi vers l'émetteur radio via le GPIO, et depuis le récepteur radio vers le Raspberry Pi

## Envoi de commandes radio

Ce module reçoit les commandes de la part de l'IHM Domoticz et les transmets sous forme de trames radio, via la librairie WiringPi et le module C radioEmission

### Installation

[Installation de l'émetteur Radio sur GPIO Raspberry](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#emetteur-radio-pi)

### Compilation

Charger le script [radioEmission.cpp](https://github.com/vzwingma/domotique/blob/master/commandes-radio/radioEmission/radioEmission.cpp) puis le compiler sur le Raspberry Pi avec la commande suivante : 

     g++ radioEmission.cpp -o radioEmission -lwiringPi

### Exécution

     sudo ./radioEmission $pin $telecommande $nobouton $onoff


où 

     - pin est le pin OUT du GPIO connecté à l'émetteur
     - télécommande est le code de télécommande : 
           16679162 
           ou
           17337810 
     - noBouton le n° de bouton de la télécommande
     - ON/OFF allumer ou éteindre la prise

## Réception de commandes radio (Obsolète)

Ce module reçoit les commandes de la part de la télécommande et les transmets sous forme de chaine binaire, via la librairie WiringPi et le module C radioReception

### Installation

[Installation du récepteur Radio sur GPIO Raspberry](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#recepteur-radio-pi)

### Compilation

Charger le script [radioReception.cpp](https://github.com/vzwingma/domotique/blob/master/commandes-radio/radioReception/radioReception.cpp) puis le compiler sur le Raspberry Pi avec la commande suivante : 

     g++ radioReception.cpp -o radioReception-lwiringPi

### Exécution

     sudo ./radioReception $pin


où 

     - pin est le pin OUT du GPIO connecté au récepteur
