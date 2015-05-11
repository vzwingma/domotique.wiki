## Architecture physique

L'application est basée sur un [Raspberry Pi 2](https://github.com/vzwingma/domotique/wiki/Raspberry-Pi) et les modules radio [Emetteur/Recepteur 433MHz](http://www.seeedstudio.com/wiki/index.php?title=433Mhz_RF_link_kit)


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
- [Architecture Module radio](https://github.com/vzwingma/domotique/wiki/_Architecture-%3A-Module-Radio-In)