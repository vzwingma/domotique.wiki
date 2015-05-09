### Description

Ce module [interface-box] pilote l'interface avec l'API v3 de la freebox.

### Conception interne 

Il est composé de 4 routes CAMEL : 
- ##### IFBX-ConnexionsSmartphones (timer)

     Déclenche périodiquement l'appel à la liste des connexions réseau

- ##### IFBX-ConnexionsReseau : direct:ifbx-reseaux : 

     Lance la connexion, l'appel à l'API Freebox interface/reseau et se déconnecte

- ##### IFBX-Connexion : direct:ifbx-connexion

     Connexion à l'API Freebox et récupère le token de session dans le body

- ##### IFBX-Deconnexion : direct:ifbx-deconnexion

     Déconnecte la session 