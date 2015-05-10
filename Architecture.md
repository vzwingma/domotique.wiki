## Architecture logicielle

### Système central 

L'application est basée sur Talend ESB 6.0 : 
- Conteneur de bundles OSGi : KARAF
- Framework de routage  : Camel
- [Messaging OSGi](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Messaging) : [OSGi EventAdmin](http://felix.apache.org/documentation/subprojects/apache-felix-event-admin.html)
  
##### Modules applicatifs : 
- [Architecture Module Commandes](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Commandes)
- [Architecture Module Freebox](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Freebox)
- [Architecture Module Freebox TV](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Freebox-TV)
- [Architecture Module Evénements et traçabilité](https://github.com/vzwingma/domotique/wiki/_Architecture-:-Module-Ev%C3%A9nements)