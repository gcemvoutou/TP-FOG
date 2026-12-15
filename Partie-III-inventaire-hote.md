# III. Inventaire d'un hôte

[← II. Configuration](Partie-II-configuration.md) · [Sommaire](README.md) · [IV. Création d'une image →](Partie-IV-creation-image.md)

**Dans cette partie :**

- [1) Principe](#1-principe)
- [2) Inventaire du client Linux](#2-inventaire-du-client-linux)
- [3) Inventaire du client Windows](#3-inventaire-du-client-windows)
- [Conclusion](#conclusion)

---

## 1) Principe

Un client doit être identifié sur le serveur par son nom et son adresse MAC. Pour cela, le client démarre par le réseau (PXE) et charge un noyau Linux fourni par FOG, déposé sur le serveur TFTP, qui reconnaît son matériel et envoie les informations au serveur. Le client est ensuite vérifié sur le serveur et classé dans un groupe (Windows ou Linux).

---

## 2) Inventaire du client Linux

### Démarrage par le réseau

On éteint la VM cliente `tp1-vm01`. Dans **Options > Ordre de démarrage**, on coche **net0** et on le place en premier : le client démarre ainsi sur le réseau avant son disque.

<p align="center"><img src="captures/077-ordre-net0-linux.png" alt="ordre-net0-linux" width="750"></p>

Au démarrage, le client reçoit une adresse du DHCP de FOG, télécharge `undionly.kkpxe` depuis le serveur TFTP et affiche le menu FOG. Le message **Host is NOT registered!** indique qu'il n'est pas encore connu du serveur. Le menu démarre sur le disque au bout de 3 secondes : on arrête le compte à rebours avec une flèche.

<p align="center"><img src="captures/078-menu-fog-linux.png" alt="menu-fog-linux" width="750"></p>

### Enregistrement et inventaire

On choisit **Perform Full Host Registration and Inventory** et on répond aux questions :

| Question | Réponse |
|---|---|
| Nom de l'hôte (hostname) | `client-linux` |
| Image à associer (Image ID) | vide, l'image est créée dans la partie IV |
| Associer à des groupes | n |
| Clé produit, domaine, utilisateur, tags | vide ou n |

À la question **Would you like to deploy image to this computer now?**, on répond **N**. Le client effectue l'inventaire de son matériel, l'envoie au serveur, puis redémarre sur son disque.

<p align="center"><img src="captures/079-enregistrement-linux.png" alt="enregistrement-linux" width="750"></p>

### Vérification sur le serveur

Dans **Hosts > List All Hosts**, l'hôte `client-linux` apparaît.

<p align="center"><img src="captures/080-liste-hotes.png" alt="liste-hotes" width="750"></p>

Sa fiche indique l'adresse MAC de sa carte réseau (`bc:24:11:d4:14:34`).

<p align="center"><img src="captures/081-adresse-mac.png" alt="adresse-mac" width="750"></p>

L'onglet **Inventory Static** affiche le matériel détecté (fabricant, BIOS, processeur, mémoire, disque).

<p align="center"><img src="captures/082-inventaire.png" alt="inventaire" width="750"></p>

### Classement dans un groupe

Dans **Groups > Create New Group**, on crée le groupe `Linux`.

<p align="center"><img src="captures/083-groupe-linux.png" alt="groupe-linux" width="750"></p>

Dans la fiche de `client-linux`, onglet **Associations**, on associe l'hôte au groupe Linux.

<p align="center"><img src="captures/084-association-groupe-linux.png" alt="association-groupe-linux" width="750"></p>

Le client Linux a démarré par le réseau, s'est enregistré auprès du serveur FOG et a envoyé l'inventaire de son matériel. Il apparaît dans la liste des hôtes avec son adresse MAC et appartient au groupe Linux : il est prêt à recevoir ou à fournir une image.

---

## 3) Inventaire du client Windows

On applique la même procédure au client Windows, classé dans un groupe `Windows`. On éteint la VM `client-windows-fog`, puis on place **net0** en premier dans l'ordre de démarrage.

<p align="center"><img src="captures/085-ordre-net0-windows.png" alt="ordre-net0-windows" width="750"></p>

Au démarrage, le menu FOG affiche **Host is NOT registered!**. On arrête le compte à rebours et on choisit **Perform Full Host Registration and Inventory**.

<p align="center"><img src="captures/086-menu-fog-windows.png" alt="menu-fog-windows" width="750"></p>

On répond aux questions avec le nom d'hôte `client-windows`, puis **N** au déploiement d'une image.

<p align="center"><img src="captures/087-deploiement-non.png" alt="deploiement-non" width="750"></p>

Le client effectue l'inventaire de son matériel (BIOS, carte mère, processeur…) et l'envoie au serveur.

<p align="center"><img src="captures/088-inventaire-windows.png" alt="inventaire-windows" width="750"></p>

On crée le groupe `Windows` et on l'associe à l'hôte. Dans **Hosts > List All Hosts**, les deux clients apparaissent avec leur adresse MAC (`bc:24:11:e3:2d:46` pour Windows) et leur groupe.

<p align="center"><img src="captures/089-liste-hotes-groupes.png" alt="liste-hotes-groupes" width="750"></p>

La colonne **Ping Status** affiche « No such device or address » et « Not pinged » : FOG teste les hôtes par leur nom, qui n'est enregistré dans aucun DNS. Cela n'empêche ni la capture ni le déploiement d'image.

Au redémarrage, Windows affiche l'écran **Récupération**, dû à l'arrêt forcé du système. On clique sur **Redémarrer mon ordinateur**.

<p align="center"><img src="captures/090-ecran-recuperation.png" alt="ecran-recuperation" width="750"></p>

On laisse le menu FOG passer seul sur **Boot from hard disk** (3 secondes), et Windows démarre normalement.

<p align="center"><img src="captures/091-demarrage-windows.png" alt="demarrage-windows" width="750"></p>

---

## Conclusion

Les deux clients ont démarré par le réseau et se sont enregistrés auprès du serveur FOG. Ils apparaissent dans la liste des hôtes avec leur adresse MAC et sont classés dans les groupes Linux et Windows.

---

[← II. Configuration](Partie-II-configuration.md) · [Sommaire](README.md) · [IV. Création d'une image →](Partie-IV-creation-image.md)
