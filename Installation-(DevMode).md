### Composants logiciels

Cette page présente l'installation des composants logiciels de Домаtique
* Le serveur [Talend ESB](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#talend-esb)
* Les modules logiciels OSGi :
  * Interface de commande REST
  * Interface de commande avec la [Freebox](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#interface-freebox)
  * Interface de commande avec la télévision [Freebox TV](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#interface-freebox-tv)


***

#### Interface FREEBOX

##### Installation
_Prérequis : _

Installer la feature camel:http4 (`feature:install camel-http4`)

Depuis la console Talend : 
- `bundle:install -s mvn:com.terrier.domotique/interface-box/0.0.1-SNAPSHOT`

***

#### Interface FREEBOX TV

##### Installation
_ Prérequis : _
Installer la feature camel:http4 (`feature:install camel-http4`)

Depuis la console Talend : 
- `bundle:install -s mvn:com.terrier.domotique/interface-tv/0.0.1-SNAPSHOT`

***

#### Talend ESB

##### Installation
1. Télécharger l'archive TalendESB depuis le site de Talend
2. Dézipper l'archive

##### Configuration
3. Editer le fichier TESB_SE-V6.0.0\container\etc\org.ops4j.pax.url.mvn.cfg et compléter les clés 
`- org.ops4j.pax.url.mvn.settings`
`- org.ops4j.pax.url.mvn.localRepository`
pour lier le serveur au repository Maven


##### Démarrage
1. Dans TESB_SE-V6.0.0\container\bin, lancer la commande trun.{sh ou bat}