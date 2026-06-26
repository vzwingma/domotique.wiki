# Ajouter un capteur ZigBee

Cette procédure décrit l'ajout d'un capteur ZigBee dans Phoscon, puis sa déclaration dans Domoticz.

## Prérequis

- Phoscon / deCONZ est accessible.
- Le plugin Raspbee II est déjà configuré dans Domoticz.
- Le capteur est prêt à être appairé.

## 1. Appairer le capteur dans Phoscon

1. Se connecter à l'interface Phoscon.
2. Ouvrir le menu `Capteur`.
3. Cliquer sur `Ajouter un Capteur`.

<img width="287" height="82" alt="image" src="https://github.com/user-attachments/assets/ca92e818-686f-4b94-a42a-e514b8807b35" />

4. Lancer la procédure d'appairage ZigBee sur le capteur.
5. Attendre la détection du périphérique dans Phoscon.

<img width="860" height="511" alt="image" src="https://github.com/user-attachments/assets/77413476-2ea5-440b-b7c3-60dc1f10ab96" />

6. Vérifier que le nouveau capteur apparaît bien dans la liste.

<img width="1098" height="245" alt="image" src="https://github.com/user-attachments/assets/ed56a80b-2c09-49d3-bf19-bc72185cf0f9" />

## 2. Faire remonter le capteur dans Domoticz

1. Se connecter à Domoticz.
2. Aller dans `Paramètres / Système / Matériels / Dispositifs`.
3. Cocher `Accepter de nouveaux dispositifs`.

<img width="595" height="208" alt="image" src="https://github.com/user-attachments/assets/6faf7a2f-2740-4e31-b69f-e8c0da4e2c38" />

4. Aller dans `Configuration / Matériel`.
5. Sélectionner le matériel `Phoscon GW`.
6. Modifier un paramètre quelconque, par exemple le délai d'inactivité, puis cliquer sur `Modifier` pour forcer le redémarrage du composant.

<img width="345" height="73" alt="image" src="https://github.com/user-attachments/assets/9a3d5fa6-d299-4f13-8be6-1df087fae20a" />

7. Aller dans `Configuration / Dispositifs`.
8. Repérer le capteur dans la liste des équipements rattachés à `Phoscon GW`.

<img width="1474" height="172" alt="image" src="https://github.com/user-attachments/assets/1f846d23-bf20-4361-b2da-1d3dd65b1bb6" />

9. Cliquer sur la flèche verte pour ajouter le capteur aux dispositifs utilisés par Domoticz.

## 3. Afficher le capteur dans les tableaux de bord

1. Aller dans `Utilisateurs`.
2. Cliquer sur `Paramétrer les dispositifs`.

<img width="323" height="35" alt="image" src="https://github.com/user-attachments/assets/bc0db5a7-80ff-4ff3-b3c8-33fe126d32d2" />

3. Déplacer le nouveau capteur de la colonne de gauche vers la colonne de droite pour l'afficher dans les tableaux de bord.

<img width="631" height="135" alt="image" src="https://github.com/user-attachments/assets/f7620b72-d490-4237-b81a-a2dc0ab52e7f" />

## 4. Ajouter le capteur dans le script Température & Humidité

1. Aller dans `Configuration / Matériel`.
2. Ajouter un capteur virtuel 

<img width="1192" height="46" alt="image" src="https://github.com/user-attachments/assets/713c16ad-4fdc-4900-b2d4-e5e91fe0cf69" />

3. Saisir le type : 

- `Nom` : `Temp+H - <nom>`
- `Type de capteur` : `Température+Humidité`

<img width="432" height="254" alt="image" src="https://github.com/user-attachments/assets/97855197-5335-41a0-9956-f3c87722e1d0" />

4. Aller dans `Configuration / Evénements`.

- Editer le script `Devices_TempHumidity`, en ajoutant le nom du nouveau capteur de temperature

```lua
-- ## Scripts de mise à jour des devices virtuels Temp+Humidité à partir des valeurs des devices jumeaux numériques des capteurs Xioamo
-- Appelé pour chaque mise à jour des jumeaux numériques Température
return {
    on = {
        devices = { 'Température - <nom>' }
    },
```

## Vérification

- Le capteur apparaît dans `Configuration / Dispositifs`.
- Le capteur remonte dans les vues de Domoticz.
- Les mesures associées commencent à se mettre à jour.

## Dépannage

- Si le capteur n'apparaît pas dans Phoscon, recommencer la procédure d'appairage sur le capteur.
- Si le capteur apparaît dans Phoscon mais pas dans Domoticz, vérifier que `Accepter de nouveaux dispositifs` est bien activé.
- Si Domoticz ne voit toujours rien, forcer à nouveau le redémarrage du matériel `Phoscon GW`.
