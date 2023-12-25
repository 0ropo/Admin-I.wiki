- **Nom :** Zheng
- **Prénom :** Weili
- **Date :** 22/12/23
- **Classe :** 2TL2


# Troubleshooting DNS 

# Les outils utilisés durant les 3 processus de troubleshooting 
### (Les machines utilisées sont marqués dans le mode opératoire plus bas)

***
## `ifconfig`

`ifconfig` est une commande utilisée dans les systèmes Unix et Linux qui affiche les informations sur les interfaces réseau d'un appareil.(dont l'adresse ip,mac,etc.) 

Ses fonctionnalités principales comprennent :
- L'affichage des interfaces réseau sur l'appareil.
- L'affichage des adresses IP, les masques de sous-réseaux et la passerelle par défaut.
- L'état d'activation des interfaces réseau.
- L'affichage des paquets transmis ou reçus.

***


## `dhclient`

`dhclient` est une commande utilisée pour obtenir une adresse IP à partir d'un serveur DHCP (Dynamic Host Configuration Protocol). 

Elle sert principalement à:
- Faire la demande d'une adresse IP, d'une passerelle et d'autres paramètres réseau à un serveur DHCP.
- Renouveler ou libérer une adresse IP attribuée précédemment par le serveur DHCP.
- Configurer dynamiquement des paramètres réseau sur un appareil.

***

## `ping`

`ping` est une commande Linux utilisée pour tester la connectivité réseau entre deux appareils. Elle envoie des paquets ICMP Echo Request et attend en retour des réponses ICMP Echo Reply. 

Elle fait principalement de :
- La vérification de la connectivité entre 2 appareils sur le réseau en utilisant des requêtes ICMP.
- L'identification des problèmes de connectivité, de latence ou de perte de paquets entre les appareils.
- L'utilisation de la commande avec des adresses IP ou des noms de domaine pour tester la résolution DNS et la connectivité réseau.

***

## Commande `dig`

La commande `dig` est un outil utilisé pour interroger les serveurs DNS (Domain Name System). Elle permet de récupérer des informations sur la résolution DNS, comme les enregistrements associés à un nom de domaine, les adresses IP, les serveurs de messagerie, etc.

## Commande nslookup

La commande `nslookup` est un outil de ligne de commande utilisé pour interroger les serveurs DNS afin d'obtenir des informations sur les noms de domaine et les adresses IP associées. Par rapport à dig, il a l'avantage d'afficher les informations plus simplement.


***




## `Wireshark`

Wireshark est un outil utilisé pour capturer et analyser les paquets sur un réseau. Son utilisation principale consiste à capturer le trafic réseau et à l'analyser pour diagnostiquer les problèmes ou comprendre le fonctionnement du réseau.

***
## `nano`

"nano", est un éditeur de texte sur les systèmes de base Unix dont Linux. On peut principalement l'utiliser pour l'éditage, la modification, la sauvegarde de fichier. 

***

# Troubleshooting DNS 1

## Symptôme
L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.

## Mode opératoire

1. Pour commencer, j'ai voulu vérifier la connectivité du PC du client au réseau. Grâce à ifconfig, j'ai pu observer que le PC client-1 ne possède pas d'adresse IP sur le réseau. Par la suite j'ai décidé d'effectuer un dhclient pour remédier à ce problème. Pour revérifier j'ai utilisé la commande ifconfig. Cette fois-ci, le PC du client-1 à bien reçu une adresse IP.

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20210941.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20211759.png)



2. Après vérification j'ai remarqué qu'il n'y a pas de problème au niveau de la connectivité à internet. Pour vérifier cela, j'ai utiliser plusieurs fois la commande ping. Une première fois sur l'adresse 8.8.8.8. J'ai utilisé l'adresse IP dans un premier temps afin de séparer le diagnostic de problème petit à petit. Le résultat du ping est positif puisque le PC reçoit une réponse. 

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20211819.png)

3. C'est lors d'un ping vers le nom de domaine www.google.com(8.8.8.8) que j'ai eu un message d'erreur. "ping: www.google.com.: Temporary failure in name resolution".
![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20211828.png)


