Cette page présente les scripts LUA et Bash définis pour Domoticz : 

* [Présence des smartphones](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#pr%C3%A9sence-de-smartphones-via-freebox)
* [Commandes de la télévision](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#commande-orange-livebox-player)
* [Commandes des composants Chacon DI.O](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#commande-interrupteurs-chacon-dio)
* [Alarme](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-%26-LUA#alarme)
* [Réveil-matin](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#r%C3%A9veil-matin)
* [Remise à zéro des statuts](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#remise-%C3%A0-z%C3%A9ro-des-statuts)
* [Lecture de température et d'humidité](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#remise-%C3%A0-z%C3%A9ro-des-statuts)
* [Détection de la présence d'individus](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#lecture-du-capteur-de-pr%C3%A9sence-pir)


La plupart des scripts sont en LUA pour accéder aux variables de Domoticz (sans passer par l'API HTTP) et réaliser les traitements et le parsing JSON

Les actions liés aux actions d'un interrupteur sont écrites en bash notamment les commandes radio.




# LUA

La documentation se trouve [ici](http://www.domoticz.com/wiki/Smart_Lua_Scripts) et la liste des commandes spéciales [ici](http://www.domoticz.com/wiki/LUA_commands)

##### Remarque : Domoticz interrompt un script qui dure trop longtemps (> 10 secondes); ainsi les scripts LUA appellent des coroutines pour continuer le traitement malgré l'alerte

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

### Prérequis : Inscription de l'application sur la Freebox

Ces étapes sont nécessaires pour enregistrer cette application auprès de la Freebox, afin de pouvoir utiliser les API Freebox dans ce script.
Pour réaliser cette inscription, il est nécessaire de suivre le mode opératoire décrit ci dessous : 
- http://dev.freebox.fr/sdk/os/login/

Si jamais, la validation de la commande via l'écran de la Freebox échoue, la solution est décrite à la page suivante : 
- http://dev.freebox.fr/bugs/task/13811


### Script LUA
Le script LUA est déclenché périodiquement. 

Il récupère les UserVariables suivantes : 

     freebox_apptoken : Le token applicatif qui a été généré lors de l'enregistrement de l'application sur l'[API de la Freebox](http://dev.freebox.fr/sdk/os/login/)
     freebox_appid : L'id de l'application utilisé lors de l'enregistrement de l'application sur l'API Freebox
     freebox_mac_adress_smartphones : la liste des adresses MAC des périphériques à superviser. Les adresses sont visibles dans la liste des périphériques dans FreeboxOS. Le séparateur est ";"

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
- Si au moins un des périphériques est actif, le statut est `true` sinon il est `false`

#### Mise à jour de l'interrupteur Alarme dans Domoticz
Une fois l'état courant des smartphone, il reste à le comparer à l'état d'`Alarme` dans Domoticz; s'ils sont différents, le script met à jour l'interrupeur d'`Alarme`

Remarque : La mise à jour de l'interrupteur déclenche le traitement [suivant](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-%26-LUA#alarme)

***

## Commande Orange LiveBox Player

Cette commande permet de démarrer la Livebox Player Orange, choisir CanalSat et afficher la chaîne paramétrée. Ce script est utilisée comme réveil et démarrer la télévision le matin.

La commande est réalisée dans un [script LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_device_tv_start_itele.lua) 

Le script LUA est de type `script_device` et donc déclenché à chaque changement de statut d'un interrupteur. Les actions sont exécutées lorsque l'interrupteur `Livebox Player` **passe à l'état** ON. 

Il récupère les UserVariables suivantes : 

     ip_livebox_tv : IP de la livebox TV
     tv_channel : Chaine télé à afficher

puis appelle une fonction dans une coroutine pour ne pas être interrompu par Domoticz car son temps d'exécution dépasse 10 secondes.

Le script les commandes http de l'API du Player via la commande `curl`. Comme la Livebox Player est sur la prise que la TV, elle démarre directement avec l'alimentation en électricité. Il n'y a pas besoin d'appuyer sur `power`. 

La séquence est donc la suivante  : 

- `bas` x3 pour se positionner sur CanalSat
- `ok` pour valider
- Enfin appuyer sur les chiffres pour sélectionner la chaine : 
    - `1` (appui long)
    - `0` (appui long)
    - `2` (appui court)

#### Commandes Livebox Player

Les commande ont la forme http://ip_livebox_tv:8080/remoteControl/cmd?operation=01&key=code_touche&mode=numéro_mode

     numéro_mode :
          0 : envoi unique de touche
          1 : appui prolongé de touche
          2 : relacher la touche après un appui prolongé

     code_touche :
          116 : ON/OFF
          512 : 0
          513 : 1
          514 : 2
          515 : 3
          516 : 4
          517 : 5
          518 : 6
          519 : 7
          520 : 8
          521 : 9
          402 : CH+
          403 : CH-
          115 : VOL+
          114 : VOL-
          113 : MUTE
          103 : UP
          108 : DOWN
          105 : LEFT
          116 : RIGHT
          352 : OK
          158 : BACK
          139 : MENU
          164 : PLAY/PAUSE
          168 : FBWD
          159 : FFWD
          167 : REC
          393 : VOD
          

***

## Commande Interrupteurs Chacon DI/O

Cette commande permet d'allumer ou éteindre les interrupteurs Chacon. Ce script est utilisé sur les actions `on` et `off` des interrupteurs déclarés dans Domoticz

La commande est exécutée par le script : 
- [script bash](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/bash/script_telecommande_chacon.sh)

Le script est paramétré sur les interrupteurs `Salon`,`Cuisine`,`Lampe Chambre` avec les paramètres suivants :  

     n° de bouton : 0 pour la lampe, 1 pour la cuisine et 2 pour le salon
     etat de l'interrupteur : `on` ou `off`

Le script bash lance le script `radioEmission` (cf. [ici](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi-GPIO#radioemission) pour piloter l'émetteur radio du Raspberry Pi)

***

## Alarme

Ce script est attaché à l'interrupteur `Alarme` mis à jour avec le script [Présence des smartphones](https://github.com/vzwingma/domotique/wiki/Domoticz-Scripts-&-LUA#pr%C3%A9sence-de-smartphones-via-freebox).

Ce script [LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_device_alarme.lua) est de type script_device et donc déclenché à chaque changement de statut d'un interrupteur. Les actions sont exécutées lorsque l'interrupteur `Alarme` change d'état.

Il récupère les UserVariables suivantes : 

     free_sms_user : Utilisateur FreeMobile
     free_sms_pass : Mot de passe FreeMobile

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

***

## Réveil matin

Ce script [LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_time_reveil_matin.lua) est de type script_time et donc déclenché toutes les minutes.

Il récupère les UserVariables suivantes : 

     reveil_heure : Heure de réveil

- Si l'heure paramétrée est l'heure courante le script appelle la fonction [lancementReveil()](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_time_reveil_matin.lua#L49)

Cette fonction vérifie que l'on est en semaine (jour courant différent de Samedi et Dimanche), que ce n'est pas un jour férié (jour courant différent de la liste des jours fériés) et que l'alarme n'est pas activée.
- Si c'est le cas : 
     - Le scénario `Bon matin` est activé
- Sinon : 
    - Un log indique l'annulation du script


#### Recherche des jours fériés

Une fois par an, le script recherche la liste des jours fériés de l'année. Pour cela, il appelle l'API [holidayapi](http://holidayapi.com/v1/holidays?country=FR&year=2015) et stocke le résultat dans un fichier.

Le résultat est un fichier JSON de la forme suivante : 

	{
	"status": 200,
	"holidays": {
		"2015-01-01": [{
			"name": "Jour de l'an",
			"country": "FR",
			"date": "2015-01-01"
		}],
		"2015-04-06": [{
			"name": "Lundi de Pâques",
			"country": "FR",
			"date": "2015-04-06"
		}],
		"2015-05-01": [{
			"name": "Fête du Travail",
			"country": "FR",
			"date": "2015-05-01"
		}],
		"2015-05-08": [{
			"name": "Fête de la Victoire 1945",
			"country": "FR",
			"date": "2015-05-08"
		}],
		"2015-05-14": [{
			"name": "Jeudi de l'Ascension",
			"country": "FR",
			"date": "2015-05-14"
		}],
		"2015-05-25": [{
			"name": "Lundi de Pentecôte",
			"country": "FR",
			"date": "2015-05-25"
		}],
		"2015-07-14": [{
			"name": "Fête nationale",
			"country": "FR",
			"date": "2015-07-14"
		}],
		"2015-08-15": [{
			"name": "Assomption",
			"country": "FR",
			"date": "2015-08-15"
		}],
		"2015-11-01": [{
			"name": "Toussaint",
			"country": "FR",
			"date": "2015-11-01"
		}],
		"2015-11-11": [{
			"name": "Armistice de 1918",
			"country": "FR",
			"date": "2015-11-11"
		}],
		"2015-12-25": [{
			"name": "Noël",
			"country": "FR",
			"date": "2015-12-25"
		}]
	    }
	}

Il est ensuite utilisé pour vérifier que le jour courant n'est pas dans cette liste.

Pour ne déclencher la mise à jour et ne pas spammer l'API, le script vérifie la date de dernière mise à jour du fichier qui stocke les données résultant de l'API. Si l'année est l'année courante, il est inutile d'appeler l'API; sinon, l'API est appelée et le fichier est mis à jour, modifiant la date de dernière mise à jour.

***

## Remise à zéro des statuts

Ce script [LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_time_raz_status.lua) est de type script_time et donc déclenché toutes les minutes.

Comme les interrupteurs n'ont pas de retour d'état, il est impossible (pour le moment) de connaitre exactement l'état des interrupteurs. Par exemple, les actions via la télécommande changent l'état sans que Domoticz en soit informé.

Ce script permet de mettre à jour les interrupteurs dans l'état où ils sont logiquement  : 

- La nuit (à 00:00 et 06:00), l'interrupteur `Lampe de la chambre` est forcément éteint : ce script force l'état à Off.
- La nuit (à 00:00 et 06:00), l'interrupteur `Cuisine` est forcément éteint : ce script force l'état à Off.
- La nuit, si l'alarme est à `On` (personne à la maison), désactivation de l'interrupteur `Cuisine`

***

## Lecture de température et d'humidité

Ce script [LUA](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_time_dht11.lua) est de type script_time et donc déclenché toutes les minutes.

Ce script appelle le programme en [C](https://github.com/vzwingma/domotique/blob/master/receptionDHT11/reception.c) `receptionDHT11`

Celui ci indique en réponse les valeurs de température et d'humidité sous la forme suivante : 

     Humidite = 33.0 %, Température = 23.0 *C
     |230|330|
     
Le script vérifie la validité des valeurs remontées car il y a beaucoup d'erreurs (humidité > 100% ou une température > 40°C), ou encore avec une variation beaucoup trop importante par rapport à la valeur précédente (+ 30%).
Dans ce dernier cas, la nouvelle valeur est plafonnée à 30% de l'ancienne valeur pour lisser le changement de valeur.

Une fois le calcul réalisé, la valeur est publiée sur Domoticz en mettant à jour le capteur Température+Humidité dont l'id est donné par la variable Domoticz `interrupteur_id_dht11`

La valeur de l'interrupteur est définie de la manière suivante : 

     id_dht11|0|valeur_temperature;valeur_humidité;1

***

## Lecture du capteur de présence PIR

Ce script [Shell](https://github.com/vzwingma/domotique/blob/master/domoticz/scripts/lua/script_time_dht11.lua) est un script démon qui est en constante utilisation.

Ce script appelle le programme [GPIO](https://github.com/vzwingma/domotique/blob/master/receptionDHT11/reception.c) de la librairie [WiringPi}(https://github.com/vzwingma/domotique/tree/master/wiringPi)

Celui ci indique en réponse la présence ou l’absence d'une personne avec O ou 1.

Ce script doit être très réactif et ne peut pas attendre l'intervalle d'exécution de Domoticz à 1 minute. Ainsi, ce script lit sans arrêt la valeur du capteur de présence et dès que la valeur change, il appelle le service REST de Domoticz pour publier le changement de valeur.