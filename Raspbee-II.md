# Raspbee II

## Installation physique

La passerelle Raspbee II est branchée sur le Raspberry Pi conformément à la documentation constructeur.

![Raspbee2 on Pi](https://github.com/vzwingma/domotique/wiki/images/raspbee2-on-pinheader.png)

## Configuration Raspberry Pi

Le port série doit être libéré pour le Raspbee II. Voir la page [Raspberry-Pi](Raspberry-Pi#configurer-le-port-série).

## deCONZ

La passerelle est pilotée par le conteneur [Raspbee-II-deCONZ](Raspbee-II-deCONZ), qui expose Phoscon sur `9102` et le WebSocket sur `9143`.
