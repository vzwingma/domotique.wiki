# Fonctions globales LUA

Les helpers partagés sont définis dans `domoticz/scripts/dzVents/global_data.lua`.

## Helpers Tydom

- `getTydomHeatURI(domoticz)` : URI du thermostat Tydom
- `getTydomDeviceNumberFromDzItem(itemName, domoticz)` : mapping Domoticz -> Tydom
- `getDzItemFromTydomDeviceId(deviceId, endpointId, domoticz)` : mapping Tydom -> Domoticz
- `callTydomBridgeGET(uri, corrId, callbackName, domoticz)` : appel GET vers le bridge
- `callTydomBridgePOST(uri, corrId, domoticz)` : appel POST vers le bridge
- `callTydomBridgePUT(uri, putData, corrId, callbackName, domoticz)` : appel PUT vers le bridge

## Helpers Freebox / métier

- `callFreeboxGET(uri, sessionToken, corrId, callbackName, domoticz)` : appel GET vers Freebox
- `isJourFerie(domoticz)` : indique si le jour courant est férié
- `isWeekEnd(domoticz)` : indique si le jour courant est week-end
- `getPresenceDomicile(domoticz)` : calcule le suffixe selon la présence
- `getModeDomicile(domoticz)` : calcule le suffixe selon le mode
- `getMomentJournee(domoticz)` : renvoie `matin` / `soir` / `nil`
- `getLevelFromState(device)` : niveau abstrait d'un device
- `verifyGroupeFromItem(groupe, items, uuid, domoticz)` : réalignement groupe
- `uuid()` : génération d'identifiant de corrélation
- `httpErrorClass(statusCode)` : classification simple des erreurs HTTP
- `getNodeFromJSonTreeByName(jsonData, nodeName)` : recherche dans un arbre JSON
- `tabContainsItem(table, item, domoticz)` : test d'appartenance
- `notify(message, uuid, domoticz)` : notification Signal
- `notifySignal(message, uuid, domoticz)` : notification HTTP
- `notifySMS(message, uuid, domoticz)` : notification SMS

## Variables et constantes

- `VAR_TYDOM_BRIDGE`
- `VAR_TYDOM_BRIDGE_AUTH`
- `VAR_FREEBOX_HOST`
- `VAR_FREEBOX_APP_TOKEN`
- `VAR_FREEBOX_DEVICES`
- `VAR_TEMPERATURE_MATIN`
- `VAR_TEMPERATURE_SOIR`
- `VAR_PRCENT_VOLET_REVEIL`
- `VAR_PRCENT_VOLET_MATIN`
- `VAR_PRCENT_VOLET_SOIR`
- `VAR_PRCENT_LUMIERE_SALON_SOIR`
- `DEVICE_*`, `GROUPE_*`, `TYDOM_DEVICES`
- `JOURS_FERIES_API_URL`
