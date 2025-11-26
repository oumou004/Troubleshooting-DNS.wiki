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
![
<img width="1011" height="171" alt="Capture d&#39;écran 2025-11-24 185529" src="https://github.com/user-attachments/assets/2d13515f-da77-4166-8a80-a62bc89e3eda" />
](url)




2. Collecte des symptômes
Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré. Pour cela, à vous d'utiliser les bons outils !

Dans ce rapport, pour chaque outil utilisé :

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu)
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances)
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse)
Liste des outils :
Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :

Wireshark,
netstat,
les logs du/des services concernés
Selon les cas, vous pourriez aussi utiliser :

ping,
traceroute,
ip a,
dig/nslookup,
affichage de fichiers systèmes,
nmap, ...
Note : Au stade actuel, vous ne devez toujours pas aller examiner les fichiers de configuration. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.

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
