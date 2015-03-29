# HoMIDoM, le système complet de domotique pour la maison

HoMIDoM est un logiciel complet entièrement gratuit de gestion de système domotique multi-technologies pour la maison sous Microsoft Windows. Homidom est un projet Open-Source (libre) proposé gratuitement à toute la communauté !

## Une conception modulaire

En effet, grâce à sa conception modulaire, il permet de centraliser la gestion de technologies telles que :
    X10 : courant porteur,
    PLCbus : courant porteur,
    RFXCOM : réception et émission RF,
    1-wire : technologie filaire à faible cout,
    Zibase : boitier multi technologie principalement RF,
    USBuirt : contrôle infrarouge pour simuler ou réceptionner une télécommande,
    RFID : technologie sans contact
    Velleman k8055 et k8056 : carte électronique USB avec de multiples I/O
    Internet : météo en ligne, calendrier Google...
    Via les modules RFs : Chacon, Sondes Oregon Scientific, X10 RF, HomeEasy, Visonic, Ati...
    Openwebnet
    ...

## Son fonctionnement

Pour permettre une meilleure évolution, HoMIDoM est décomposé en plusieurs parties :
* Le service (ou serveur) : la partie intelligente, un service Windows qui centralise toute la gestion, propose ses services aux interfaces via le protocole SOAP (Service web)
* les drivers : sous forme de DLL, chaque driver permet l'intégration d'une technologie dans Homidom. Ils sont développé à part par les membres du projet ou par d'autres contributeurs. Le système étant ouvert, n'importe qui peut développer son propre driver pour étendre les possibilités et le proposer à la communauté (le serveur les chargent automatiquement au démarrage). 
* les interfaces : chaque interface permet de visualiser, gérer, modifier, interagir avec son système. Comme pour les drivers, n'importe qui peut ajouter une nouvelle interface à celles déjà existantes.
* l'administration principale : application à installer sur un PC équipé de Microsoft Windows,
* un client web et Android : HoMIWeB et HoMIDroiD, Interface web/android pour permettre la gestion depuis n'importe ou sur Internet ou ses machines locales... 
La technologie employée (SOAP) permet de développer une interface dans n'importe quel langage la supportant (c'est le cas des langages les plus courants)

## Un système évolué et simple

Homidom comporte un système permettant de gérer un historique complet de son installation domotique (courbes de température, activation des détecteurs de mouvements, images des caméras, allumage des lampes, consommation électrique...) pour permettre une bonne analyse de son système.

Le serveur est également équipé d'un système évolué et à la fois simple de MACRO. Ceci pour permettre d'automatiser toutes les tâches de sa maison : ouverture des volets roulants en fonction de la lumière, gestion du chauffage en fonction des différentes températures de la maison et de la présence des personnes, gestion de l'arrosage... tout est possible grâce à un ingénieux système permettant de créer des macros complexes très simplement.

**Toutes les informations sur le projet sur http://www.homidom.com**

