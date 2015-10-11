# Récepteur infrarouge de présence
Ce module gère les données depuis le récepteur PIR vers le Raspberry Pi

## Fonctions

Ce module est déclenché toutes les secondes ?; celui-ci lit les données du capteur via la librairie WiringPi et le module C recepteurPIR

### Installation

[Installation du récepteur PIR sur GPIO Raspberry](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#d%C3%A9tecteur-de-proximit%C3%A9-pir)

### Compilation

Charger le script [recepteurPIR.c](https://github.com/vzwingma/domotique/blob/master/receptionDHT11/reception.c) puis le compiler sur le Raspberry Pi avec la commande suivante : 

     g++ recepteurPIR.c -o recepteurPIR -lwiringPi

### Exécution

     sudo ./recepteurPIR $pin

où `pin` est le pin OUT WiringPi du GPIO connecté au récepteur

Attention, il s'agit du n° [WiringPi](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#pins-wiringpi-des-gpio), et il doit s'agit d'un GPIO GCLK

#### Résultat

Le résultat du script est 1 ou 0 

    1 : Une présence est détectée dans le champ du détecteur
    0 : Personne n'est détecté dans le champ du détecteur