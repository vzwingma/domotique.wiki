# Maillage Zigbee

## Objectif

La vue graphique de deCONZ permet d'observer les équipements et les relations radio visibles du réseau à un instant donné. Elle peut aider au diagnostic et à documenter l'installation.

Après l'ouverture de la vue, les liens et leurs indicateurs LQI peuvent mettre quelques minutes à apparaître. La carte évolue avec l'activité, l'alimentation des appareils et le routage Zigbee : elle ne constitue ni une mesure exhaustive ni une représentation permanente de la qualité radio.

## Rôles des équipements

Les rôles ci-dessous décrivent les équipements connus de l'installation. Ils ne permettent pas, à eux seuls, de déduire leur position sur la carte ni leur parent ou leurs voisins réels.

- **Coordinateur** : ConBee III gérée par deCONZ, sur le canal Zigbee `15`.
- **Routeurs secteur** : ampoules Hue et prises `Xiaomi SP-EUC01` et `lumi.plug.maeu01`. Alimentés sur secteur, ces équipements sont susceptibles de relayer le trafic Zigbee. Vérifier l'état et le rôle affichés dans la version de deCONZ utilisée plutôt que d'inférer un routage précis.
- **Terminaux sur pile** : capteurs `WSDCGQ11LM`, `MCCGQ11LM`, `WXKG11LM` et boutons Hue. Ces terminaux sur pile ne sont pas à décrire comme des routeurs.

Ne pas attribuer une pièce, un voisin ou une qualité de liaison à un appareil sans élément vérifié dans la capture ou confirmé par l'utilisateur.

## Procédure VNC pas à pas

La procédure ci-dessous est à réaliser ponctuellement pour consulter la vue graphique. VNC doit être désactivé après la capture.

1. Sur le Raspberry Pi, vérifier l'état du service deCONZ et la configuration réellement utilisée. Le service de production est défini dans `_docker/envs/pi/domotique-compose.yml`. Ne pas remplacer son compose complet par un exemple générique.
2. Ajouter temporairement au service deCONZ les variables VNC suivantes en les fusionnant avec le bloc `environment` existant. Ajouter le mapping de port dans `ports` uniquement si le service n'utilise pas `network_mode: host` :

   ```yaml
   environment:
     DECONZ_VNC_MODE: "1"
     DECONZ_VNC_PORT: "5900"
     DECONZ_VNC_PASSWORD: "<MOT_DE_PASSE_VNC_A_CONFIGURER_LOCALEMENT>"
   ports:
     - "5900:5900"
   ```

   Cet extrait est à adapter, pas un compose complet. Si `network_mode: host` est activé, ne pas déclarer de mapping `ports` : le port du processus est alors exposé par le réseau hôte. Ne jamais mettre un vrai mot de passe dans le wiki, un exemple, les journaux, le dépôt ou un commit. Configurer le secret localement, de préférence avec un gestionnaire de secrets ou une variable locale exclue du dépôt si le déploiement le permet. Limiter l'accès au LAN ou au poste d'administration : VNC n'est pas destiné à être exposé sur Internet.
3. Recréer ou redémarrer le service selon la [procédure Docker](Docker), puis vérifier qu'il est sain et que le port est joignable depuis le poste d'administration. Cette mise à jour documentaire n'active pas VNC et ne modifie pas le service en production.
4. Depuis un client VNC du réseau local, se connecter à `IP_du_Pi:5900` avec le mot de passe configuré localement. Ouvrir l'interface graphique de deCONZ et afficher la vue du réseau ou du maillage. Reprendre le nom exact de cette vue dans l'interface utilisée ; il peut varier selon la version.
5. Laisser la vue ouverte quelques minutes afin que les liens et les valeurs ou indicateurs LQI apparaissent. Attendre que la carte soit suffisamment renseignée avant la capture ; noter la date, l'heure locale si connue et la version utilisée.
6. Faire la capture, vérifier son contenu et masquer les informations sensibles éventuelles avant de la transmettre pour inclusion dans le wiki.
7. **Désactiver VNC après la capture** : retirer les variables temporaires et le mapping `5900:5900` s'il a été ajouté, puis recréer ou redémarrer le service. Vérifier que VNC n'est plus accessible. Ne pas enlever les ports `9102` et `9143` du service existant.

## Lecture de la carte

