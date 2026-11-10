# deCONZ — Passerelle Zigbee

> Dernière mise à jour : novembre 2026. Service déployé sur Raspberry Pi.

## Rôle

**deCONZ** (Phoscon) fournit la **passerelle Zigbee** pour le Raspbee II. C'est le point d'entrée pour tous les capteurs et équipements Zigbee dans le système domotique.

Responsabilités :
- manager le réseau Zigbee (appairage, supervision, routing)
- exposer l'API REST + WebSocket
- intégration avec Domoticz via le plugin officiel deCONZ

## Déploiement Docker

Service défini dans `_docker/domotique-compose.yml` :

| Propriété | Valeur |
|---|---|
| **Image** | `deconzcommunity/deconz:latest` |
| **Ports** | `9102` (HTTP Phoscon), `9143` (HTTPS WebSocket) |
| **Device** | `/dev/ttyAMA0` (Raspbee II UART) |
| **Volumes** | `/dev/ttyAMA0`, `/opt/deCONZ/` (config persistée) |
| **Redémarrage** | `always` |

## Accès

### Interface Web (Phoscon)
- **URL locale** : `http://localhost:9102/` (sur le Pi)
- **URL LAN** : `http://192.168.1.10:9102/` (depuis autre machine)
- **Authentification** : Basic Auth (configurée au premier accès)

### Plugin Domoticz
- **Connexion** : `https://deconz:9143` (réseau Docker)
- **API Key** : Générée lors du premier appairage Domoticz

## Configuration Domoticz

Pour intégrer deCONZ à Domoticz :

1. **Ouvrir** Domoticz → Settings → Hardware
2. **Ajouter device** :
   - Type : `Phoscon deCONZ (Community Plugin)`
   - Host : `deconz` (nom DNS du container)
   - Port : `9143`
   - API Key : Généré lors du handshake
3. **Save & Activate**

Les capteurs Zigbee appairés apparaîtront automatiquement comme devices Domoticz.

## Appairage capteurs Zigbee

### Depuis l'interface Phoscon
1. Ouvrir `http://192.168.1.10:9102/`
2. Naviguer vers **Devices**
3. Cliquer sur le **symbole +** en haut à droite
4. Mettre le capteur en mode d'appairage (bouton reset)
5. Valider le nouvel device dans deCONZ

### Depuis Domoticz
- Les devices apparaîtront automatiquement dans Domoticz une fois appairés dans deCONZ

## Capteurs supportés

Le Raspbee II + deCONZ supportent les équipements Zigbee standard :

| Type | Exemples | Rôle |
|---|---|---|
| **Température/Humidité** | Sensors Xiaomi, IKEA TRADFRI | Capteurs pièce |
| **Mouvement** | PIR Zigbee standard | Détection présence |
| **Ouvertures** | Détecteurs portes/fenêtres | Supervision sécurité |
| **Lumière** | Ampoules Philips Hue, IKEA, etc. | Éclairage intelligent |
| **Interrupteurs** | Télécommandes Zigbee | Commande manuelle |

## Logs

```bash
# Logs du container deCONZ
docker compose -f _docker/domotique-compose.yml logs deconz

# Exemple de bootstrap réussi :
# COM timeout query bootloader, assume application
# Device firmware version 0x26610700 RaspBee II
# unlocked max nodes: 200
```

## Mise à jour du Firmware Raspbee II

Rarement nécessaire. Procédure si firmware obsolète (cf. logs ou comparaison avec version disponible) :

```bash
# Arrêter deCONZ
docker compose -f _docker/domotique-compose.yml stop deconz

# Lancer le flasher (interactif)
docker run -it --rm --entrypoint "/firmware-update.sh" \
  --privileged --cap-add=ALL \
  -v /dev/ttyAMA0:/dev/ttyAMA0 \
  -v /lib/modules:/lib/modules \
  -v /sys:/sys \
  deconzcommunity/deconz

# Sélectionner le device : /dev/ttyAMA0
# Sélectionner le firmware : deCONZ_RaspBeeII_0x26690700.bin.GCF (ou plus récent)
# Valider (Y) et attendre la fin du flashing

# Redémarrer deCONZ
docker compose -f _docker/domotique-compose.yml start deconz
```

**Attention :** Le flashing peut prendre plusieurs minutes. Ne pas interrompre.

## Backup & Restore

```bash
# Backup configuration deCONZ
docker compose -f _docker/domotique-compose.yml exec deconz \
  tar -cz /opt/deCONZ/ > deconz-backup.tar.gz

# Restore (optionnel)
# Réimporter les fichiers depuis deconz-backup.tar.gz dans le volume persistant
```

## Supervision

### Health checks
- Vérifier que le service répond : `curl -s http://localhost:9102/api/config`
- Vérifier que le plugin Domoticz voit deCONZ : Domoticz Settings → Hardware → Phoscon statut

### Indicateurs de santé
- **Appairage bloqué** : Vérifier port série `/dev/ttyAMA0`
- **Perte capteurs** : Vérifier la portée Zigbee (< 100 m LOS, avec répéteurs)
- **API lente** : Vérifier charge CPU + charge réseau

## Ressources

- [Lien deCONZ officiel](https://phoscon.de/deconz)
- [Repository GitHub deCONZ Community](https://github.com/deconz-community/deconz-docker)
- [Capteurs Zigbee — liste de compatibilité](Raspbee-II-capteurs)
- [Raspberry Pi — Configuration](Raspberry-Pi)
- [Domoticz — Intégration plugins](Domoticz)