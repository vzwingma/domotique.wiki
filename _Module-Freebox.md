Ce module réalise l'interface avec la Freebox v6 (API v3).

### Fonctions

##### Présence d'occupants

Périodiquement, le module interroge la freebox pour compter le nombre de smartphones connectés. Si le nombre change par rapport à l'interrogation précédente, le module envoie un message JMS (cf. [#2](https://github.com/vzwingma/domotique/issues/2)).

Si le nombre est 0, il n'y a personne, et le module envoie un message d'absence. Sinon, il envoie un message de présence



### Architecture
[lien](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Freebox)

### Installation
[lien](https://github.com/vzwingma/domotique/wiki/Installation-(DevMode)#interface-freebox)