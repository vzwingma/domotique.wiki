Cette page présente la gestion du Raspberry Pi

#### Installation

- Brancher le Raspberry à l'alimentation et en ethernet. 

      Au démarrage, il récupère une adresse IP dynamique. La console Freebox OS permet de récupérer l'adresse IP allouée

- Connexion en SSH

      L'accès SSH est directement accessible. Le login mot de passe par défaut est pi/raspberry.

#### Configuration intiale

Lancer la commande :  `sudo raspi-config`
![Configuration Raspberry](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/raspberry-config.png)

Sélectionner les catégories suivantes : 
- 8) Advanced Options
     - Update tools

- 2) Changement du mot de passe de l'utilisateur pi

       **Modifier le mot de passe de l'utilisateur pi**

- 4) Internalisation Options
     - locale :  fr_FR.UTF-8 UTF-8  
     - Timezone : Europe/Paris

- 8) Advanced Options
     - Hostname : domatique.terrier.com

- Sélectionner <Finish> pour finaliser l'installation

Redémarrer le Raspberry pour prendre en compte le nouveau nom de host : 

`sudo shutdown -r now`

- Modifier le mot de passe root : 
      - `sudo su -`
      - `passwd `
**Changer le mot de passe root**

#### Mise à jour des paquets

Sous l'utilisateur pi : 
- Récupérer les packages mis à jour : `sudo apt-get update`
- Mettre à jour les packages : `sudo apt-get upgrade`
- Redémarrer : `sudo shutdown -r now`

#### Mise à l'heure
Sous l'utilisateur pi : 
- Récupérer les packages mis à jour : `sudo apt-get update`
- Installer ntpdate : `sudo apt-get install ntpdate`
- Démarrer le démon ntp : `sudo service restart ntp`