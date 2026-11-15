# Raspberry Pi — Passerelle Zigbee

> Dernière mise à jour : 15 novembre 2026. Le Raspberry Pi 3 héberge deCONZ et la clé USB ConBee III.

## Équipement

- **Modèle** : Raspberry Pi 3
- **Système** : Raspberry Pi OS Lite 64 bits (arm64)
- **Passerelle** : ConBee III, n° de série `DE03475794`
- **Firmware** : `0x26550900` ; protocole `0x010C`

## Connexion USB

La clé utilise une puce FTDI (VID:PID `0403:6015`). Le lien stable de l'hôte
`/dev/serial/by-id/usb-dresden_elektronik_ConBee_III_DE03475794-if00-port0`
pointe vers `/dev/ttyUSB0` et appartient à `root:dialout`. Le compose de deCONZ
passe ce lien au conteneur comme `/dev/ttyUSB0`.

L'ancienne configuration série GPIO/UART du RaspBee II n'est plus utilisée ;
voir [RaspBee II — ancienne configuration](Raspbee-II).

## Service deCONZ

Le service deCONZ est défini dans `_docker/envs/pi/domotique-compose.yml`.
Pour la configuration effective, consulter [Docker — Déploiement](Docker).

```bash
# Depuis la copie locale du dépôt qui contient le compose
docker compose -f _docker/envs/pi/domotique-compose.yml ps deconz
docker compose -f _docker/envs/pi/domotique-compose.yml logs -f deconz
```

## Sauvegarde

Effectuer une sauvegarde Phoscon après la migration et vérifier qu'elle est
conservée selon les pratiques de sauvegarde existantes. La procédure et
l'emplacement de sauvegarde ne sont pas détaillés ici ; voir
[ConBee III — passerelle deCONZ Zigbee](Raspbee-II-deCONZ).

## Ressources

- [Architecture](Architecture)
- [Docker — Déploiement](Docker)
- [ConBee III — passerelle deCONZ Zigbee](Raspbee-II-deCONZ)
