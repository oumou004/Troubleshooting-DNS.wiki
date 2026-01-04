# Troubleshooting Web situation 2

Auteur(s) : Oumou Fofana

Date : 04/01/2026

Usage des IAGs : Aucun

# 1. Bug Report
L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment. Le serveur gère toujours deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.

Aujourd'hui, le site http://www.woodytoys.lab refuse de s'afficher. Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html. Le blog, quant à lui, ne semble pas touché par la même bizarrerie.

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

<img width="874" height="254" alt="Capture d&#39;écran 2025-12-15 135127" src="https://github.com/user-attachments/assets/5f0a2a8b-0f18-42d4-85ab-a63d76421e61" />

 Les réponses ICMP sont bien reçues depuis l’adresse IP du serveur web.

` 2- netstat -nltp`

Machine : serveur web www

Résultat attendu : Apache écoute sur le port 80

Résultat obtenu :
<img width="834" height="148" alt="Capture d&#39;écran 2025-12-15 140027" src="https://github.com/user-attachments/assets/1d7a12e0-6486-4d5c-b043-70d015c83f5c" />
Apache écoute bien sur le port 80 

**3. Vérification du fonctionnement des sites**

Outil utilisé : "links"

Machine : poste direction 

Résultat attendu : accès aux sites via HTTP.

commande: `links http://www.woodytoys.lab ` 
<img width="939" height="253" alt="image" src="https://github.com/user-attachments/assets/f1c27d20-1a02-4efe-b835-c5ff3bed8a34" />

commande: `links  http://blog.woodytoys.lab`

<img width="920" height="255" alt="Capture d&#39;écran 2025-12-15 134220" src="https://github.com/user-attachments/assets/d6ad582b-b8fb-4471-9f27-86082fb170de" />

commande: `links http://www.woodytoys.lab/index.html ` 


<img width="836" height="204" alt="Capture d&#39;écran 2025-12-15 142701" src="https://github.com/user-attachments/assets/9a3f9128-02ad-4e9b-98ce-e846ae3c6652" />

 Résultat obtenu : le site http://www.woodytoys.lab refuse de s'afficher. Par contre, la page d'accueil "http://www.woodytoys.lab/index.html" est bien accessible et le site http://blog.woodytoys.lab s'affiche aussi.

**4.  Observation réseau**

Outil utilisé : Wireshark pour analyser le trafic .

Toutes les requêtes HTTP (Links, auditeurs.labs, blog…) se font sur le port 80.

<img width="1117" height="332" alt="Capture d&#39;écran 2025-12-15 142013" src="https://github.com/user-attachments/assets/1d67a78a-d498-4d13-9a26-0435f53d99c2" />



# 3. Identification et description du problème
Sur base des symptômes observés et des différents tests effectués, il est à présent possible de formuler une hypothèse cohérente concernant le bug.

Tout d’abord, le ping vers l’adresse **8.8.8.8** réussit, ce qui confirme que la connectivité Internet fonctionne.
L’analyse des différents outils de diagnostic montre que :


Apache est démarré correctement et écoute sur le port 80.
Les requêtes HTTP arrivent bien sur le serveur et sont traitées sans erreur.
Le fichier index.html du site [www.woodytoys.lab](http://www.woodytoys.lab/) existe et est accessible .

Le site blog.woodytoys.lab fonctionne normalement.

En revanche, le ping vers **www.woodytoys.lab** échoue, ce qui indique que le problème se situe au niveau de l’URL racine pour ce site.
En consultant le fichier de configuration** /etc/apache2/sites-available/www-woodytoys-lab.conf**, on trouve ceci

<img width="924" height="632" alt="Capture d&#39;écran 2025-12-15 150644" src="https://github.com/user-attachments/assets/69ce5bca-3708-4bb0-8cee-22a0883f5e03" />

Le **DirectoryIndex **indique un mauvais nom qui est "home.html" au lieu de "index.html".
Le problème est donc dû à une mauvaise configuration du VirtualHost [www.woodytoys.lab](http://www.woodytoys.lab/) du fichier d’index.


# 4. Proposition de solution
Pour corriger le problème, il faut modifier la ligne fautive en remplaçant le "DirectoryIndex" par index.html. Après cette modification, il faut redémarrer les services puis effectuer des tests afin de vérifier que tout fonctionne à nouveau normalement.

<img width="889" height="605" alt="Capture d&#39;écran 2025-12-15 150705" src="https://github.com/user-attachments/assets/f1efb7ce-a317-47bc-9ca0-4e80529010cd" />


Pour vérifier le bon fonctionnement on va reproduire le **ping **qui révélait le problème:

<img width="809" height="269" alt="Capture d&#39;écran 2025-12-15 151207" src="https://github.com/user-attachments/assets/459a51e6-a8c4-4e99-a995-dceb40ea99c3" />

On constate à présent que le ping fonctionne.

<img width="905" height="294" alt="Capture d&#39;écran 2025-11-24 185710" src="https://github.com/user-attachments/assets/761ae5a4-a735-4fe1-90dc-b17dd4af48d8" />



