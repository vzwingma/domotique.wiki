# Scripts dzVents

Cette page inventorie les scripts réellement présents dans `domoticz/scripts/dzVents`.

## Socle

| Script | Rôle |
|---|---|
| `global_data.lua` | constantes, helpers, `TYDOM_DEVICES`, état partagé |
| `global_HTTP_response.lua` | callbacks HTTP génériques et comptage d'erreurs |
| `Config_check.lua` | vérification des prérequis au boot |
| `Health_check_dzVents.lua` | contrôle quotidien de santé |

## Intégrations externes

| Script | Rôle |
|---|---|
| `Freebox_login.lua` | authentification et session Freebox |
| `Freebox_statut.lua` | supervision WAN Freebox |
| `Freebox_LAN_statuts.lua` | supervision LAN et téléphones |
| `Tydom_heat_getTemp.lua` | lecture température / consigne |
| `Tydom_heat_setPoint.lua` | envoi consigne thermostat |
| `Tydom_volets_getPosition.lua` | lecture périodique des volets |
| `Tydom_volets_setPosition.lua` | commande des volets |
| `Tydom_refresh_values.lua` | refresh global Tydom |
| `JoursFeries_API.lua` | chargement des jours fériés |

## Métier

| Script | Rôle |
|---|---|
| `Device_Mode_Domicile.lua` | mode Normal / Vacances / Été |
| `Device_Presence_Domicile.lua` | présence domicile et rejeu de scène |
| `Device_Label_Scene_Phase.lua` | mise à jour de `scenePhase` et du device `Phase` |
| `Devices_Telephones.lua` | debounce du nombre de téléphones |
| `Devices_TempHumidity.lua` | agrégation température / humidité |
| `Devices_Lampes.lua` | gestion éclairage |
| `Devices_Lampes_Groupe.lua` | réalignement des groupes de lampes |
| `Devices_Ouvertures.lua` | supervision des ouvertures |
| `Supervision_IoT_devices.lua` | supervision batterie / fraîcheur IoT |

## Groupes

| Script | Rôle |
|---|---|
| `Groupes_Lampes.lua` | cascade groupe vers lampes |
| `Groupes_Volets.lua` | cascade groupe vers volets |

## Scènes

| Script | Phase |
|---|---|
| `Scene_0_PreparationChauffage.lua` | `PreparationChauffage` |
| `Scene_1_Reveil.lua` | `Reveil` |
| `Scene_2a_Journee.lua` | `Journee` |
| `Scene_2b_Journee_Ete.lua` | `Journee Ete` |
| `Scene_2c_Journee_Vacs.lua` | `Journee Vacs` |
| `Scene_3_Soiree.lua` | `Soiree` |
| `Scene_4_Nuit.lua` | `Nuit` |
| `Scene_4_Nuit_2.lua` | `Nuit 2` |

Chaque scène émet `Scene Phase` et met à jour le contexte global.

## Bus d'événements

- `Scene Phase`
- `Presence Domicile`
- `Scenario Nuit`
- `Supervision Ouverture`
- `freebox_initsession`
- `freebox_session`
- `freebox_endsession`
- `JoursFeries Refresh`

## Variables critiques

- `tydom_bridge_host`
- `tydom_bridge_auth`
- `freebox_host`
- `freebox_apptoken`
- `freebox_devices`
- `param_temp_matin`
- `param_temp_soir`
- `param_volet_reveil`
- `param_volet_matin`
- `param_volet_soir`
- `param_lampe_salon_soir`
