Cette page présente la gestion du Raspberry Pi

## Installation

- Flasher la carte SD grâce à l'installateur Raspberry Pi Imager 

   - Choisir la version "Raspberry Pi OS Lite 32-bits

![Flash Raspberry](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/raspberry-install.png)

   - Lancer l'écriture

- Brancher le Raspberry à l'alimentation et en ethernet. 

Au démarrage, il récupère une adresse IP dynamique. La console d'Orange permet de récupérer l'adresse IP allouée

- Connexion en SSH

L'accès SSH n'est pas directement accessible. Il faut l'activer dans la [configuration initiale](#configuration-intiale), via la console.

Le login mot de passe par défaut est `pi / raspberry`

## Configuration intiale

Lancer la commande :  `sudo raspi-config`

![Configuration Raspberry](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/raspberry-config.png)

Sélectionner les catégories suivantes : 

***
     8 Update

Lancer la mise à jour de raspi-config

***
     1 System Options / S1 Wireless Lan

- Configurer la connexion WiFi

***
     1 System Options / S3 Password

- Changer le mot de passe de l'utilisateur pi

***
     1 System Options / S4 Hostname

- Changer le nom de host du pi

***
     3 Interfaces Options / P2 SSH

Activer la connexion SSH

***

     5 Localisation Options

Configurer les informations de localisation  : 

     - locale :  fr_FR.UTF-8 UTF-8  
     - Timezone : Europe/Paris

***

- Sélectionner <Finish> pour finaliser l'installation

Redémarrer le Raspberry pour prendre en compte le nouveau nom de host : 

`sudo shutdown -r now`

- Modifier le mot de passe root : 

      - `sudo su -`
      - `passwd `

**Changer le mot de passe root**

## Mise à jour des paquets

Sous l'utilisateur pi : 
- Récupérer les packages mis à jour : `sudo apt-get update`
- Mettre à jour les packages : `sudo apt-get upgrade`
- Redémarrer : `sudo shutdown -r now`

## Mise à l'heure

Sous l'utilisateur pi : 
- Récupérer les packages mis à jour : `sudo apt-get update`
- Installer ntpdate : `sudo apt-get install ntpdate`
- Démarrer le démon ntp : `sudo service restart ntp`

## Paramétrage du wifi

#### Installation du dongle Wifi TP-Link TL-WN725N

Sous l'utilisateur root : 

     uname -a
     Linux domatique.com 3.18.11-v7+ #781 SMP PREEMPT Tue Apr 21 18:07:59 BST 2015 armv7l GNU/Linux

Noter le n° du noyau : **3.18.11-v7 #781**

Sur le site [www.raspberrypi.org](https://www.raspberrypi.org/forums/viewtopic.php?p=462982#p462982), trouver le nom du driver correspondant.

Ensuite, sous l'utilisateur root : 

     wget https://dl.dropboxusercontent.com/u/80256631/8188eu-v7-20150406.tar.gz
     tar xzf 8188eu-v7-2015yyzz.tar.gz
     ./install.sh

Ensuite redémarrer le raspberry : 

     shutdown -r now

Au redémarrage, l'interface `wlan0` apparait

     eth0      Link encap:Ethernet  HWaddr b8:27:eb:45:a7:8c
          inet adr:192.168.0.100  Bcast:192.168.0.255  Masque:255.255.255.0
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:262 errors:0 dropped:0 overruns:0 frame:0
          TX packets:254 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 lg file transmission:1000
          RX bytes:62847 (61.3 KiB)  TX bytes:27903 (27.2 KiB)

     lo        Link encap:Boucle locale
          inet adr:127.0.0.1  Masque:255.0.0.0
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 lg file transmission:0
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

     wlan0     Link encap:Ethernet  HWaddr c4:e9:84:10:02:5e
          UP BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 lg file transmission:1000
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)

#### Paramétrage du wifi

Editer le fichier `etc/network/interfaces` de la manière suivante : 

     auto lo

     iface lo inet loopback
     iface eth0 inet dhcp

     auto wlan0
     allow-hotplug wlan0
     iface wlan0 inet dhcp
     wpa-ssid "## SSID WIFI ##"
     wpa-psk "##MOT DE PASSE WIFI##"
     # wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
     iface default inet dhcp

Enregistrer et rebooter le Pi.