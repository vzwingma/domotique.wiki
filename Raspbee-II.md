## Installation physique 

La passerelle doit est installée sur le Raspberry conformément à la procédure décrite [ici](https://phoscon.de/en/raspbee2/install#connection) : 

![Raspbee2 on Pi](https://github.com/vzwingma/domotique/wiki/images/raspbee2-on-pinheader.png)

## Configuration sur le Raspberry 3

Pour que la passerelle fonctionne correctement, il est nécessaire d'inverser l'affectation du bluetooth sur le port série , suivant la procédure décrite [ici](Raspberry-Pi#configurer-le-port-série)

## Mise à jour du firmware

Le firmware peut et doit ? être mis à jour pour bien fonctionner. Cela est réalisé par l'intermédiaire du module [deCONZ](Raspbee-II-deCONZ), déployé dans une image docker. La procédure est [ici](Raspbee-II-deCONZ#mise-%C3%A0-jour-du-firmware)