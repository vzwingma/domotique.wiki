# Passerelle Tydom

Cette passerelle est une application NodeJS, basée sur le module [Tydom Client](https://github.com/mgcrea/node-tydom-client#readme) d'Olivier Louvignes.

Cette application expose une API REST, appelée par Domoticz, qui ensuite traduit les commandes vers la box Tydom, en ajoutant des fonctionnalités de traçabilité et de correlation, notamment avec l'id de corrélation (Header `X-CorrId`)

Le code source de l'application est [ici](https://github.com/vzwingma/domotique/tree/master/tydom-bridge)