- **Nœuds et icônes** : équipements Zigbee et coordinateur représentés par deCONZ. La forme, l'icône et les champs disponibles peuvent dépendre de la version.
- **Lignes** : relations ou liens affichés par deCONZ entre des nœuds. Ils représentent l'état connu par l'application ; ils ne prouvent pas qu'un paquet circule constamment et ne forment pas une carte radio exhaustive.
- **Couleurs et LQI** : décrire uniquement la légende effectivement visible dans la version capturée. Le LQI est un indicateur de qualité de lien rapporté par Zigbee ; sa valeur et les couleurs ne constituent pas à elles seules une mesure universelle de portée ou de fiabilité. Ne pas inventer de correspondance couleur/seuil ; reporter la légende et les valeurs visibles uniquement si elles sont lisibles.
- **Adresse NWK** : adresse réseau courte affichée pour un nœud, utile pour le distinguer dans le réseau courant. Elle ne doit pas être confondue avec l'adresse IEEE ni présentée comme un identifiant permanent.
- **Node Info** : à la sélection d'un nœud, relever les champs réellement présentés par le panneau ou l'infobulle « Node Info » (par exemple le nom, le type, l'adresse NWK ou les informations de lien disponibles dans cette version). Ne nommer que les champs vérifiés ; ne pas interpréter une information absente.

## Capture datée

**Date :** 16 novembre 2026. **Version :** deCONZ `2.33.2` est la version documentée pour le déploiement ; elle reste à confirmer pour cette capture. **Canal :** `15`, valeur documentée pour le réseau.

![Carte du maillage Zigbee deCONZ — capture du 16 novembre 2026, libellés et identifiants anonymisés](images/deconz-maillage-zigbee-2026-11-16.png)

La capture anonymisée montre des nœuds de plusieurs catégories et des lignes de liaison visibles. Les noms de pièces et identifiants d'appareils ont été masqués. Aucune légende LQI ni valeur LQI lisible n'apparaît dans cette capture ; aucune correspondance de couleur ni qualité de liaison n'est donc déduite ici.

## Éléments à compléter par l'utilisateur

- Heure locale de la capture, si elle est connue.
- Version de deCONZ effectivement observée au moment de la capture.
- Confirmation du nom de fichier et de la légende de l'image.
- Identification des équipements ou noms restant à reconnaître sur la carte.
- Détails de la légende LQI réellement visibles (couleurs, valeurs et unités, si indiquées), ou confirmation qu'elle n'est pas présente.
- Observations confirmées par l'utilisateur et zones éventuellement illisibles.
- Confirmation que le masquage des identifiants et des noms de pièces est suffisant.

## Limites et dépannage

- La carte peut être incomplète ou évoluer. Laisser deCONZ quelques minutes pour faire apparaître les liens et indicateurs LQI, puis vérifier à nouveau après une période d'activité. L'absence d'une ligne ne démontre pas à elle seule qu'un appareil est hors service.
- Les journaux de deCONZ peuvent compléter le diagnostic, mais ne remplacent pas la carte. Ne pas publier de journaux contenant des identifiants, adresses privées, clés ou autres données sensibles.
- L'indication **Parent NWK** d'un équipement Xiaomi, lorsqu'elle est disponible, peut renseigner sur le parent observé. Elle ne doit pas être supposée stable ni interprétée seule comme une garantie de qualité de liaison. Ne relever sa valeur que si elle est effectivement exposée par l'interface ou les données consultées.
- **`DECONZ_DEBUG_ZDP`** est une piste de diagnostic alternative ou avancée pour obtenir des traces liées à ZDP. Vérifier la prise en charge et les modalités propres à la version et au conteneur déployés ; ne pas inventer de valeur, syntaxe ou commande. Le diagnostic verbeux est temporaire, peut produire beaucoup de journaux et doit être désactivé après collecte.

## Bonnes pratiques

- Laisser les ampoules Hue alimentées en gardant leurs interrupteurs muraux en position allumée. Couper leur alimentation peut les rendre indisponibles et perturber les observations du réseau.
- Utiliser une rallonge USB adaptée pour éloigner la ConBee III du Raspberry Pi et réduire les perturbations radio ou USB. Cela ne résout pas à lui seul tous les problèmes de portée.
- Après un changement important (déplacement, ajout ou retrait d'un équipement, changement d'alimentation ou de réseau), attendre la stabilisation puis mettre à jour la capture avec une nouvelle date. Conserver l'ancienne image uniquement si elle a une valeur historique clairement légendée.
- Désactiver VNC après usage et ne jamais stocker son secret dans le wiki.
