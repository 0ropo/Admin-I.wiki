- **Nom :** Zheng
- **Prénom :** Weili
- **Date :** 23/12/23
- **Classe :** 2TL2

#  Troubleshooting Web

# Les outils utilisés durant les 2 processus de troubleshooting 
### (Les machines utilisées sont marqués dans le mode opératoire plus bas)

## Commande : mkdir

La commande `mkdir` (make directory) est utilisée pour créer un nouveau répertoire (dossier) dans un système de fichiers Linux. Elle permet d'organiser les données en créant des espaces de stockage logiques pour les fichiers. 

##  Commande : apache2ctl start

La commande `apache2ctl start` est utilisée pour démarrer le serveur web Apache sur les systèmes utilisant Apache HTTP Server. Elle permet de lancer le serveur et de mettre en service les sites web hébergés. 


# Commande : netstat -ltnpu

On utilise la commande `netstat ` pour afficher les connexions réseau actives et les ports associés sur un système Linux. Et voici les options que j'ai utilisées dans cette commande :

- `-l` : Affiche les sockets en écoute.
- `-t` : Affiche les sockets TCP.
- `-n` : Affiche les adresses et ports numériquement.
- `-p` : Affiche le processus associé à chaque connexion.
- `-u` : Affiche les sockets UDP.

***
# Commande : links

La commande `links` est un navigateur en mode texte utilisé dans les systèmes Linux pour accéder aux pages web à partir de l'interface en ligne de commande. Voici un aperçu de son utilisation 


## `Wireshark`

Wireshark est un outil utilisé pour capturer et analyser les paquets sur un réseau. Son utilisation principale consiste à capturer le trafic réseau et à l'analyser pour diagnostiquer les problèmes ou comprendre le fonctionnement du réseau.

***
## `nano`

"nano", est un éditeur de texte sur les systèmes de base Unix dont Linux. On peut principalement l'utiliser pour l'éditage, la modification, la sauvegarde de fichier. 

***
# Troubleshooting Web 1


## Symptôme 
Le site web interne de l'entreprise qui vous consulte a toujours été accessible via www.formation.lab ou bien 192.168.0.4. Malheureusement, ce site n'est plus accessible aujourd'hui. Pourriez-vous jeter un coup d'œil afin de trouver une solution au problème?


***



## Mode opératoire


0.Comme d'habitude j'ai lancé toute les machines, sauf que cette fois-ci il manquait des modules sur le serveur apache. J'ai du les réinstaller grâce à aux commandes suivantes:

* mkdir /etc/apache2/mods-enabled
* mkdir /etc/apache2/sites-enabled
* a2enmod mpm_prefork
* a2enmod authz_core
* a2enmod dir
* a2enmod mime

Puis j'ai lancé ma machine avec apache2ctl start.


1. J'ai essayé de faire un links depuis le PC client vers www.formation.lab. Et j'ai lancé une capture Wireshark entre le switch et le serveur www afin de voir ce qu'il s'y passe. Sans surprise le links m'affiche une erreur.  

2. En allant voir dans ma trace Wireshark je remarque que le client essaie de communiquer avec le port 80 mais on voit qu'il y'a une erreur. J'inspecte le serveur www qui tourne sous apache2 avec la commande netstat -lnput. On voit que le serveur apache écoute sur le port 8080 ce qui veut dire que le fichier de configuration a du être mal configuré.



![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20151159.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20151549.png)


3. Je vais dans etc/apache2/apache.conf et je change le fichier de configuration. En effet il a été mis sur 8080 il suffit donc de le mettre sur 80.
![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20152024.png)
![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20152036.png)
![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20154322.png)

4 J'ai relancé la machine et puis je suis allé vérifier sur la machine du client si tout fonctionne. Le links trouve la page html, ça fonctionne.


![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20153642.png)

