Ce module réalise les commandes de l'applications

### Fonctions

##### Interface REST

Le module expose une interface REST permettant de réaliser les commandes domotiques de chacun des modules et retourne un code HTTP
- 200 : si la commande réussi

Sinon il y a un code HTTP d'erreur et un message correspondant.
- 404 : Si la commande est introuvable ou si le module est arrêté

La liste des services REST est défini dans la page [Architecture](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Commandes)

##### Recettes

Ce module gère également les "recettes" qui sont un ensemble d'actions qui peuvent être déclenchées simultanément.

### Architecture
[lien](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Commandes)

### Installation
[lien](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#commandes)