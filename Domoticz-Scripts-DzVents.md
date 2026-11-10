# Scripts dzVents — Inventaire et rôles

> Cette page liste tous les scripts dzVents présents dans `domoticz/scripts/dzVents/`.

## 1. Socle (`global_*` + santé)

| Script | Rôle |
|---|---|
| **`global_data.lua`** | Constantes nommage Domoticz, table `TYDOM_DEVICES` (source unique IDs), helpers HTTP, état global `scenePhase` + `joursFeries`, wrappers appels Tydom/Freebox |
| **`global_HTTP_response.lua`** | Réception + journalisation générique réponses HTTP (succès/erreurs), pas de reprise |
| **`Config_check.lua`** | Vérification prérequis au boot (devices, groupes, scènes, variables) |
| **`Health_check_dzVents.lua`** | Contrôle quotidien 8:00 : `scenePhase` exploitable, Phase < 25h, Freebox < 10 min, Tydom Temp < 90 min, jours fériés non vides |

## 2. Intégrations externes

### Freebox (présence réseau)
| Script | Rôle |
|---|---|
| `Freebox_login.lua` | Authentification + gestion session (apptoken) |
| `Freebox_statut.lua` | Supervision WAN (connexion, débits, IP) |
| `Freebox_LAN_statuts.lua` | Sondage réseau : smartphones présents, débits |

### Tydom (volets + thermostat)
| Script | Rôle |
|---|---|
| `Tydom_heat_getTemp.lua` | Lecture température actuelle + consigne thermostat |
| `Tydom_heat_setPoint.lua` | Envoi de la consigne de chauffage |
| `Tydom_volets_getPosition.lua` | Sondage périodique position volets |
| `Tydom_volets_setPosition.lua` | Commande des volets (montée/descente/position) |
| `Tydom_refresh_values.lua` | Refresh global Tydom (lancé par scènes) |

### API externe
| Script | Rôle |
|---|---|
| `JoursFeries_API.lua` | Chargement jours fériés français (annuel 1/1, mensuel failsafe, sur demande) |

## 3. Orchestration et phases

| Script | Phase | Rôle |
|---|---|---|
| `Scene_1_Matin.lua` | `Matin` | Préparation chauffage, réveils, éclairage progressif |
| `Scene_2_Jour.lua` | `Jour` | Économies énergétiques en journée |
| `Scene_3_Soir.lua` | `Soir` | Préparation soirée, chauffage adapté |
| `Scene_4_Nuit.lua` | `Nuit` | Nuit et mode absence sécurisé |

Chaque scène :
- émet l'événement `Scene Phase` (mise à jour **unique** de `scenePhase`)
- met à jour le device `Phase` (source de vérité horodatée)
- est exécutée automatiquement selon les timers définis

## 4. Métier — contexte et présence

| Script | Triggers | Rôle |
|---|---|---|
| **`Device_Mode_Domicile.lua`** | device Mode | Basculement Normal ↔ Vacances ↔ Été |
| **`Device_Presence_Domicile.lua`** | Freebox LAN update | Détection présence domicile + rejeu scène si changement |
| **`Device_Label_Scene_Phase.lua`** | System start + Scene Phase | Restauration `scenePhase` au boot (fallback `Inconnue`) |

## 5. Métier — équipements

| Script | Type | Rôle |
|---|---|---|
| `Devices_Telephones.lua` | Présence | Debounce + comptage téléphones présents |
| `Devices_TempHumidity.lua` | Capteurs | Agrégation température/humidité par pièce |
| `Devices_Lampes.lua` | Éclairage | Gestion automatique lampes (allumage, éco, programmation) |
| `Devices_Lampes_Groupe.lua` | Groupes | Réalignement lampes groupe → items individuels |
| `Devices_Ouvertures.lua` | Sécurité | Supervision portes/fenêtres (alertes ouverture prolongée) |
| `Supervision_IoT_devices.lua` | Supervision | Batterie et fraîcheur capteurs Zigbee/RF |

## 6. Groupes (synchronisation bidirectionnelle)

| Script | Rôle |
|---|---|
| `Groupes_Lampes.lua` | Cascade groupe lampes → items individuels + mise à jour groupe depuis items |
| `Groupes_Volets.lua` | Cascade groupe volets → items individuels + mise à jour groupe depuis items |

## Bus d'événements (événements custom)

| Événement | Producteurs | Consommateurs | Rôle |
|---|---|---|---|
| **`Scene Phase`** | `Scene_*.lua` | `Device_Label_Scene_Phase.lua`, métier | Mise à jour unique de `scenePhase` |
| **`Presence Domicile`** | `Device_Presence_Domicile.lua` | Métier | Changement présence domicile |
| **`Scenario Nuit`** | Utilisateur (button) | `Scene_4_Nuit.lua` | Déclenchement forcé nuit |
| **`Supervision Ouverture`** | `Devices_Ouvertures.lua` | Utilisateur (notification) | Ouverture prolongée détectée |
| **`freebox_initsession`** | `Freebox_login.lua` | `Freebox_statut.lua` | Session Freebox en cours |
| **`freebox_endsession`** | `Freebox_login.lua` | — | Fin session Freebox |
| **`JoursFeries Refresh`** | Health check + utilisateur | `JoursFeries_API.lua` | Rechargement calendrier |

## Variables critiques (prérequis Domoticz)

| Variable | Rôle |
|---|---|
| `tydom_bridge_host` | Adresse/port bridge Tydom |
| `tydom_bridge_auth` | Credentials bridge Tydom |
| `freebox_host` | Adresse Freebox API |
| `freebox_apptoken` | Token API Freebox |

## Conventions de code dzVents

- **Nil, jamais null** : utiliser `nil` explicitement dans les comparaisons
- **Variables temporaires locales** : toute variable temporaire doit être préfixée `local`
- **État partagé** : uniquement via `domoticz.globalData` (jamais variables globales)
- **Logs** : format `[Domaine] [uuid] message`, utiliser `tostring()` pour variables nil
- **UUID** : généré via `domoticz.helpers.uuid()`, propagé dans logs et headers HTTP
- `freebox_devices`
- `param_temp_matin`
- `param_temp_soir`
- `param_volet_reveil`
- `param_volet_matin`
- `param_volet_soir`
- `param_lampe_salon_soir`
