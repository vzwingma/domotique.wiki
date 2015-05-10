### Composants logiciels

Cette page présente l'installation des composants logiciels de Домаtique
* Le serveur [Talend ESB](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#talend-esb)
* Les modules logiciels OSGi :
  * [Communs](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#communs)
  * Gestion des [événements et traçabilité](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#gestion-des-%C3%A9v%C3%A9nements-et-tra%C3%A7abilit%C3%A9)
  * Interface de [Commandes et Interface REST](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#gestion-des-commandes-et-interface-rest)
  * Interface avec la [Freebox](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#interface-freebox)
  * Interface avec la télévision [Freebox TV](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#interface-freebox-tv)


***

#### Communs

##### Installation
Depuis la console Talend : 

- `bundle:install -s mvn:com.terrier.domotique/communs/0.0.1-SNAPSHOT`

***

#### Gestion des événements et traçabilité

##### Pré-requis
- Installer le bundle [Communs](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#communs) 
- Installer la feature camel:eventadmin (`feature:install camel-eventadmin`)

##### Installation
Depuis la console Talend : 

- `bundle:install -s mvn:com.terrier.domotique/events/0.0.1-SNAPSHOT`

***

#### Gestion des commandes et Interface REST

##### Pré-requis
- Installer le bundle [Communs](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#communs) 
- Installer la feature camel:jetty (`feature:install camel-jetty9`)

##### Installation
- Copier le fichier de configuration `domatique-commandes.cfg` dans TESB_SE-V6.0.0\container\etc
- Modifier les valeurs de la manière suivante : 

     > `commandes.rest.host=localhost`

     > `commandes.rest.port=9090`

Depuis la console Talend : 

- `bundle:install -s mvn:com.terrier.domotique/commandes/0.0.1-SNAPSHOT`

***

#### Interface FREEBOX

##### Prérequis
- Installer la feature camel:http4 (`feature:install camel-http4`)
- Installer la feature camel:gson (`feature:install camel-gson`)
- Installer le bundle [Communs](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#communs) 

##### Installation
- Copier le fichier de configuration `domatique-interface-box.cfg` dans TESB_SE-V6.0.0\container\etc
- Modifier les valeurs de la manière suivante : 

     > Connexion à l'API v3 de la freebox

     > `interface-box.api.3.url=http4://mafreebox.freebox.fr/api/v3/`

     > `interface-box.api.3.app.token=`[Token applicatif](http://dev.freebox.fr/sdk/os/login/) généré depuis la freebox

     > `interface-box.api.3.app.id=`Identifiant application associé au token

     > `interface-box.api.3.id=2`

     > Période de supervision des connexions réseau (en seconde)

     > `interface-box-spv-connexions=60`

     > Compteur avant changement d'état

     > `interface-box.compteur.chgt.etat=3`



Depuis la console Talend : 

- `bundle:install -s mvn:com.terrier.domotique/interface-box/0.0.1-SNAPSHOT`

***

#### Interface FREEBOX TV

##### Prérequis
- Installer la feature camel:http4 (`feature:install camel-http4`)
- Installer le bundle [Communs](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#communs) 

##### Installation
- Copier le fichier de configuration `domatique-interface-box.cfg` dans TESB_SE-V6.0.0\container\etc
- Modifier les valeurs de la manière suivante : 
> Commande d'interface avec la Télécommande

> ` interface-tv.code.freebox=`Code de la télécommande

> ` interface-tv.url.freebox=http4://hd1.freebox.fr/pub/remote_control`

> Tempos

> `interface-tv.tempo.demarrage=10000`

> `interface-tv.tempo.touche=500`



Depuis la console Talend : 
- `bundle:install -s mvn:com.terrier.domotique/interface-tv/0.0.1-SNAPSHOT`

***
***
### Socle logiciel
***
***

#### Talend ESB

##### Installation
- Télécharger l'archive TalendESB depuis le site de Talend
- Dézipper l'archive

##### Configuration
- Copier les fichiers du répertoire des sources \domotique\src\main\resources\karaf\etc dans TESB_SE-V6.0.0\container\etc\

- Editer le fichier TESB_SE-V6.0.0\container\etc\org.ops4j.pax.url.mvn.cfg et compléter les clés 
- `org.ops4j.pax.url.mvn.settings`
- `org.ops4j.pax.url.mvn.localRepository`
pour lier le serveur au repository Maven


##### Démarrage
1. Dans TESB_SE-V6.0.0\container\bin, lancer la commande trun.{sh ou bat}