4. J'ai effectué plusieurs dig pour vérifier si le serveur DNS est fonctionnel. Sans surprise la commande  dig www.google.com ne m'a donné aucune réponse. Cependant en faisant un dig @192.168.0.1 www.google.com je remarque que je reçois des informations. Cela me permet de conclure que le résolveur DNS est correctement configuré selon moi. J'ai été vérifié dans le fichier resolv.conf sur le PC du client et il n'a pas d'information concernant le résolveur DNS.
![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20215454.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20215511.png)

5. Effectivement en examinant les échanges capturée sur ma trace Wireshark, j'observe que lors de la requête DHCP de client-1 aucune information sur le serveur DNS n'est fournie(l'option 6 n'apparaît pas).

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20213105.png)


6. Je modifie le fichier dhcpd.conf qui se trouve dans /etc/dhcp/ avec nano. J'y ajoute "option domain-name-servers 192.168.0.1;" afin qu'il puisse donner l'info dans ses offer. Je relance le serveur DHCP et je fais un dhclient -r et un dhclient pour refaire une une demande d'adresse IP depuis le PC client. Une fois l'adresse IP obtenue, je vois que cette fois l'IP du serveur DNS est donné. Je fais donc un ping vers www.google.com et je reçois les réponses. J'ai aussi fais un dig www.google.com. Les 2 reçoivent des réponses.
![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20232817.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20232848.png)



## Description du problème

J'ai commencé par regarder si le PC avait une adresse IP valable. Après avoir vérifié la connectivité au serveur DHCP via une requête DORA, aucun problème n'a été trouvé. Cependant après avoir fait plusieurs ping, j'ai identifié des problèmes de résolution DNS. En regardant les échanges qui ont été capturées j'ai observé qu'il n'y avait pas d'information sur le serveur DNS qui a été offerte par le serveur DHCP. En allant vérifier je confirme que le fichier resolv.conf sur le PC ne contient pas d'adresse vers le résolveur DNS. **L'erreur viendrait donc du serveur DHCP.**

Je pense que le client ne peut pas naviguer sur internet à cause des problèmes de résolutions DNS. Si il n'a pas de résolveur DNS à qui faire des requêtes il ne peut pas savoir vers quel adresse IP s'orienter. 

## Solution proposée
La solution que je propose consiste à éditer le fichier de configuration du serveur DHCP. Il se trouve dans /etc/dhcp/ et porte le nom de dhcpd.conf. Il faut juste y ajouter la ligne "option-domain-name-servers 192.168.0.1;". Ensuite il faut juste le redémarrer et faire un dhclient -r sur le client et un dhclient afin d'actualiser les données. Ainsi le client recevra l'adresse du résolveur. J'ai réeffectuer un dig www.google.com et cette fois je reçois bien des réponses. Je termine par utiliser un ping vers www.google.com et ça fonctionne. 
![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20220027.png)

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-21%20232848.png)

***
# Troubleshooting DNS 2

## Symptôme
L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

## Mode opératoire

1. Je me suis connecté à l'ordinateur du client pour vérifier qu'il ait une adresse IP grâce à ifconfig. Comme c'était déjà le cas j'ai directement procédé à un ping www.google.com pour vérifier que le client ait accès à Internet. Le ping est réussi. J'en conclu pour l'instant qu'il sait qui est son résolveur DNS.


![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20100446.png)

![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20100517.png)


2. Par la suite j'ai décidé de faire un ping vers www.formation.lab. Comme le client l'a précisé dans les symptômes il n'a pas accès à Internet. Le ping m'indique un message d'erreur disant qu'il ne reconnait pas le nom de domaine. J'effectue un dig sur www.formation.lab pour vérifier et le résultat montre que le résolveur DNS ne connait pas de machine possédant ce nom de domaine. Cela laisse penser qu'il y'a un problème avec le SOA.


![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20100623.png)

![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20170626.png)

![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20100607.png)


3. Je vais voir dans Wireshark et je trouve dans ma capture que la réponse DNS ne contient pas d'adresse pour ce nom de domaine.(Il n'y a pas de "answer" donc pas de réponse)

![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20171118.png)


4. J'ai décidé de vérifier le fichier named.conf du résolveur pour commencer. J'utilise nano et je vois qu'il manque une zone vers formation.lab. Dans le doute j'ai aussi vérifié dans le fichier named.conf du SOA et il n'y a pas de problème. 

named.conf du résolveur:

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-22%20215948.png)


5. J'ai rajouté la zone manquante dans le fichier named.conf du résolveur DNS avec la commande nano. Puis j'ai relancé la machine avec named -g.

