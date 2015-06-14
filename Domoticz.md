# Domoticz

L'IHM de gestion domotique est basée sur l'application [Domoticz](http://www.domoticz.com/)

La documentation en [PDF](http://www.domoticz.com/DomoticzManual.pdf)

## Installation

Domoticz est installé sur le Raspberry PI via le package [tar.gz](http://domoticz.sourceforge.net/beta/domoticz_linux_armv7l.tgz). Il est également possible d'utiliser une image sur carte SD spécifique avec Domoticz préinstallé.

La procédure est décrite [ici](http://www.domoticz.com/wiki/Installing_and_running_Domoticz_on_a_Raspberry_PI)

     sudo apt-get update
     sudo apt-get upgrade
     sudo reboot

puis au redémarrage 

     sudo rpi-update
     sudo reboot

puis au redémarrage 

     sudo apt-get install cmake make gcc g++ libboost-dev libboost-thread-dev libboost-system-dev libboost-python-dev libssl-dev subversion curl libcurl4-openssl-dev libusb-dev

     mkdir domoticz
     cd domoticz
     wget http://domoticz.sourceforge.net/beta/domoticz_linux_armv7l.tgz
     tar xvfz domoticz_linux_armv7l.tgz
     rm domoticz_linux_armv7l.tgz

Préparer domoticz pour démarrer avec le Pi

     sudo cp domoticz.sh /etc/init.d
     sudo chmod +x /etc/init.d/domoticz.sh
     sudo update-rc.d domoticz.sh defaults

Enfin éditer le fichier de configuration pour : 
- modifier le chemin vers Domoticz (variable DAEMON)
- modifier le port exposé par l'application (8080 dans la variable DAEMON_ARGS)
- définir le chemin vers le fichier de log

Utiliser la commande suivante : 

      sudo vi /etc/init.d/domoticz.sh

Ajouter la fonction suivante, juste après la ligne `### END INIT INFO`

     timestamp() {
       date +"%a"
     }

Modifier les variables suivantes : 

     > USERNAME=pi
     > DAEMON=/home/$USERNAME/domoticz/$NAME
     > DAEMON_ARGS="-daemon -www 8080 -sslwww 443 -log /home/pi/appli/domoticz/logs/domoticz.$(timestamp)log

## Configuration Domoticz

Télécharger la configuration de la database, puis dans Domoticz (Configuration / Paramètres / Sauvegarde/restauration) et importer la database

### Script SSL 

     aptitude install -y libapache2-mod-proxy-html libxml2-dev

     a2enmod proxy
     a2enmod proxy_http
     a2enmod ssl
     a2enmod proxy_ajp
     a2enmod rewrite
     a2enmod deflate
     a2enmod headers
     a2enmod proxy_balancer
     a2enmod proxy_connect
     a2enmod proxy_html

Editer le fichier de configuration : 

     sudo vi /etc/apache2/sites-enabled/000-default.conf

comme ceci : 

     Listen 8443
     
     NameVirtualHost *:8443
     <VirtualHost *:8443>
     
     #    SSLEngine On

         # Set the path to SSL certificate
         # Usage: SSLCertificateFile /path/to/cert.pem
     #    SSLCertificateFile /etc/apache2/ssl/domotique2.raspberry.pi.pem
     
         # Servers to proxy the connection, or;
         # List of application servers:
         # Usage:
         # ProxyPass / http://[IP Addr.]:[port]/
         # ProxyPassReverse / http://[IP Addr.]:[port]/
         # Example:
         ProxyPass / http://0.0.0.0:8080/
         ProxyPassReverse / http://0.0.0.0:8080/
     </VirtualHost>


## Scripts LUA et Bash

#### Conception 
La page de description des scripts est [ici](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA)

#### Installation des scripts

**Pré-requis : Installation de JQ**

     curl -O http://stedolan.github.io/jq/download/source/jq-1.4.tar.gz
     tar xfvz jq-1.4.tar.gz
     cd jq-1.4
     ./configure
     make
     sudo make install

Remarque : L'archive est également sur le [dépôt](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/jq-1.4.tar.gz)


##### Scripts 
 
     mkdir -p ~/appli/domoticz/scripts/bash
     chmod 777 ~/appli/domoticz/scripts/bash
     mkdir -p ~/appli/domoticz/scripts/logs
     chmod 777 ~/appli/domoticz/scripts/logs

- Copier les [scripts LUA](https://github.com/vzwingma/domotique/tree/master/domoticz/scripts/lua) dans ~ domoticz/scripts/lua
- Copier les [scripts SH](https://github.com/vzwingma/domotique/tree/master/domoticz/scripts/bash) dans ~ domoticz/scripts/bash
- Les rendre executable par root

     cd ~/appli/domoticz/scripts/bash
     chmod 777 *.sh

- Dans Domoticz, ouvrir la page "User Variables", et ajouter les variables suivantes : 

Les variables sont les suivantes : 

![Configuration UserVars](https://raw.githubusercontent.com/wiki/vzwingma/domotique/images/conf_vars.png)

Regarder les logs dans Domoticz pour vérifier qu'ils sont bien exécutés.

# Application [YANA](http://easydomoticz.com/domoticz-et-yana/) (Commande vocale) 

     mkdir ~/appli/yana
     cd ~/appli/yana
     sudo apt-get install php5-curl
     sudo wget https://raw.githubusercontent.com/ldleman/yana-server/master/install.sh
     sudo chmod +x install.sh
     sudo ./install.sh

Normalement, l'installation se passe correctement et le message suivant s'affiche : 

     Vous avez installé / mis à jour YANA (You Are Not Alone)
     Rendez vous sur: http://192.168.1.67/yana-server
     Pour finir l'installation! :D

Lancer l'IHM de [yana-server](http://192.168.1.67/yana-server) et remplir les champs

Dans Configuration, rechercher le plugin Domoticz; installer-le, activer-le.

Dans Préférence/ Onglet Domoticz, renseigner les paramètres de serveurs vers Domoticz