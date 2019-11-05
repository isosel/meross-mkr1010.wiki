# **Objectifs**
Contrôler une prise murale connecté avec une carte Arduino.
![](https://zupimages.net/up/19/43/pv6l.png)

# **Liste du matériel**
    ♦ Une carte Arduino MKR Wifi 1010
    ♦ Une prise murale connecté : "Smart Wi-Fi Plug" modèle MSS210-EU/FR de chez Meross
    ♦ Une connexion à internet
    ♦ Un smartphone avec l'application Meross
    ♦ Un ordinateur avec un émulateur Android (BlueStacks) pour installer Meross et WireShark

# **Résumé des avancements**
 
_MAJ 21/10/2019:_
A l'aide de WireShark, j'ai réussi à capturer des trames envoyées depuis l'application Meross, sous l'émulateur BlueStacks, vers internet, sous le protocole HTTP.

_MAJ 24/10/2019:_
Requête HTTP de type POST envoyée depuis le logiciel Postman, cela fonctionne très bien !!!

_MAJ 29/10/2019:_
Impossible de faire la même chose avec Arduino pour le moment, je continue mes recherches...

_MAJ 05/11/2019:_
La librairie ArduinoHttpClient.h ne fonctionne pas pour Meross: Elle sépare la requête HTTP en deux trame TCP: une 1ère de quelques octets contenant la chaîne de caractère "POST" et la 2nd contenant tout le reste de la requête. (voir la fonction request2() dans le code source de mon code)