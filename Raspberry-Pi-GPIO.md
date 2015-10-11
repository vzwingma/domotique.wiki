Cette page présente l'interface avec les pins (GPIO) du Raspberry Pi qui va permettre d'écouter le récepteur radio et également envoyer des commandes radio.

- [GPIO Raspberry Pi](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#gpio)
- [Recepteur Radio](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#recepteur-radio-pi)
- [Emetteur Radio](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#emetteur-radio-pi)
- [Recepteur de température et d'humidité](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#recepteur-de-temp%C3%A9rature-et-dhumidit%C3%A9-dht11)

# GPIO

## Map des GPIO du Raspberry 2

L'image suivante présente les pins du Pi. Le sens des broches est lorsque les pins sont en haut à droite de la carte
![GPIO](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/GPIO_Pi2.png)
(imprimer à 17% d'un A4)

Une carte interractive est disponible [ici](http://pi.gadgetoid.com/pinout)

L'interface est réalisée via la librairie [WiringPI](http://wiringpi.com/)  (thanks to Gordon Henderson)

## Installation

L'installation est reprise de la procédure décrite sur [wiringpi.com](http://wiringpi.com/download-and-install/)

     sudo apt-get install git-core
     mkdir -p ~/appli/
     cd ~/appli/
     git clone git://git.drogon.net/wiringPi
     cd wiringPi
     git pull origin
     ./build

Test de l'installation

     gpio -v

> gpio version: 2.26
> Copyright (c) 2012-2015 Gordon Henderson
> This is free software with ABSOLUTELY NO WARRANTY.
> For details type: gpio -warranty

> Raspberry Pi Details:
>   Type: Model 2, Revision: 1.1, Memory: 1024MB, Maker: Sony

## Information sur tous les GPIO ##

     gpio readall

La commande ci dessus doit présenter la liste des IO du Raspberry

### Pins WiringPi des GPIO ###
![GPIO WiringPi](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/gpio_wiring_pi.png)


Choisir un pin GPIOx dont le mode est IN. (le niveau par défaut sera 0)

# Recepteur Radio Pi

## Schéma électrique
Le branchement est le suivant : 

![Récepteur / Raspberry](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/RecepteurPi.png)

## Commandes
Le récepteur est branché sur le GPIO 27 (pin physique #13, wiringPi #2)

Pour commander le GPIO, il doit être en mode IN; pour cela lancer la commande 

     gpio mode #WiringPI #in/out : 

ce qui donne

     gpio mode 2 in

Pour tester, utiliser la commande

     gpio read #WiringPI

ce qui donne l'état 0 ou 1 du GPIO


# Emetteur Radio Pi
## Schéma électrique
Le branchement est le suivant : 

![Emetteur / Raspberry](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/EmetteurPi.png)

L'émetteur est branché sur le GPIO 17 (pin physique #11, wiringPi #0)

## Commandes unitaire d'émission
Pour commander le GPIO, il doit être en mode OUT; pour cela lancer la commande 

     gpio mode #WiringPI in ou out : 

ce qui donne

     gpio mode 0 out

Pour tester, utiliser la commande

     gpio write #WiringPI 0 ou 1

ce qui donne 

     gpio write 0 1
     gpio write 0 0

Cela doit allumer puis éteindre la led.

## Commandes vers les prises Chacon DIO

Le programme [radioEmission](https://github.com/vzwingma/domotique/tree/master/radioEmission) d'[Idleman](http://blog.idleman.fr/raspberry-pi-12-allumer-des-prises-distance/) utilise les commandes gpio décrites ci dessus pour envoyer les commandes "on/off" vers les prises Chacon.

Le fichier [radioEmission.cpp](https://github.com/vzwingma/domotique/blob/master/radioEmission/radioEmission.cpp) est le script C++ de commande de radioEmission.

Les temporisations sont les suivantes : 

* 1 : 281μs haut puis 1346μs bas
* 0 : 281μs haut puis 281μs bas
* 1er verrou : 9900μs
* 2ème verrou : 2772μs

### Compilation : 
La commande de compilation est la suivante : 

     g++ radioEmission.cpp -o radioEmission -lwiringPi

### radioEmission
Le script prend 4 paramètres :  

     - pin : le numéro de pin WiringPi coté Raspberry Pi 
     - code télécommande : code de la télécommande vers les prises Chacon
     - n° du bouton de la télécommande (0 à 2)
     - état : on ou off

Attention pour le premier paramètre, il s'agit du n° [WiringPi](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#pins-wiringpi-des-gpio)

# Recepteur de température et d'humidité (DHT11)
## Schéma électrique
Le branchement est le suivant : 

![Emetteur / Raspberry](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/RecepteurDHT11.png)

L'émetteur est branché sur le GPIO 04 (pin physique #07, wiringPi #07)

## Interface logicielle
L'interface est réalisée par le [module de réception de la température et d'humidité] (https://github.com/vzwingma/domotique/wiki/_Module-Temp%C3%A9rature) `recepteurDHT11` écrit en C.

### Exécution: 
La commande d'exécution est la suivante : 

      sudo ./recepteurDHT11 7


# Détecteur de proximité (PIR)
## Schéma électrique
Le branchement est le suivant : 

![Emetteur / Raspberry](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/RecepteurPIR.png)

L'émetteur est branché sur le GPIO 18 (pin physique #12, wiringPi #1)

## Script de réception
Le fichier `recepteurPIR` est le [script C](https://github.com/vzwingma/domotique/blob/master/receptionDHT11/reception.c) de réception de l'état de présence.

### Compilation : 
La commande de compilation est la suivante : 

     g++ recepteurDHT11.c -o recepteurDHT11 -lwiringPi

## recepteurDHT11
Le script prend 1 paramètre :  

     - pin : le numéro de pin WiringPi coté Raspberry Pi 

Attention pour le premier paramètre, il s'agit du n° [WiringPi](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#pins-wiringpi-des-gpio), et il doit s'agit d'un GPIO GCLK