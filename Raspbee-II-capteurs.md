# Capteurs Zigbee — Appairage et intégration

> Procédure pour ajouter un nouveau capteur Zigbee (Xiaomi, IKEA, etc.) via Phoscon et le remonter dans Domoticz. Le réseau en service utilise une ConBee III sur deCONZ.

## Prérequis

- Service **deCONZ (Phoscon)** actif et accessible
- Plugin **Phoscon deCONZ** configuré dans Domoticz
- Capteur Zigbee compatible en mode d'appairage

## 1. Appairer le capteur dans Phoscon

1. Ouvrir l'interface **Phoscon** : `http://<HOTE_DECONZ>:9102/` (sur le réseau local)
2. Naviguer vers **Devices** (ou **Capteurs**)
3. Cliquer sur le **symbole +** (Add device)

<img width="287" height="82" alt="image" src="https://github.com/user-attachments/assets/ca92e818-686f-4b94-a42a-e514b8807b35" />

4. Lancer le capteur en mode d'appairage (bouton reset ou procédure constructeur)
5. Attendre la détection dans Phoscon

<img width="860" height="511" alt="image" src="https://github.com/user-attachments/assets/77413476-2ea5-440b-b7c3-60dc1f10ab96" />

6. Valider quand le capteur apparaît dans la liste

<img width="1098" height="245" alt="image" src="https://github.com/user-attachments/assets/ed56a80b-2c09-49d3-bf19-bc72185cf0f9" />

## 2. Faire remonter le capteur dans Domoticz

1. Se connecter à **Domoticz** sur son hôte NAS, en utilisant l'URL configurée pour l'installation
2. Aller dans **Paramètres → Système → Matériels → Dispositifs**
3. Cocher **Accepter de nouveaux dispositifs**

<img width="595" height="208" alt="image" src="https://github.com/user-attachments/assets/6faf7a2f-2740-4e31-b69f-e8c0da4e2c38" />

4. Aller dans **Configuration → Matériel**
5. Sélectionner le matériel **Phoscon GW**
6. Modifier un paramètre quelconque (ex: délai d'inactivité), puis cliquer sur **Modifier** pour redémarrer

<img width="345" height="73" alt="image" src="https://github.com/user-attachments/assets/9a3d5fa6-d299-4f13-8be6-1df087fae20a" />

7. Aller dans **Configuration → Dispositifs**
8. Chercher le capteur dans la liste (filtrer par **Phoscon GW**)

<img width="1474" height="172" alt="image" src="https://github.com/user-attachments/assets/1f846d23-bf20-4361-b2da-1d3dd65b1bb6" />

9. Cliquer sur la **flèche verte** pour accepter le capteur

## 3. Afficher le capteur dans les tableaux de bord

1. Aller dans **Utilisateurs**
2. Cliquer sur **Paramétrer les dispositifs**

<img width="323" height="35" alt="image" src="https://github.com/user-attachments/assets/bc0db5a7-80ff-4ff3-b3c8-33fe126d32d2" />

3. Déplacer le capteur de la colonne gauche vers la colonne droite

<img width="631" height="135" alt="image" src="https://github.com/user-attachments/assets/f7620b72-d490-4237-b81a-a2dc0ab52e7f" />

## 4. Intégrer le capteur aux scripts dzVents (température/humidité)

Pour les capteurs **Température+Humidité**, créer un device virtuel :

1. Aller dans **Configuration → Matériel**
2. Ajouter un capteur virtuel (type **Température+Humidité**)
   - **Nom** : `Temp+H - <nom_pièce>`
   - **Type** : `Température+Humidité`

<img width="432" height="254" alt="image" src="https://github.com/user-attachments/assets/97855197-5335-41a0-9956-f3c87722e1d0" />

3. Aller dans **Configuration → Événements**
4. Éditer le script `Devices_TempHumidity.lua`
5. Ajouter le nom du capteur Zigbee dans le trigger `devices` :

```lua
return {
    on = {
        devices = { 
            'Température - <nom>',
            'Température - <nouveau_capteur>'
        }
    },
    -- ... reste du script
}
```

## Capteurs Zigbee compatibles

| Marque | Modèle | Type | Notes |
|---|---|---|---|
| **Xiaomi** | Mi Temperature/Humidity | Temp+Hum | Très fiable |
| **IKEA TRADFRI** | E1603/E1645 | Temp+Hum | Bon marché |
| **Philips Hue** | Motion Sensor | PIR | Excellente portée |
| **Sonoff** | SNZB-02 | Temp+Hum | Bon rapport prix |
| **Aqara** | WSDCGQ11LM | Temp+Hum | Équivalent Xiaomi |

**Ressource :** [Liste de compatibilité deCONZ](https://phoscon.de/en/conbee/compatible-devices)

## Dépannage

| Problème | Cause | Solution |
|---|---|---|
| Capteur n'apparaît pas dans Phoscon | Appairage échoué | Recommencer la procédure d'appairage, vérifier portée Zigbee |
| Capteur dans Phoscon mais pas Domoticz | Plugin deCONZ non configuré | Vérifier Settings Hardware → Phoscon GW actif + forcez redémarrage |
| Mesures ne remontent pas | Device accepté mais non activé | Allez Configuration → Dispositifs → flèche verte pour activer |
| Déconnexions fréquentes | Portée Zigbee insuffisante | Ajouter un répéteur Zigbee intermédiaire |

## Ressources

- [ConBee III — Passerelle deCONZ Zigbee](Raspbee-II-deCONZ)
- [Dépannage de la passerelle ConBee III](Raspbee-II-deCONZ)
- [Domoticz — Intégration plugins](Domoticz)
- [Scripts dzVents — Température/Humidité](Domoticz-Scripts-DzVents)
