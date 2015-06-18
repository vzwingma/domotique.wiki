Cette page présente les scripts LUA et Shell définis pour Domoticz : 

* [Présence des smartphones](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#pr%C3%A9sence-de-smartphones-via-freebox)
* [Commandes de la télévision](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#commande-freebox-player)
* [Commandes des interrupteurs Chacon DI.O](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#commande-interrupteurs-chacon-dio)
* [Alarme](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-%26-LUA#alarme)
* [Réveil-matin](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#r%C3%A9veil-matin)


La plupart des scripts sont découpés en deux parties : 
- une partie en LUA pour accéder aux variables de Domoticz (sans passer par l'API HTTP) et réaliser une partie de la logique
- l'autre partie est écrite en BASH, pour toutes les fonctions ne pouvant pas être faites en LUA : 
    -   Asynchronisme pour des scripts durant plus de 30 secondes (tempo)
    -   Parsing JSON des réponses des API Freebox notamment.



# LUA

La documentation se trouve [ici](http://www.domoticz.com/wiki/Smart_Lua_Scripts) et la liste des commandes spéciales [ici](http://www.domoticz.com/wiki/LUA_commands)

##### Remarque : Domoticz interrompt un script qui dure trop longtemps (> 30 secondes); ainsi les scripts LUA appellent les scripts bash avec `nohup` pour rendre la main. Les logs sont externalisés

# Scripts 

## Présence de smartphones (Via Freebox)
Ce script vérifie l'état des smartphones et mets à jour l'interrupteur `Alarme` dans Domoticz. Cela est utilisé pour déclencher des actions lorsqu'il n'y a personne à la maison comme couper les interrupteurs.

Le script est plus précis que le ping de smartphone, il utilise l'API v3 exposé par la Freebox Serveur Revolution qui maintiens la liste des périphériques connectés.
L'ancien script réalisait un ping des smartphones connectés, mais il y avait 2 problèmes : 
- Les smartphones étaient en DHCP, ils pouvaient donc changer d'adresses IP à tout moment. Cela aurait pu être corrigé en affectant des IP statiques.
- L'iPhone désactive le Wifi et ne répond plus au ping lorsque l'écran est éteint.

Ce script appelle périodiquement l'API v3 pour recevoir l'état des smartphones; ensuite il change l'état de l'interrupteur `Alarme` dans Domoticz, si celui ci a changé.

La commande est découpée en deux scripts : 
- [script LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_time_network_status.lua) 
- [script bash](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/bash/script_commandes_freebox_network_status.sh)

### Script LUA
Le script LUA est déclenché périodiquement. 

Il récupère les UserVariables suivantes : 

     freebox_apptoken : Le token applicatif qui a été généré lors de l'enregistrement de l'application sur l'[API de la Freebox](http://dev.freebox.fr/sdk/os/login/)
     freebox_appid : L'id de l'application utilisé lors de l'enregistrement de l'application sur l'API Freebox
     freebox_id_Smartphone_V : id du smartphone à superviser. L'id est défini dans la liste des périphériques dans FreeboxOS
     freebox_id_Smartphone_S : id du smartphone à superviser. L'id est défini dans la liste des périphériques dans FreeboxOS
     interrupteur_id_alarme : id de l'interrupteur Domoticz correspondant à l'alarme.
     domoticz_basic_auth : login:motdepasse encodé en base64; pour faire les appels à l'API JSON de Domoticz
     script_sh_dir : Chemin vers le script sh

puis appel le script sh avec ces paramètres, préfixé de `nohup` à cause des temporisations du script shell.

### Script Bash

Le script est découpé en plusieurs étapes : 
- lance les commandes http de l'API de la Freebox Player via la commande `curl` et 
    - S'authentifie auprès de la FreeBox
    - Liste les périphériques réseau connectés à la Freebox

- S'il n'y a aucun smartphone : 
    - le script met à jour un compteur dans un fichier temporaire
    - Si le compteur est supérieur à 5
        - lance les commandes http de l'API de Domoticz via la commande `curl` et met à jour l'état de l'interrupteur `alarme` à `On`.
- Sinon, le script supprime le compteur dans ce fichier temporaire
     - lance les commandes http de l'API de Domoticz via la commande `curl` et met à jour l'état de l'interrupteur `alarme` à `Off`.


#### Authentification FreeBox
pour réaliser l'[authentification](http://dev.freebox.fr/sdk/os/login/)

- L'appel du service [/login](/login) permet de récupérer la valeur du challenge
- celui ci est ensuite chiffré en HMAC SHA1, avec le `freebox_apptoken`  pour définir le mot de passe de session
- le mot de passe est utilisé lors de l'appel en POST du service `login/session/`
- la réponse est le token de session.
- Le token de sessoin à utiliser pour tous les appels de service, en l'insérant dans l'entête HTTP `X-Fbx-App-Auth`

#### Liste des périphériques connectés à la FreeBox
- Le token de session à utiliser pour tous les appels de service, en l'insérant dans l'entête HTTP `X-Fbx-App-Auth`
- La liste des périphériques est reçue du service [/lan/browser/pub/](/lan/browser/pub/).
Le script recueille l'état du périphérique (`active` & `reachable`) correspondant à l'id passé en paramètre du script.

Une fois l'état courant du smartphone, il reste à le comparer à l'état dans Domoticz.

#### Etat des interrupteurs dans Domoticz 

Pour cela : le script appelle l'API JSON de Domoticz via le service [json.htm?type=devices&rid=`id interrupteur`](json.htm?type=devices&rid=`id interrupteur`)

     La liste des interrupteurs dans Domoticz est accessible via l'API [/json.htm?type=devices]
     {
         "CustomImage" : 13,
         "Data" : "On",
         "Favorite" : 0,
         "HardwareID" : 3,
         "HardwareName" : "VirtualForScript",
         "HaveDimmer" : true,
         "HaveGroupCmd" : true,
         "HaveTimeout" : false,
         "ID" : "0014067",
         "Image" : "Alarm",
         "IsSubDevice" : false,
         "LastUpdate" : "2015-06-01 14:40:48",
         "Level" : 0,
         "LevelInt" : 0,
         "MaxDimLevel" : 15,
         "Name" : "Alarme",
         "Notifications" : "false",
         "PlanID" : "0",
         "Protected" : false,
         "ShowNotifications" : true,
         "SignalLevel" : 7,
         "Status" : "On",
         "StrParam1" : "",
         "StrParam2" : "",
         "SubType" : "AC",
         "SwitchType" : "On/Off",
         "SwitchTypeVal" : 0,
         "Timers" : "false",
         "Type" : "Lighting 2",
         "TypeImg" : "lightbulb",
         "Unit" : 1,
         "Used" : 1,
         "UsedByCamera" : false,
         "idx" : "24"
     },

Si l'état dans Freebox est différent de celui de Domoticz, le script appelle l'API JSON de Domoticz via le service [json.htm?type=command&param=switchlight&level=0&idx=`id interrupteur`&switchcmd=`statut interrupteur`](json.htm?type=command&param=switchlight&level=0&idx=`id interrupteur`&switchcmd=`statut interrupteur`) afin de mettre à jour le statut de l'interrupteur représentant l'état du smartphone.



## Commande Freebox Player

Cette commande permet de démarrer le Freebox Player, choisir CanalSat et afficher la chaîne paramétrée. Ce script est utilisée comme réveil et démarrer la télévision le matin.

La commande est découpée en deux scripts : 
- [script LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_device_tv_start_itele.lua) 
- [script bash](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/bash/script_commandes_tv_start_itele.sh)

Le script LUA est de type `script_device` et donc déclenché à chaque changement de statut d'un interrupteur. Les actions sont exécutées lorsque l'interrupteur `Freebox Player` **passe à l'état** ON. 

Il récupère les UserVariables suivantes : 

     freebox_code : Code de la télécommande
     freebox_channel : Chaine télé à afficher
     script_sh_dir : Chemin vers le script sh

puis appel le script sh avec ces paramètres, préfixé de `nohup` à cause des temporisations du script shell.

Le script bash lance les commandes http de l'API de la Freebox Player via la commande `curl`. Comme la Freebox TV est sur la prise que la TV, elle démarre directement avec l'alimentation en électricité. Il n'y a pas besoin d'appuyer sur `power`. La séquence est donc la suivante  : 
    - `bas` x3 pour se positionner sur CanalSat
    - `ok` pour valider
    - Enfin appuyer sur 102 pour sélectionner la chaine.


## Commande Interrupteurs Chacon DI/O

Cette commande permet d'allumer ou éteindre les interrupteurs Chacon. Ce script est utilisé sur les actions `on` et `off` des interrupteurs déclarés dans Domoticz

La commande est exécutée par le script : 
- [script bash](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/bash/script_telecommande_chacon.sh)

Le script est paramétré sur les interrupteurs `Salon`,`Cuisine`,`Lampe Chambre` avec les paramètres suivants :  

     n° de bouton : 0 pour la lampe, 1 pour la cuisine et 2 pour le salon
     etat de l'interrupteur : `on` ou `off`

Le script bash lance le script `radioEmission` (cf. [ici](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#radioemission) pour piloter l'émetteur radio du Raspberry Pi)


## Alarme

Ce script est attaché à l'interrupteur `Alarme` mis à jour avec le script [Présence des smartphones](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#pr%C3%A9sence-de-smartphones-via-freebox).

Ce script [LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_device_alarme.lua) est de type script_device et donc déclenché à chaque changement de statut d'un interrupteur. Les actions sont exécutées lorsque l'interrupteur `Alarme` change d'état.

Il récupère les UserVariables suivantes : 

     free_sms_user : Utilisateur FreeMobile
     free_sms_pass : Mot de passe FreeMobile
     script_sh_dir : Chemin vers le script sh

Si l'alarme est activée : 
- Un SMS est envoyé sur le portable de l'utilisateur paramétré
- L'interrupteur `Lampe Chambre` est désactivé
- Le scénario `Arrêter télévision` est activé

Si l'alarme est désactivée : 
- Un SMS est envoyé sur le portable de l'utilisateur paramétré
- S'il est moins de 22h30
    - Le scénario `Démarrer télévision` est activé
- Sinon : 
    - Le scénario `Bonne nuit` est activé

## Réveil matin

Ce script [LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_time_reveil_matin.lua) est de type script_time et donc déclenché toutes les minutes.

Il récupère les UserVariables suivantes : 

     reveil_heure : Heure de réveil

- Si l'heure paramétrée est l'heure courante, que l'on est en semaine et que l'alarme n'est pas activée : 
     - Le scénario `Bon matin` est activé
- Sinon : 
    - Un log indique l'annulation du script