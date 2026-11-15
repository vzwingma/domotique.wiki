# ConBee III — passerelle deCONZ Zigbee

> Dernière mise à jour : 15 novembre 2026. La ConBee III a remplacé le RaspBee II sur le Raspberry Pi 3.

## Rôle et matériel

deCONZ (Phoscon) gère le réseau Zigbee et expose une API REST ainsi qu'un WebSocket utilisé par Domoticz. La passerelle est une clé USB ConBee III de dresden elektronik :

| Propriété | Valeur |
|---|---|
| Matériel | ConBee III |
| N° de série | `DE03475794` |
| USB VID:PID | `0403:6015` (FTDI) |
| Firmware | `0x26550900` |
| Protocole | `0x010C` |
| Réseau Zigbee | Canal `15`, bridgeid `00212EFFFF064CFD` |

Le réseau Zigbee existant a été repris lors de la migration, sans réappairage des équipements.

## Déploiement Docker

Le service de production est défini dans `_docker/envs/pi/domotique-compose.yml`. Il utilise l'image `deconzcommunity/deconz:latest` ; la version observée en service après migration est **2.33.2**.

| Propriété | Configuration en service |
|---|---|
| Interface Phoscon | HTTP, port `9102` |
| WebSocket Domoticz | port `9143` |
| Lien série hôte | `/dev/serial/by-id/usb-dresden_elektronik_ConBee_III_DE03475794-if00-port0` |
| Périphérique dans le conteneur | `/dev/ttyUSB0` |
| Vitesse | `115200` (`DECONZ_BAUDRATE`) |
| Volume de configuration | `/home/pi/appli/deCONZ:/opt/deCONZ` |
| Accès au périphérique | groupe `dialout` ajouté au conteneur |
| Redémarrage | `unless-stopped` |

Le compose passe le lien stable de l'hôte dans le conteneur sous `/dev/ttyUSB0`. Il configure `DECONZ_DEVICE=/dev/ttyUSB0`, `DECONZ_BAUDRATE=115200`, `DECONZ_WEB_PORT=9102`, `DECONZ_WS_PORT=9143` et `DECONZ_UPNP=0`. Consulter le compose pour l'adresse d'écoute des ports publiés, les volumes et les autres options effectives.

## Accès et intégration Domoticz

- **Phoscon** : ouvrir `http://<HOTE_DECONZ>:9102/` depuis le réseau local.
- **Domoticz** : exécuté dans Docker sur le NAS.
- **Matériel Domoticz** : `Phoscon GW`.
- **Plugin** : Domoticz-deCONZ (Smanar), version `1.0.35`.
- **Connexion** : WebSocket de deCONZ sur le port `9143`.

Les nouveaux périphériques Zigbee sont appairés dans Phoscon puis acceptés dans Domoticz. Voir [Capteurs Zigbee — Appairage et intégration](Raspbee-II-capteurs).

## Dépannage

### Ampoules Hue signalées comme zombies

Après la migration, des ampoules Philips Hue privées d'alimentation par leur interrupteur mural ont produit dans les journaux des messages tels que `discovery for zombie` et `drop request to zombie`. Les commandes n'aboutissaient pas. Le rétablissement de leur alimentation les a rendues accessibles. Laisser leurs interrupteurs muraux en position allumée afin qu'elles restent alimentées.

Pour retrouver un appareil par son IEEE, cette recherche examine le champ `uniqueid` de chaque entrée des ressources REST `lights` et `sensors` :

```bash
APIKEY='<APIKEY>'
IEEE='<IEEE_A_RECHERCHER>'
for resource in lights sensors; do
  curl -fsS "http://<HOTE_DECONZ>:9102/api/${APIKEY}/${resource}" |
    jq -r --arg resource "$resource" --arg ieee "$IEEE" '
      to_entries[]
      | select((.value.uniqueid // "" | ascii_downcase) | contains($ieee | ascii_downcase))
      | "\($resource) \(.key) \(.value.name // "") uniqueid=\(.value.uniqueid)"
    '
done
```

Remplacer localement les marqueurs par les valeurs de son installation. Ne pas inscrire de clé API réelle ni d'adresse d'API privée dans la documentation.

### Prise `lumi.plug.maeu01`

La prise `lumi.plug.maeu01` (IEEE `0x54EF441000212EB6`) ne dispose pas de DDF dans deCONZ `2.33.2`. Le journal peut donc indiquer `No consumption sensor found`. La commande marche pour on/off, mais la mesure de consommation n'est pas disponible dans cette configuration.

### Messages non bloquants observés

- `Reboot failed: Operation not permitted` est attendu dans le contexte du conteneur et n'indique pas à lui seul un échec de la passerelle.
- L'erreur de découverte `phoscon.de` de type `Bad Gateway` n'a pas bloqué le fonctionnement observé.

## Maintenance après migration

- **Clés API** : 15 clés inutilisées avaient été constatées. Vérifier qu'une clé n'est utilisée par aucun client avant de la supprimer ; ne jamais publier leur valeur.
- **Sauvegarde Phoscon** : effectuer une sauvegarde après migration et vérifier qu'elle est conservée selon les pratiques de sauvegarde existantes.

## Ancienne configuration

Le RaspBee II GPIO/UART, ses réglages série et son ancienne procédure de mise à jour du firmware ne sont plus en service. Les détails matériels historiques sont conservés dans [RaspBee II — ancienne configuration](Raspbee-II).

## Ressources

- [Raspberry Pi — Configuration](Raspberry-Pi)
- [Docker — Déploiement](Docker)
- [Domoticz](Domoticz)
- [Capteurs Zigbee — Appairage et intégration](Raspbee-II-capteurs)
- [Documentation deCONZ](https://phoscon.de/deconz)
- [deCONZ Community sur GitHub](https://github.com/deconz-community/deconz-docker)