## Description du problème
Le client essaie d'accéder au site web interne de son entreprise via formation.lab par son nom de domaine ou 192.168.0.4 par son adresse IP mais sans succès. Le problème vient de la machine www. Le fichier apache a été mal configuré ce qui explique pourquoi la page web est inaccessible. Il a été configuré sur le port 8080 mais le client fais une demande pour le port 80. Apache écoute sur le mauvais port, il suffit de changer la configuration.

## Solution proposée

On peut régler le problème en changeant le numéro de port sur la configuration de la machine www qui se trouve dans /etc/apache2/apache.conf

> Listen **80  **
> ServerName www.formation.lab

> IncludeOptional mods-enabled/*.load
> IncludeOptional mods-enabled/*.conf

> ErrorLog /var/log/apache2/error.log
> LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
> CustomLog /var/log/apache2/access.log combined
> LogLevel debug

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20153642.png)

***
# Troubleshooting Web 2

## Symptôme
La page d'accueil du site web interne de l'entreprise qui vous consulte a toujours été accessible depuis www.formation.lab ou encore 192.168.0.4. Aujourd'hui, ce lien ne donne plus de résultats.... Étrange car le site reste pourtant accessible via 192.168.0.4/index.html.  Qu'a-t-il pu se passer ?

## Mode opératoire

0. Même problème que dans premier troubleshooting, j'ai lancé toute les machines, et il manquait toujours des modules sur le serveur apache. J'ai du les réinstaller grâce à aux commandes suivantes:

* mkdir /etc/apache2/mods-enabled
* mkdir /etc/apache2/sites-enabled
* a2enmod mpm_prefork
* a2enmod authz_core
* a2enmod dir
* a2enmod mime

Puis j'ai lancé ma machine avec apache2ctl start.

1. J'ai utilisé la commande links 2 fois sur le pc client vers le serveur pour vérifier le problème et l'analyser dans Wireshark. La première fois avec l'url http://www.formation.lab/ et la deuxième fois avec http://www.formation.lab/index.html. Je confirme que la page html existe mais je soupçonne que la page par défaut n'a pas été configuré.

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20183800.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20183808.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20183815.png)



![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20183821.png)

2. En analysant ma trace je remarque que pour mon premier links il renvoie une erreur 404 (not found) et le deuxième renvoie un 200(OK) ce qui confirme mes soupçons. Les machines peuvent communiquer, mais il y'a un problème dans la configuration du serveur apache.

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20183911.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20183939.png)


3. Sur la machine www je vais dans /etc/apache2/apache2.conf et j'y ajoute la ligne DirectoryIndex index.html pour lui indiquer la page par défaut à afficher.

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20184120.png)



4. Je redémarre le serveur apache et je réessaie d'utiliser links depuis la machine cliente. Cette fois ça marche. J'y ai rajouté le paramètre -force-html pour qu'il n'apparaisse pas sous forme d'html "brut" mais interpreté.
![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20184403.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20184414.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-23%20184455.png)


***

## Description du problème

En observant de près les symptômes, je vois que la machine "Client-1" réussit à afficher la page d'accueil de [www.formation.lab](http://www.formation.lab/) uniquement lorsqu'elle fournit le chemin complet vers la page. J'en déduis qu'aucune page par défaut n'est configurée dans le fichier de configuration du serveur "apache2" pour être affichée lorsque les clients n'utilise pas l'URL complet.

## Solution proposée

Pour résoudre ce problème, j'ai configuré une page par défaut dans le fichier de configuration d'Apache pour permettre l'affichage automatique de la page d'accueil lorsqu'un client accède à un répertoire sans préciser de fichier. Il faut donc définir la directive DirectoryIndex pour spécifier les fichiers à utiliser comme pages par défaut. Une fois la modification effectuée, il faut redémarrer le serveur Apache pour appliquer les changements.

> Listen _80_
> ServerName www.formation.lab
> DirectoryIndex index.html

> IncludeOptional mods-enabled/*.load
> IncludeOptional mods-enabled/*.conf

> ErrorLog /var/log/apache2/error.log
> LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combin>
> CustomLog /var/log/apache2/access.log combined
> LogLevel debug