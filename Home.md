# Troubleshooting  DNS situation 1
Auteur(s) : Oumou Fofana

Date : 27 novembre 2025  [l'initial](https://github.com/oumou004/Troubleshooting-DNS/wiki)

Usage des IAGs :pour la correction des fautes d'orthographe.

# 1. Bug Report
Le directeur signale des difficultés d’accès à Internet et aux services internes de l’entreprise.

Description du système : Le bug s’est produit sur la simulation réseau GNS3 de la situation 1 fournie.

J’ai lancé GNS3 et démarré la VM, en vérifiant qu’elle avait bien accès à Internet.

J’ai démarré les deux postes clients et les serveurs.

Sur le serveur DHCP sous Linux, j’ai exécuté la commande :dhcpd -d

Sur le résolveur DNS, j’ai exécuté : named -g

Enfin, sur le poste "direction", j’ai simulé une navigation en faisant : 
"ping www.google.com " Le ping a échoué, ce qui confirme le problème de connexion.

# 2. Collecte des symptômes

**1. Vérification de l’adressage IP :**

Outil utilisé : "ip a" sur la machine direction.

Objectif : vérifier si le poste a reçu une adresse IP valide du DHCP.

Résultat attendu :
Le poste doit posséder une adresse du réseau interne.

Résultat obtenu :
L’adresse IP est correctement attribuée.

<img width="963" height="398" alt="Capture d&#39;écran 2025-11-27 095302" src="https://github.com/user-attachments/assets/bce3bedf-a636-4c8d-b841-e8f092266b60" />


Le poste client possède bien une configuration IP valide. Le problème ne vient donc pas de l’adressage.

**2. Vérification de la connectivité Internet:**

Outil utilisé :"ping" sur la machine direction

Tests effectués :ping 8.8.8.8 et ping www.google.com

***  ping 8.8.8.8**

Résultat attendu :
Réception de réponses ICMP Echo Reply ,la machine doit atteindre Internet.

Résultat obtenu :
Le ping vers 8.8.8.8 fonctionne correctement donc la connectivité IP vers Internet est opérationnelle.
<img width="975" height="191" alt="Capture d&#39;écran 2025-11-24 185424" src="https://github.com/user-attachments/assets/762bd06c-edaf-45f0-b6bc-b659bc475650" />

` ping www.google.com`

Résultat attendu :
La résolution de nom doit fonctionner, suivie de réponses ICMP.

Résultat obtenu :
Le ping échoue : le nom de domaine ne peut pas être résolu.
<img width="1011" height="171" alt="Capture d&#39;écran 2025-11-24 185529" src="https://github.com/user-attachments/assets/2d13515f-da77-4166-8a80-a62bc89e3eda" />
Le problème n’est pas la connectivité, mais bien la résolution DNS.

**3. Vérification du fonctionnement du résolveur DNS**

Outil utilisé : dig

Machine : poste direction "dig @192.168.0.2 www.google.com"

Résultat attendu : Le résolveur DNS doit retourner une réponse valide avec une adresse IP pour [www.google.com]

Résultat obtenu : Warning: recursion requested but not available. Le résolveur ne répond pas aux requêtes récursives.

**4.  Observation réseau**

Outil utilisé : Wireshark pour analyser le trafic DNS et ICMP sortant.

Résultat attendu :
Paquets DNS partant vers 192.168.0.2 et des réponses revenant

Résultat obtenu :
Paquets DNS envoyés, mais aucune réponse DNS reçue.

<img width="1867" height="741" alt="image" src="https://github.com/user-attachments/assets/2b0c0c77-0cff-4844-be3b-249663cebbff" />

Le résolveur DNS reçoit les requêtes mais ne renvoie rien (pas de récursion).

# 3. Identification et description du problème
Sur base des symptômes observés et des différents tests effectués, il est à présent possible de formuler une hypothèse cohérente concernant le bug.
Tout d’abord, les postes clients reçoivent correctement une adresse IP, ce qui montre que la configuration réseau de base fonctionne. De plus, le ping vers l’adresse **8.8.8.8** réussit, ce qui confirme que la connectivité Internet fonctionne.
En revanche, le ping vers **[www.google.com)** échoue, ce qui indique que le problème se situe au niveau de la résolution DNS. Cette hypothèse est renforcée par l’exécution de la commande "dig @192.168.0.2 www.google.com", qui renvoie l’avertissement « **recursion requested but not available **». Cela signifie que le résolveur ne fournit pas de réponses récursives.
L’analyse du trafic dans Wireshark montre que les requêtes DNS quittent bien la machine, mais qu’aucune réponse DNS ne revient.
L’ensemble de ces observations montre clairement que le serveur DNS reçoit les requêtes mais ne les traite pas en mode récursif, ce qui empêche les clients d’obtenir une réponse correcte.

En consultant le fichier de configuration** /etc/bind/named.conf**, on trouve ceci

<img width="1206" height="754" alt="Capture d&#39;écran 2025-11-27 094929" src="https://github.com/user-attachments/assets/eb0e0f6c-8700-4001-9307-465f4bebc05d" />

Le **allow-recursion **indique une mauvaise adresse de réseau qui est(192.168.1.0) au lieu du
réseau de l’entreprise "192.168.0.0".
L’anomalie est donc confirmée au niveau du serveur DNS.

# 4. Proposition de solution
Pour corriger le problème, il faut modifier la ligne fautive en remplaçant l'adresse IP 192.168.1.0 par la bonne (192.168.0.0). Après cette modification, il faut redémarrer le service DNS puis effectuer des tests afin de vérifier que tout fonctionne à nouveau normalement.

Pour vérifier le bon fonctionnement on va reproduire le **ping **qui révélait le problème:

<img width="967" height="317" alt="Capture d&#39;écran 2025-11-24 185619" src="https://github.com/user-attachments/assets/14db7160-51f9-49ea-80be-60b21bbdc622" />


On constate à présent que le ping fonctionne. le directeur a donc de nouveau accès à Internet et aux services internes de l’entreprise.

<img width="905" height="294" alt="Capture d&#39;écran 2025-11-24 185710" src="https://github.com/user-attachments/assets/761ae5a4-a735-4fe1-90dc-b17dd4af48d8" />



