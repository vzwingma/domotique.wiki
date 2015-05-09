### Description

Ce module est basé sur la spec OSGi EventAdmin et permet d'échanger des messages asynchrones entre les modules.

### Topics DOMAtique

##### Interface Freebox

- `com/terrier/domotique/interfaces/box/NetworkEvent/CONNECTED`

Les topics ci dessus contiennent les propriétés suivantes dans un bundle event object:

- `NetworkEventEnum.smartphoneEvent.id` = Id de l'evenement

- `NetworkEventEnum.smartphoneEvent.presents` = Booléen de présence de smartphones

***

### Topics systèmes 

##### Framework Events

- `org/osgi/framework/BundleEvent/STARTED`

- `org/osgi/framework/BundleEvent/ERROR`

- `org/osgi/framework/BundleEvent/PACKAGES_REFRESHED`

- `org/osgi/framework/BundleEvent/STARTLEVEL_CHANGED`

- `org/osgi/framework/BundleEvent/WARNING`

- `org/osgi/framework/BundleEvent/INFO`


***

##### Bundle Events

- `org/osgi/framework/BundleEvent/INSTALLED`

- `org/osgi/framework/BundleEvent/STARTED`

- `org/osgi/framework/BundleEvent/STOPPED`

- `org/osgi/framework/BundleEvent/UPDATED`

- `org/osgi/framework/BundleEvent/UNINSTALLED`

- `org/osgi/framework/BundleEvent/RESOLVED`

- `org/osgi/framework/BundleEvent/UNRESOLVED`


Les topics ci dessus contiennent les propriétés suivantes dans un bundle event object:

- `bundle.id`

- `bundle.symbolicName`

***

##### Service Events

- `org/osgi/framework/ServiceEvent/REGISTERED`

- `org/osgi/framework/ServiceEvent/MODIFIED`

- `org/osgi/framework/ServiceEvent/UNREGISTERING`


Les topics ci dessus contiennent les propriétés suivantes dans un service event object:

- `service`

- `service.id`

- `service.pid`