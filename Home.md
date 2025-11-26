# Troubleshooting  DNS
Auteur(s) : Oumou Fofana

Date : 25 novembre 2025

Usage des IAGs : Aucun


# 1. Bug Report
Le directeur signale des difficultés d’accès à Internet et aux services internes de l’entreprise.

Description du système : Le bug s’est produit sur la simulation réseau GNS3 de la situation 1 fournie.

J’ai lancé GNS3 et démarré la VM, en vérifiant qu’elle avait bien accès à Internet.

J’ai démarré les deux postes clients et les deux serveurs.

Sur le serveur DHCP sous Linux, j’ai exécuté la commande :dhcpd -d

Sur le résolveur DNS, j’ai exécuté : named -g

Enfin, sur le poste "direction", j’ai simulé une navigation en faisant : 
"ping www.google.com " Le ping a échoué, ce qui confirme le problème de connexion.

# 2. Collecte des symptômes

* Vérification de l’adressage IP :
Outil utilisé : "ip a" sur la machine direction.

Objectif : vérifier si le poste a reçu une adresse IP valide du DHCP.

Résultat attendu :
Le poste doit posséder une adresse du réseau interne.

Résultat obtenu :
L’adresse IP est correctement attribuée (capture à insérer).
Le poste client possède bien une configuration IP valide. Le problème ne vient donc pas de l’adressage.

* Vérification de la connectivité Internet
Outil utilisé :"ping" sur la machine direction
Tests effectués :ping 8.8.8.8 et ping www.google.com

- ping 8.8.8.8

Résultat attendu :
Réception de réponses ICMP Echo Reply ,la machine doit atteindre Internet.

Résultat obtenu :
Le ping vers 8.8.8.8 fonctionne correctement donc la connectivité IP vers Internet est opérationnelle.
<img width="975" height="191" alt="Capture d&#39;écran 2025-11-24 185424" src="https://github.com/user-attachments/assets/762bd06c-edaf-45f0-b6bc-b659bc475650" />

- ping www.google.com

Résultat attendu :
La résolution de nom doit fonctionner, suivie de réponses ICMP.

Résultat obtenu :
Le ping échoue : le nom de domaine ne peut pas être résolu.
<img width="1011" height="171" alt="Capture d&#39;écran 2025-11-24 185529" src="https://github.com/user-attachments/assets/2d13515f-da77-4166-8a80-a62bc89e3eda" />
Le problème n’est pas la connectivité, mais bien la résolution DNS.

* Vérification du fonctionnement du résolveur DNS
Outil utilisé : dig
Machine : poste direction "dig @192.168.0.2 www.google.com"

Résultat attendu :
Le résolveur DNS doit retourner une réponse valide avec une adresse IP pour [www.google.com]

Résultat obtenu : Warning: recursion requested but not available. Le résolveur ne répond pas aux requêtes récursives.

* Observation réseau
Outil utilisé : Wireshark pour analyser le trafic DNS et ICMP sortant.
Résultat attendu :
Paquets DNS partant vers 192.168.0.2 et des réponses revenant

Résultat obtenu :
Paquets DNS envoyés, mais aucune réponse DNS reçue
<img width="1920" height="1080" alt="Capture d&#39;écran 2025-11-24 183802" src="https://github.com/user-attachments/assets/db3e681f-31c7-4c79-9ba4-c9590dd8da29" />
Le résolveur DNS reçoit les requêtes mais ne renvoie rien (pas de récursion).

3. Identification et description du problème
Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.
Exemple fictif et non technique :

Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.
J'investigue et récolte un indice : mon fils a du chocolat sur le visage
Hypothèse : mon fils a mangé le chocolat.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident.
Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.
4. Proposition de solution
Une fois le problème identifié, il faut le corriger.

Expliquez les changements effectués pour rétablir l'état attendu du système.
Validez votre résolution :
donnez les commandes à utiliser pour prouver que le bug est résolu.
montrer une preuve (screenshot) que c'est bien le cas
]
* 