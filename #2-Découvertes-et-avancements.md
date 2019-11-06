L'objectif de ce projet est de pouvoir contrôler à distance une prise connecté du fabriquant Meross, la Smart Wi-Fi Plug MSS210 avec une carte Arduino, la MKR Wifi 1010.

Mon objectif au tout début était de déterminer le protocole de communication utilisé par la Smart Plug. J'ai donc appairé la Smart Plug à mon point d'accès Wifi et à mon compte Meross. Depuis l'application sur mon smartphone, je peux donc éteindre ou allumer la Smart Plug. J'ai alors installé WireShark pour analyser le réseau mais je n'ai pas pu capture de trame en provenance de l'application.

WireShark sous Windows 10 est par défaut en Promiscuous Mode, c'est à dire qu'il peut analyser et capturer les trames qui ne sont pas destinées à la machine sur laquelle est installé WireShark (câblé en RJ45 ou à distance via la Wifi). Le Monitoring Mode ou RFMON (Radio Frequency MONitor) est un mode qui permet d'analyser et de capturer des trames sans avoir besoin d'être connecté à un point d'accès internet. Impossible sous Windows 10.

Une solution est de passer par Linux: https://behindthesciences.com/cyber-security-hacks/how-to-use-monitor-mode-on-windows-10-using-a-kali-linux-vm

En me renseignant sur Internet, j'ai pu trouver un projet similaire https://github.com/albertogeniola/MerossIot

J'avais donc compris que le protocole de communication "devait être" MQTT.

J'avais d'ailleurs posé une question ici: https://github.com/albertogeniola/MerossIot/issues/66

Aujourd'hui (21/10/2019) j'ai trouvé une autre approche pour visualiser les trames: un émulateur android sur Windows 10.

J'ai donc téléchargé BlueStacks et j'ai installé Meross et la bonne nouvelle est que je suis maintenant en mesure de capturer des trames envoyées depuis mon ordinateur jusqu'aux serveurs Meross, dont une trame HTTP contenant des informations importantes en rapport avec la commande envoyé vers la prise connecté:

A la fin de ces trames, on peut voir "Member Key: onoff Number value: 1 Key: onoff Key: togglex" avec Number value qui peut soit être 1 quand on veut activer la prise ou 0 pour la désactiver.

L'objectif maintenant est d'envoyer via la carte arduino MKR Wifi 1010, une requête HTTP de type POST à la prise connecté.

https://github.com/isosel/arduino-meross/wiki/Trame-HTTP-:-Power-ON

En utilisant le logiciel Postman, on peut contrôler à distance la Smart Plug: https://github.com/isosel/arduino-meross/wiki/%234-Postman-configuration

29/10/2019 - Les requêtes HTTP configurées sur la carte arduino ne fonctionnent toujours pas actuellement.

04/11/2019 - Impossible de créer une requête propre actuellement avec la cartr MKR Wifi 1010.
Cette vidéo: https://www.youtube.com/watch?v=32VcKyI0dio présente un code similaire, une requête de type POST qui a l'air de fonctionner mais qui ne fonctionne pas du tout dans mon cas.

idem ici avec la library "HttpClient". https://create.arduino.cc/projecthub/labsud/send-a-message-on-discord-f216e0

05/11/2019 - La librairie ArduinoHttpClient.h ne fonctionne pas pour Meross: Elle sépare la requête HTTP en deux trame TCP: une 1ère de quelques octets contenant la chaîne de caractère "POST" et la 2nd contenant tout le reste de la requête. (voir la fonction request2() dans le code source de mon code) Ce qui peut pour certain module ou serveurs être correctement interprété mais ce n'est pas le cas pour Meross. Je continue mes recherches.

05/11/2019 - Tout fonctionne. voir le code