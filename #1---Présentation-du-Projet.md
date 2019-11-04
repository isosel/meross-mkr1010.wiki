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
 
_(MAJ 21/10/2019:)_
A l'aide de WireShark, j'ai réussi à capturer des trames envoyées depuis l'application Meross, sous l'émulateur BlueStacks, vers internet, sous le protocole HTTP.

_(MAJ 24/10/2019:)_
Requête HTTP de type POST envoyée depuis le logiciel Postman, cela fonctionne très bien !!!

_(MAJ 29/10/2019:)_
Impossible de faire la même chose avec Arduino pour le moment, je continue mes recherches...