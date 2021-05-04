Cette page présente les fonctions LUA définies pour les autres scripts. Ces fonctions sont décrites dans le fichier [Utils.lua](blob/master/domoticz/scripts/lua/modules/utils.lua)

* [Log](Domoticz-Fonctions-LUA#log)
* [Pause](Domoticz-Fonctions-LUA#pause)
* [Notification Slack](Domoticz-Fonctions-LUA#slack)
* [Notification SMS](Domoticz-Fonctions-LUA#sms)

### Log

La fonction log permet de préfixer les messages avec le nom du module : 
Exemple : 

     [TV] Allumage de la télévision

### Pause

La fonction permet de temporiser l'exécution d'un script. La valeur en paramètre est en seconde.

### Slack

La fonction `envoiNotifSlack` envoie un message sur `Slack` via un WebHook (défini coté Slack)

Elle récupère la UserVariable suivante : 

     slack_key : Clé du webhook Slack

et publie une requête POST sur `"https://hooks.slack.com/services/`

### SMS

La fonction `envoiSMS` envoie un SMS via l'API FreeMobile

Elle récupère les UserVariables suivantes : 

     free_sms_user : User Free Mobile
     free_sms_pass : Mot de passe Free Mobile

et publie une requête GET sur `https://smsapi.free-mobile.fr/sendmsg`
