### Description

Ce module [interface-box] pilote l'interface avec l'API v3 de la freebox.

### Conception interne 

Il est composé de 4 routes CAMEL : 
- **IFBX-ConnexionsSmartphones (timer)**

     Déclenche périodiquement l'appel à la liste des connexions réseau

- ##### IFBX-ConnexionsReseau (direct-vm:ifbx-reseaux)

     Créé la session avec la Freebox, appelle à l'API Freebox interface/reseau, récupère la liste des smartphones actifs.

     S'il y a un changement d'état sur le nombre de smartphones connectés, la route publie un EventAdminMessage [NetworkEvent/CONNECTED](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Messaging#interface-freebox)

     En parallèle, la route se déconnecte de la session

- **IFBX-Connexion (direct:ifbx-connexion)**

     Connexion à l'API Freebox et récupère le token de session dans le body

- **IFBX-Deconnexion (direct:ifbx-deconnexion)**

     Déconnecte la session 