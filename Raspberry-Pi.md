# Raspberry Pi

Cette page regroupe les prérequis système du Raspberry Pi qui héberge la stack domotique.

## Installation initiale

- flasher une image `Raspberry Pi OS Lite` avec Raspberry Pi Imager
- brancher le Pi en réseau et alimentation
- activer SSH et définir un mot de passe non par défaut
- configurer le fuseau horaire `Europe/Paris`

## Configurer le port série

Le Raspbee II utilise `ttyAMA0`. Sur Raspberry Pi 3, il faut désactiver le bluetooth et activer l'UART :

```ini
[all]
dtoverlay=pi3-disable-bt
enable_uart=1
```

Après reboot, vérifier que `serial0 -> ttyAMA0`.

## Docker

La stack applicative repose sur Docker et Docker Compose.

- installer Docker
- ajouter l'utilisateur `pi` au groupe `docker`
- installer Docker Compose si nécessaire

## Réseau et accès

- le Pi reçoit une IP DHCP sur le réseau local
- le proxy HTTPD et deCONZ exposent les ports utilisés par la stack
