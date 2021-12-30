# Réception des données de température et d'humidité
Ce module gère les données depuis le récepteur de température et d'humidité vers le Raspberry Pi

## Fonctions

Ce module est déclenché toutes les minutes par un script LUA dans Domoticz; celui-ci lit les données du capteur via une API exposée par un conteneneur Docker `vzwingmann/wiringpi:arm-dht11`. Celui ci contient la librairie WiringPi et le module C recepteurDHT11



### Installation

[Installation du récepteur DHT11 sur GPIO Raspberry](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#recepteur-de-temp%C3%A9rature-et-dhumidit%C3%A9-dht11)

Sur le Raspberry Pi, récupérer l'image depuis DockerHub : 

       docker pull vzwingmann/wiringpi:arm-dht11

puis créer le conteneur : 

     docker run --name=dht11 -d \
        --privileged \
        -p 9000:9000 \
        -p 9100:9100 \
        --device /dev/ttyAMA0:/dev/ttyAMA0 \
        --device /dev/mem:/dev/mem \
        -it vzwingmann/wiringpi:arm-dht11

### Compilation 
#### Docker

La compilation du conteneur est décrite [ici](https://github.com/vzwingma/docker_gpio/tree/dht11)

#### Exécutable recepteurDHT11 

Charger le script [reception.c](https://github.com/vzwingma/domotique/blob/master/receptionDHT11/reception.c) puis le compiler sur le Raspberry Pi avec la commande suivante : 

     g++ reception.c -o recepteurDHT11 -lwiringPi

### Exécution

     sudo ./recepteurDHT11 $pin

où `pin` est le pin OUT WiringPi du GPIO connecté au récepteur

Attention, il s'agit du n° [WiringPi](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#pins-wiringpi-des-gpio), et il doit s'agit d'un GPIO GCLK

#### Résultat

Le résultat du script est de la forme suivante : 

     {
        "temperature":"32.0",
        "humidite":"23.0",
         "log":"Humidite = 32.0 %, Température = 23.0 *C "
     }


La réponse est en JSON pour pouvoir être traitée par les autres modules