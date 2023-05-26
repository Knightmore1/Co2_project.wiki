# Définition
**Le protocole MQTT fonctionne sur la couche 5 (session) du modèle TCP. Le protocole MQTT sert principalement pour la télémétrie (par exemple avec un capteur de température donc avec une Arduino). Mais également dans le smart things (dans notre cas la Raspberry). Mais aussi dans l'univers du mobile (comme par exemple Facebook qui doit mettre a jour les likes en temps réelles).**

## Comment il fonctionne ?
Ce protocole fonctionne sur le principe du Pub (Publish)/ Sub (Subscribe). Ce principe est défini par un appareil qui pourrait émettre une information (un capteur de température, de CO2, d'humidité,..) et d'une personne qui a souscrit à une information (Ordinateur, Ordinateur portable, Téléphone mobile,..). Toute personne étant abonné à un __topics__ peut recevoir l'information en fonction de leurs abonnements. Toutes personnes peuvent créer des abonnements et souscrire. Il est bidirectionnel, ce qui veut dire que l'on peut envoyer des informations et recevoir.

## Topics ?
Les topics sont comme l'autoroute de l'information. On publie sur un topic. Le topic est calibré avec des "/" qui correspondent à l'organisation de l'information. (exemple: Sensors/device1/temperature)

## Pourquoi l'utiliser ?
Il est le plus utilisé pour les IOT. MQTT est une excellente solution pour assurer la communication entre appareils et son adoption devrait être de plus en plus large à l’avenir. Dans le cadre d’un logiciel écrit en langage C, il simplifie beaucoup la gestion du réseau, notamment les cas de connexion/reconnexion.