![](https://github.com/0ropo/Admin-I/blob/main/Capture%20d'écran%202023-12-22%20220149.png)



6. J'ai terminé par faire un dig et un ping sur www.formation.lab. Les 2 commandes reçoivent des réponses.

![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20172147.png)

![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20172134.png)


## Description du problème

Le client n'a pas pu accéder à l'intranet parce qu'il manquait une zone dans son résolveur DNS. Cette zone manquante concerne le SOA. Sans le SOA le résolveur ne peut faire sa demande à aucun appareil du réseau local qui possédait l'information sur le nom de domaine. 

## Solution proposée

Pour résoudre ce problème, il suffit de donner au résolveur l'adresse du SOA. Il faut lui donner une zone sur laquelle forwarder une fois qu'il reçoit une demande concernant une machine sur l'intranet. 

**zone "formation.lab" IN { **
         **type forward;**
         **forwarders { 192.168.0.2; }; **
         **forward only;**
**};**

En précisant ceci dans le named.conf du résolveur cela devrait résoudre le problème.

![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20172535.png)

![](https://github.com/0ropo/Admin-I/blob/dns2/Capture%20d'écran%202023-12-22%20172147.png)


***

# Troubleshooting DNS 3

## Symptôme
Symptôme : Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.  

## Description du mode opératoire

1. J'ai commencé par faire un ifconfig sur la machine du client pour vérifier qu'il ait bien une adresse IP. Je continue par faire un ping directement.
Sans surprise je reçois un message d'erreur. Je teste aussi avec nslookup pour vérifier, toujours sans succès.

![](https://github.com/0ropo/Admin-I/blob/dns3/Capture%20d'écran%202023-12-22%20223117.png)

![](https://github.com/0ropo/Admin-I/blob/dns3/Capture%20d'écran%202023-12-22%20223127.png)

2. En ouvrant ma trace Wireshark je remarque que cette fois-ci le problème vient du SOA qui a surement du être mal configuré. En effet le PC client reçoit un retour de la part du résolveur qui dit qu'il y'a une erreur.

![](https://github.com/0ropo/Admin-I/blob/dns3/Capture%20d'écran%202023-12-22%20223830.png)

3. En allant checker le fichier zone formation.lab du SOA je remarque qu'il manque les points au nom de domaine. Sans ce point final le nom de domaine n'est plus considéré comme complet/absolu. Il est normal qu'il soit pas possible d'y retrouver l'adresse IP par le client si le nom de domaine est "pas bon".

![](https://github.com/0ropo/Admin-I/blob/dns3/Capture%20d'écran%202023-12-22%20231938.png)

4. En utilisant nano je modifie la configuration. Je remarque aussi qu'il faut aussi compléter la ligne @ IN MX 10 mail par @ IN MX 10 mail.formation.lab.
![](https://github.com/0ropo/Admin-I/blob/dns3/image_2023-12-22_235451203.png)



5. Il suffit maintenant de relancer le SOA avec named -g, cette fois-ci pas de message d'erreur donc ça présage du bon. 
![](https://github.com/0ropo/Admin-I/blob/dns3/Capture%20d'écran%202023-12-22%20232414.png)

6. Je refais un ping , un dig et encore un nslookup depuis le client. Les réponses qui reviennent sont positives me confirmant bien que le client peut accéder à l'intranet.

![](https://github.com/0ropo/Admin-I/blob/dns3/Capture%20d'écran%202023-12-22%20232551.png)

![](https://github.com/0ropo/Admin-I/blob/dns3/Capture%20d'écran%202023-12-22%20232616.png)

![](https://github.com/0ropo/Admin-I/blob/dns3/Capture%20d'écran%202023-12-22%20232631.png)

## Description du problème
Cette fois-ci le client n'a pas pu accéder à l'intranet à cause d'une mauvaise configuration du SOA. En effet comme le nom de domaine a été mal écrit, il est mal interprété et non reconnaissable. 

## Solution proposée
Personnellement, je pense qu'il suffit de modifier le fichier de zone formation.lab qui se trouve dans le SOA. Il faut y réctifier les noms de domaines pour y mettre le nom absolu. De cette manière, la correspondance de l'adresse IP et du nom de domaine se fera convenablement. Le client pourra de nouveau accéder à l'intranet.
