# Récepteur infrarouge de présence
Ce module gère les données depuis le récepteur PIR vers le Raspberry Pi

## Fonctions

Ce module est déclenché en boucle infinie par un script sh. Celui-ci lit les données du capteur via la librairie WiringPi et envoie les changements d'état vers Domoticz.

### Installation

[Installation du récepteur PIR sur GPIO Raspberry](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#d%C3%A9tecteur-de-proximit%C3%A9-pir)

### Compilation

Le module utilisé est l'utilitaire GPIO [WiringPi](http://wiringpi.com/)

### Exécution

     sudo ./gpio read $pin

où `pin` est le pin OUT WiringPi du GPIO connecté au récepteur

Attention, il s'agit du n° [WiringPi](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#pins-wiringpi-des-gpio)

#### Résultat

Le résultat du script est 1 ou 0 

    1 : Une présence est détectée dans le champ du détecteur
    0 : Personne n'est détecté dans le champ du détecteur