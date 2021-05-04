Cette page présente les fonctions globales et variables globales LUA définies pour les autres scripts. Ces fonctions sont décrites dans le fichier [global_data.lua](https://github.com/vzwingma/master/blob/domoticz/domoticz/scripts/dzVents/global_data.lua)

* [Log](Domoticz-Global-LUA#log)
* [Variables](Domoticz-Global-LUA#Variables)

### Log

La fonction log permet de préfixer les messages avec le nom du module : 

### Variables

La fonction permet de définir des noms de variables globales.

     -- Variables d'environnements
     VAR_`key` = `valeur`,
     -- Devices
     DEVICE_`key` = `valeur`,
     -- Groupe
     GROUPE_`key` = `valeur`