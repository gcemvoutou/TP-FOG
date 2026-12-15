# IV. Création d'une image

[← III. Inventaire d'un hôte](Partie-III-inventaire-hote.md) · [Sommaire](README.md) · [V. Déploiement de l'image →](Partie-V-deploiement-image.md)

**Dans cette partie :**

- [1) Machine master](#1-machine-master)
- [2) Création de l'image sur le serveur](#2-création-de-limage-sur-le-serveur)
- [3) Association de l'image au master](#3-association-de-limage-au-master)
- [4) Capture du master](#4-capture-du-master)
- [5) Vérification de l'image](#5-vérification-de-limage)
- [Conclusion](#conclusion)

---

## 1) Machine master

Une image est la copie du disque d'une machine de référence, le master. FOG la stocke sur le serveur pour la redéployer ensuite sur d'autres postes. On utilise le client Linux (`client-linux`, Debian 13) comme master : il est installé, configuré et déjà inventorié sur le serveur. Dans Proxmox, il s'agit de la VM 100 (`TP1-VM01`).

---

## 2) Création de l'image sur le serveur

Dans l'interface web, on ouvre **Images > Create New Image**.

<p align="center"><img src="captures/092-menu-images.png" alt="menu-images" width="750"></p>

On renseigne les champs :

| Champ | Valeur |
|---|---|
| Image Name | `debian13-master` |
| Storage Group | default |
| Operating System | Linux |
| Image Type | Single Disk - Resizable |
| Partition | Everything |

<p align="center"><img src="captures/093-creation-image.png" alt="creation-image" width="750"></p>

Le type **Resizable** réduit les partitions pendant la capture, ce qui permet de déployer l'image sur un disque de taille différente. On enregistre l'image.

---

## 3) Association de l'image au master

Dans la fiche de `client-linux`, onglet **General**, on choisit `debian13-master` dans le champ **Host Image**, puis on enregistre.

<p align="center"><img src="captures/094-association-image.png" alt="association-image" width="750"></p>

---

## 4) Capture du master

Dans l'onglet **Tasks** de l'hôte, on lance une tâche **Capture**.

<p align="center"><img src="captures/095-tache-capture.png" alt="tache-capture" width="750"></p>

On garde les options par défaut et on clique sur **Create** :

- **Schedule Immediately** : la tâche s'exécute au prochain démarrage du client ;
- **Wake Up** : FOG envoie un paquet Wake-on-LAN pour allumer le client (sans effet sur une VM) ;
- les autres cases restent décochées.

<p align="center"><img src="captures/096-options-capture.png" alt="options-capture" width="750"></p>

On démarre la VM `client-linux`, avec net0 toujours en premier dans l'ordre de démarrage. Au démarrage PXE, le client détecte la tâche en attente et lance la capture avec Partclone. Partclone copie la partition `/dev/sda1` (ext4) vers le serveur, dans `192.168.100.254:/images/dev/`, sous le nom `debian13-master`. La partition a été réduite à 2,3 Go avant la copie (type Resizable), et seuls les 1,5 Go réellement utilisés sont copiés.

<p align="center"><img src="captures/097-capture-partclone.png" alt="capture-partclone" width="750"></p>

---

## 5) Vérification de l'image

L'image `debian13-master` apparaît dans **Images > List All Images**, avec l'architecture `x86_64` et la date de capture (2026-12-03). Elle est activée (**Enabled**) et prête à être déployée.

<p align="center"><img src="captures/098-liste-images.png" alt="liste-images" width="750"></p>

En SSH sur la VM Fog, on vérifie que les fichiers sont stockés sur le serveur :

```bash
sudo ls -lh /images/debian13-master
```

<p align="center"><img src="captures/099-fichiers-image.png" alt="fichiers-image" width="750"></p>

Le dossier fait 592 Mo. Il contient l'image de la partition système (`d1p1.img`, 591 Mo, compressée), le secteur de démarrage (`d1.mbr`), la table de partitions d'origine et la table réduite (`d1.partitions`, `d1.minimum.partitions`), les informations sur la partition étendue et le swap (`d1p2.ebr`, `d1p5.ebr`, `d1.original.swapuuids`) et le type des systèmes de fichiers (`d1.original.fstypes`). Le préfixe `d1` désigne le premier disque. Comme avec Clonezilla, l'image fait environ 600 Mo pour un disque de 8 Go, car seuls les blocs utilisés sont copiés, puis compressés.

---

## Conclusion

Le client Linux a servi de master : une image `debian13-master` a été créée sur le serveur et associée à l'hôte, puis la tâche de capture a copié son disque avec Partclone vers le dossier `/images` du serveur FOG. Cette image peut maintenant être déployée sur d'autres postes.

---

[← III. Inventaire d'un hôte](Partie-III-inventaire-hote.md) · [Sommaire](README.md) · [V. Déploiement de l'image →](Partie-V-deploiement-image.md)
