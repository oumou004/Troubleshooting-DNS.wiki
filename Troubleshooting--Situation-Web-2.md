# Troubleshooting Web situation 2

Auteur(s) : Oumou Fofana
Date : 04/01/2026
Usage des IAGs : Oui, pour la correction d'orthographe.

# 1. Bug Report
L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment. Le serveur gère toujours deux sites : le site [www.woodytoys.lab](http://www.woodytoys.lab/) et le site blog.woodytoys.lab.

Aujourd'hui, le site http://www.woodytoys.lab/ refuse de s'afficher. Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html. Le blog, quant à lui, ne semble pas touché par la même bizarrerie.
Description du système : Le bug s’est produit sur la simulation réseau GNS3 de la situation 2 fournie.

J’ai lancé GNS3 et démarré la VM, en vérifiant qu’elle avait bien accès à Internet.

J’ai démarré les deux postes clients et les serveurs.

Sur le serveur DHCP sous Linux, j’ai exécuté la commande :dhcpd -d

Sur le résolveur DNS, j’ai exécuté : named -g

Enfin, sur le poste "direction", j’ai simulé une navigation en faisant : 

"links http://www.woodytoys.lab " elle échoue, ce qui confirme le problème.

# 2. Collecte des symptômes

**1. Vérification de la connectivité Internet:**

Outil utilisé :"ping" sur la machine direction

Tests effectués :ping 8.8.8.8 et ping www.woodytoys.lab


***  ping 8.8.8.8**

Résultat attendu :
Réception de réponses ICMP Echo Reply ,la machine doit atteindre Internet.

Résultat obtenu :
Le ping vers 8.8.8.8 fonctionne correctement donc la connectivité IP vers Internet est opérationnelle.
<img width="975" height="191" alt="Capture d&#39;écran 2025-11-24 185424" src="https://github.com/user-attachments/assets/762bd06c-edaf-45f0-b6bc-b659bc475650" />

` Commande : ping www.woodytoys.lab`

Résultat attendu :
La résolution de nom doit fonctionner, suivie de réponses ICMP.

Résultat obtenu :

(
<img width="874" height="254" alt="Capture d&#39;écran 2025-12-15 135127" src="https://github.com/user-attachments/assets/5f0a2a8b-0f18-42d4-85ab-a63d76421e61" />
)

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



