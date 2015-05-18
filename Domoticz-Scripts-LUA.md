Cette page présente les scripts LUA définis pour Domoticz

# LUA

La documentation se trouve [ici](http://www.domoticz.com/wiki/Smart_Lua_Scripts) et la liste des commandes spéciales [ici](http://www.domoticz.com/wiki/LUA_commands)

# Scripts 

## Présence de smartphones (Via Freebox)
Télécharger le script [ici](https://github.com/vzwingma/domotique/blob/master/commandes-radio/domoticz/scripts/lua/script_time_ping_smartphones_freebox.lua)

Le script est plus précis, il utilise l'API v3 exposé par la Freebox Serveur Revolution qui maintiens la liste des périphériques connectés.

Ce script appelle périodiquement l'API v3 pour recevoir l'état des smartphones; ensuite il change l'état des interrupteurs correspondants au smartphone dans Domoticz.

## Commande Freebox Player
Cette commande permet de démarrer le Freebox Player, choisir CanalSat et afficher la chaine.

La commande est découpée en deux scripts : 
- [script LUA](https://github.com/vzwingma/domotique/blob/master/commandes-radio/domoticz/scripts/lua/script_device_tv_start_itele.lua) 
- [script bash](https://github.com/vzwingma/domotique/blob/master/commandes-radio/domoticz/scripts/bash/script_commandes_tv_start_itele.sh)

Le script LUA est déclenché lorsque l'interrupteur `Freebox Player` est à ON. Il récupère les UserVariables suivantes : 

     freebox_code : Code de la télécommande
     freebox_channel : Chaine télé à afficher
     script_sh_dir : Chemin vers le script sh

puis appel le script sh avec ces paramètres, préfixé de `nohup` à cause des temporisations du script shell.

Le script bash lance les commandes http de l'API de la Freebox Player via la commande `curl`
