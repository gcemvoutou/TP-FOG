# V. Déploiement de l'image

[← IV. Création d'une image](Partie-IV-creation-image.md) · [Sommaire](README.md) · [VI. Déploiement d'application →](Partie-VI-deploiement-application.md)

**Dans cette partie :**

- [1) Principe](#1-principe)
- [2) Création de la machine vide](#2-création-de-la-machine-vide)
- [3) Enregistrement de la machine vide](#3-enregistrement-de-la-machine-vide)
- [4) Préparation de la tâche sur le serveur](#4-préparation-de-la-tâche-sur-le-serveur)
- [5) Déploiement en unicast](#5-déploiement-en-unicast)
- [6) Déploiement en multicast](#6-déploiement-en-multicast)
- [Conclusion](#conclusion)

---

## 1) Principe

Le déploiement consiste à copier l'image `debian13-master` sur une machine vide, identique au master. En **unicast**, l'image est envoyée à une seule machine. En **multicast**, elle est envoyée en une seule fois à toutes les machines d'un groupe. Dans les deux cas, on prépare la tâche sur le serveur, puis on démarre les clients en PXE.

---

## 2) Création de la machine vide

La machine cible doit être identique au master : même type de BIOS, même carte réseau et un disque au moins aussi grand. On crée la VM `client-linux-2` (ID 112) sans système : aucun média, type Linux, BIOS SeaBIOS, disque SCSI de 8 Go (taille du disque du master), 1 socket et 2 cœurs, 2048 Mo de RAM et carte VirtIO sur vmbr2.

<p align="center"><img src="captures/100-vm-vide.png" alt="vm-vide" width="750"></p>

Dans **Options > Ordre de démarrage**, on place **net0** en premier, pour que la VM démarre par le réseau et détecte les tâches du serveur FOG.

<p align="center"><img src="captures/101-ordre-net0.png" alt="ordre-net0" width="750"></p>

---

## 3) Enregistrement de la machine vide

Le serveur doit connaître la machine pour lui envoyer une tâche. Au démarrage, le disque étant vide, le client reçoit une adresse du DHCP de FOG et affiche le menu de démarrage avec **Host is NOT registered!**.

<p align="center"><img src="captures/102-menu-non-enregistre.png" alt="menu-non-enregistre" width="750"></p>

La VM Fog doit être allumée avant le démarrage d'un client : sans elle, le client ne reçoit pas d'adresse DHCP et iPXE affiche « No configuration methods succeeded ».

Dans le menu, on choisit **Quick Registration and Inventory**. FOG demande l'identifiant d'un compte de l'interface web : on saisit l'utilisateur `fog`, on passe au champ suivant avec **Tab**, on saisit le mot de passe, puis on valide avec **Ctrl+X**.

<p align="center"><img src="captures/103-authentification.png" alt="authentification" width="750"></p>

Le client charge le noyau de FOG, enregistre l'hôte sans poser de questions et lui donne son adresse MAC comme nom. Au redémarrage, le menu affiche **Host is registered as bc2411faf85d!**.

---

## 4) Préparation de la tâche sur le serveur

Dans **Hosts > List All Hosts**, on ouvre l'hôte `bc2411faf85d`.

<p align="center"><img src="captures/104-hote-mac.png" alt="hote-mac" width="750"></p>

Dans l'onglet **General**, on le renomme `client-linux-2`, puis on clique sur **Update**.

<p align="center"><img src="captures/105-renommage.png" alt="renommage" width="750"></p>

Dans le même onglet, on choisit l'image `debian13-master` dans le champ **Host Image**, puis on clique sur **Update**. L'image capturée sur le master est ainsi associée à la machine vide.

<p align="center"><img src="captures/106-image-associee.png" alt="image-associee" width="750"></p>

Dans le groupe **Linux** (**Associations > Hosts**), on ajoute l'hôte `client-linux-2`. La colonne **Associated** confirme que le groupe contient le master et la machine vide, ce qui servira pour le multicast.

<p align="center"><img src="captures/107-groupe-linux.png" alt="groupe-linux" width="750"></p>

---

## 5) Déploiement en unicast

Dans l'onglet **Tasks** de `client-linux-2`, on lance une tâche **Deploy**. La fenêtre **Create new tasking: Deploy** propose les mêmes options que pour la capture : on garde **Schedule Immediately** et on clique sur **Create**. La tâche attend le prochain démarrage PXE du client.

<p align="center"><img src="captures/108-tache-deploy.png" alt="tache-deploy" width="750"></p>

Au démarrage PXE, le client détecte la tâche et Partclone écrit l'image `debian13-master` sur son disque. L'onglet **History Items** de l'hôte montre la tâche **Deploy** passer de **In-Progress** à **Complete** en moins de 30 secondes.

<p align="center"><img src="captures/109-historique-deploy.png" alt="historique-deploy" width="750"></p>

À la fin du déploiement, la VM redémarre sur son disque. Alors que son disque était vide, elle démarre sur Debian 13 avec le nom `tp1-vm01`, identique à celui du master.

<p align="center"><img src="captures/110-demarrage-clone.png" alt="demarrage-clone" width="750"></p>

La machine vide `client-linux-2` a reçu l'image `debian13-master` depuis le serveur FOG et démarre sur le même système que le master, ce qui valide le déploiement en unicast.

---

## 6) Déploiement en multicast

En multicast, le serveur envoie l'image une seule fois sur le réseau, et toutes les machines du groupe la reçoivent en même temps. Cette méthode évite de saturer le réseau quand de nombreux postes doivent être installés.

Dans **Groups > List All Groups**, on ouvre le groupe **Linux**, qui contient `client-linux` et `client-linux-2`.

<p align="center"><img src="captures/111-liste-groupes.png" alt="liste-groupes" width="750"></p>

Dans l'onglet **Tasks** du groupe, on lance une tâche **Multi-Cast** en gardant les options par défaut (**Schedule Immediately**), puis on clique sur **Create**.

<p align="center"><img src="captures/112-tache-multicast.png" alt="tache-multicast" width="750"></p>

On démarre les deux clients du groupe en PXE. Chaque client détecte la tâche et rejoint la session multicast. Le serveur attend que toutes les machines soient connectées, puis envoie l'image simultanément aux deux postes. Partclone restaure l'image sur la partition `/dev/sda1` de chaque client, à partir de `192.168.100.254:/images/`. Il n'y a qu'un seul flux sur le réseau, quel que soit le nombre de postes.

<p align="center"><img src="captures/113-restauration-en-cours.png" alt="restauration-en-cours" width="750"></p>

La restauration se termine en 18 secondes (100 %).

<p align="center"><img src="captures/114-restauration-terminee.png" alt="restauration-terminee" width="750"></p>

À la fin du déploiement, les deux clients redémarrent sur Debian.

<p align="center"><img src="captures/115-redemarrage-client-1.png" alt="redemarrage-client-1" width="750"></p>

<p align="center"><img src="captures/116-redemarrage-client-2.png" alt="redemarrage-client-2" width="750"></p>

Comme ils avaient déjà ce système, la réussite du multicast se vérifie dans l'historique des hôtes. L'historique de `client-linux` montre la tâche **Multi-Cast**, passée de **In-Progress** (08:12:28) à **Complete** (08:13:30) en environ une minute (heures affichées en UTC).

<p align="center"><img src="captures/117-historique-client-linux.png" alt="historique-client-linux" width="750"></p>

L'historique de `client-linux-2` affiche la même tâche, terminée à 08:13:29, contre 08:13:30 pour `client-linux` : les deux machines ont reçu l'image simultanément.

<p align="center"><img src="captures/118-historique-client-linux-2.png" alt="historique-client-linux-2" width="750"></p>

---

## Conclusion

L'image `debian13-master` a été déployée de deux façons. En unicast, elle a été copiée sur une seule machine vide (`client-linux-2`). En multicast, elle a été envoyée en une seule fois aux deux machines du groupe Linux. Dans les deux cas, la tâche est préparée sur le serveur et le déploiement démarre automatiquement au démarrage PXE des clients.

---

[← IV. Création d'une image](Partie-IV-creation-image.md) · [Sommaire](README.md) · [VI. Déploiement d'application →](Partie-VI-deploiement-application.md)
