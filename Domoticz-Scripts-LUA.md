Cette page présente les scripts LUA définis pour Domoticz

# LUA

La documentation se trouve [ici](http://www.domoticz.com/wiki/Smart_Lua_Scripts) et la liste des commandes spéciales [ici](http://www.domoticz.com/wiki/LUA_commands)

# Scripts 

## Présence de smartphone (Obsolète)
Télécharger le script [ici](https://github.com/vzwingma/domotique/blob/master/commandes-radio/domoticz/scripts/lua/script_time_ping_smartphone.lua)

Celui ci pingue une adresse IP et change l'état d'un interrupteur dans Domoticz. Il ne fonctionne pas correctement car les iPhone ne répondent pas au ping si l'écran est éteint (le wifi est désactivé)

Il se base sur la variable `IP_Smartphone_V` dans les usersVariables de Domoticz pour connaitre l'adresse IP à pinguer. Le résultat du ping (s'il change) est renvoyé dans Domoticz via l'interrupteur `Smartphone V`

Afin qu'un event ne soit pas déclenché toutes les minutes parce que l'interrupteur est passé à Off par exemple, la variable `changement_status_smartphones` passe à 1 lorsqu'il y a un réel changement.

La règle de notification en cas de passage à Off, réalise son traitement puis change la variable `changement_status_smartphones`, afin d'attendre le nouveau changement d'état.

## Présence de smartphones (Via Freebox)
Télécharger le script [ici](https://github.com/vzwingma/domotique/blob/master/commandes-radio/domoticz/scripts/lua/script_time_ping_smartphones_freebox.lua)

Le script est plus précis, il utilise l'API v3 exposé par la Freebox Serveur Revolution qui maintiens la liste des périphériques connectés.

Ce script appelle périodiquement l'API v3 pour recevoir l'état des smartphones; ensuite il change l'état des interrupteurs correspondants au smartphone dans Domoticz.

## Commande Freebox Player
Télécharger le script [ici](https://github.com/vzwingma/domotique/blob/master/commandes-radio/domoticz/scripts/lua/script_device_freebox_tv.lua)

Ce script permet de démarrer la TV, à sélectionner le bouquet CanalSat puis à lancer la chaine ``