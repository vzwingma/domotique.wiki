Cette page présente les fonctions globales et variables globales LUA définies pour les autres scripts. Ces fonctions sont décrites dans le fichier [global_data.lua](https://github.com/vzwingma/master/blob/domoticz/domoticz/scripts/dzVents/global_data.lua)

* [Fonctions](Domoticz-Global-LUA#Fonctions)
* [Variables](Domoticz-Global-LUA#Variables)

### Fonctions

Ce groupe décrit les fonctions globales utilisées par les autres scripts : 
- `getModeDomicile` : Indique le mode du domicile
- `getNodeFromJSonTreeByName` : Parcours un arbre JSON pour y retrouver un noeud
- `callTydomBridgeGET` : Appel HTTP/GET vers le bridge Tydom
- `callTydomBridgePUT` : Appel HTTP/PUT vers le bridge Tydom 
- `callLiveboxPOST` : Appels HTTP/POST vers la Livebox

### Variables

La fonction permet de définir des noms de variables globales.

     -- Variables d'environnements
     VAR_`key` = `valeur`,
     -- Devices
     DEVICE_`key` = `valeur`,
     -- Groupe
     GROUPE_`key` = `valeur`