- **Nom :** Zheng
- **Prénom :** Weili
- **Date :** 23/12/23
- **Classe :** 2TL2

#  Troubleshooting Web

# Les outils utilisés durant les 2 processus de troubleshooting 
### (Les machines utilisées sont marqués dans le mode opératoire plus bas)

## Commande : mkdir

La commande `mkdir` (make directory) est utilisée pour créer un nouveau répertoire (dossier) dans un système de fichiers Linux. Elle permet d'organiser les données en créant des espaces de stockage logiques pour les fichiers. Voici un résumé de son utilisation :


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


1. J'ai essayé de faire un links depuis le PC client vers www.formation.lab. Et j'ai lancé une capture Wireshark entre le switch et le serveur www afin de voir ce qu'il s'y passe. Sans surprise le links m'affiche une erreur.  


