Cette page présente les scripts DzVents définis pour Domoticz : 

* [Présence des smartphones](Domoticz-Scripts-DzVents#pr%C3%A9sence-de-smartphones-via-orange)
* [Commande Tydom Thermostat](Domoticz-Scripts-DzVents#tydom-thermostat)
* [Commande Tydom Volets](Domoticz-Scripts-DzVents#tydom-volets)
* [Activation Scènes](Domoticz-Scripts-DzVents#sc%C3%A8nes)
* [Activation Groupes](Domoticz-Scripts-DzVents#groupes)

La plupart des scripts sont en LUA pour accéder aux variables de Domoticz (sans passer par l'API HTTP) et réaliser les traitements et le parsing JSON

Les actions liés aux actions d'un interrupteur sont écrites en bash notamment les commandes radio.


# DzVents

La documentation se trouve [ici](https://www.domoticz.com/wiki/DzVents:_next_generation_Lua_scripting) 

# Scripts 

## Présence de smartphones (Via Orange)
Ce script vérifie l'état des smartphones et mets à jour l'interrupteur `Alarme` dans Domoticz. Cela est utilisé pour déclencher des actions lorsqu'il n'y a personne à la maison comme couper les interrupteurs.

Le script est plus précis que le ping de smartphone, il utilise l'API exposé par la Livebox Orange qui maintiens la liste des périphériques connectés.
L'ancien script réalisait un ping des smartphones connectés, mais il y avait 2 problèmes : 
- Les smartphones étaient en DHCP, ils pouvaient donc changer d'adresses IP à tout moment. Cela aurait pu être corrigé en affectant des IP statiques.
- L'iPhone désactive le Wifi et ne répond plus au ping lorsque l'écran est éteint.

Ce script appelle périodiquement l'API pour recevoir l'état des smartphones; ensuite il change l'état de l'interrupteur `Alarme` dans Domoticz, si celui ci a changé.

La commande est gérée par le script : 
- [script LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_time_network_status.lua) 

### Script LUA
Le script LUA est déclenché périodiquement. 

Il récupère la UserVariables suivante : 

     at_home_mac_adresses : la liste des adresses MAC des périphériques à superviser. Les adresses sont visibles dans la liste des périphériques dans l'admin de la livebox. Le séparateur est ";"
     at_home_invite : le flag "mode invité". Si celui ci est à `true`, l'alarme n'est pas activée, même si aucun smartphone n'est détecté

Le script est découpé en plusieurs étapes : 
- lance les commandes http de l'API de la Livebox via la commande `curl` et 
    - Liste les périphériques réseau connectés à la Livebox

- S'il n'y a aucun smartphone actif ET que la dernière activité est ancienne de plus de 15 minutes ET que `at_home_invite ` est à `false` : 
    - le script met à jour un compteur dans un fichier temporaire
    - Si le compteur est supérieur à 5
        - lance les commandes http de l'API de Domoticz via la commande `curl` et met à jour l'état de l'interrupteur `alarme` à `On`.
- Sinon, le script supprime le compteur dans ce fichier temporaire
     - lance les commandes HTTP de l'API de Domoticz via la commande `curl` et met à jour l'état de l'interrupteur `alarme` à `Off`.

#### Liste des périphériques connectés à la Livebox
- La liste des périphériques est reçue du service [/sysbus/Devices:get](/sysbus/Devices:get).
L'API recueille l'état du périphérique (`active` ) pour chacun des périphériques listés. Cependant, le périphérique peut être encore considéré comme actif même lorsqu'il n'est plus connecté au WiFI.
L'état est complété d'une comparaison entre l'attribut LastChanged du périphérique (en UTC) et la date courante.


#### Mise à jour de l'interrupteur Alarme dans Domoticz
Une fois l'état courant des smartphone, il reste à le comparer à l'état d'`Alarme` dans Domoticz; s'ils sont différents, le script met à jour l'interrupeur d'`Alarme`

Remarque : La mise à jour de l'interrupteur déclenche le traitement [suivant](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-%26-LUA#alarme)

***

## Tydom Thermostat

### Commande 

Cette commande est associée au device `Tydom Thermostat` et appelle le bridge Tydom pour commander le thermostat de l'appartement.

La commande est réalisée dans un [script DzVents](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/dzVents/Tydom_heat_setPoint.lua) 

Il utilise la UserVariables suivante pour faire le lien avec la passerelle : 

     `VAR_TYDOM_BRIDGE` : IP du bridge Tydom

et appelle l'API `PUT` : `/device/{{deviceId}}/endpoints/{{endpointId}}`
avec le body 

        {
            "name": "setpoint",
            "value": {{température}}
        }

### Mise à jour du statut

Cette commande est associée au device `MaJ Tydom Temperature` et à une tâche périodique toutes les heures, pour synchroniser la valeur du thermostat, par rapport à des commandes réalisées directement sur la box Tydom

La commande est réalisée dans un [script DzVents](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/dzVents/Tydom_heat_getTemp.lua) 

Il utilise la UserVariables suivante pour faire le lien avec la passerelle : 

     `VAR_TYDOM_BRIDGE` : IP du bridge Tydom

***

## Tydom Volets

### Commande 

Cette commande est associée aux devices `Volets` et appelle le bridge Tydom pour commander la position des volets de l'appartement.

La commande est réalisée dans un [script DzVents](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/dzVents/Tydom_volets_setPosition.lua) 

Il utilise la UserVariables suivante pour faire le lien avec la passerelle : 

     `VAR_TYDOM_BRIDGE` : IP du bridge Tydom

et appelle l'API `PUT` : `/device/{{deviceId}}/endpoints/{{endpointId}}`
avec le body 

        {
            "name": "position",
            "value": {{pourcentage d'ouverture}}
        }

***

## Scènes

### Commande 

Ces commandes sont associées aux scènes Domoticz et implémentent les logiques de scénarios associées, en déclenchant des devices. Les actions sur les devices déclenchent les scripts Tydom décrits ci dessus

Pour chaque scène, la commande est réalisée dans un script DzVents [Scene_0_nom_scene.lua](https://github.com/vzwingma/domotique/tree/master/domoticz/scripts/dzVents) 

Le script applique des modifications aux devices Domoticz :  

     domoticz.devices(domoticz.helpers.DEVICE_TYDOM_xxxx).action()

ou aux groupes Domoticz : 

     domoticz.groups(domoticz.helpers.GROUPE_xxxx).action()

***

## Groupes

### Commande 

Ces commandes sont associées aux groupes Domoticz et implémentent les logiques sur les devices associés. Les actions sur les devices déclenchent les scripts Tydom décrits ci dessus

Pour chaque groupe, la commande est réalisée dans un script DzVents [Groupes_nom_groupe.lua](https://github.com/vzwingma/domotique/tree/master/domoticz/scripts/dzVents) 

Le script applique des modifications aux groupes Domoticz : 

     domoticz.groups(domoticz.helpers.GROUPE_xxxx).action()

***
