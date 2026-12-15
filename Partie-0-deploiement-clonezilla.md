# 0. Déploiement et test de Clonezilla

[Sommaire](README.md) · [I. Introduction et installation de FOG →](Partie-I-installation-fog.md)

**Dans cette partie :**

- [1) Les outils de déploiement](#1-les-outils-de-déploiement)
- [2) Téléchargement de l'ISO Clonezilla](#2-téléchargement-de-liso-clonezilla)
- [3) Démarrage de l'ISO sur une VM existante](#3-démarrage-de-liso-sur-une-vm-existante)
- [4) Préparation du disque de stockage de l'image](#4-préparation-du-disque-de-stockage-de-limage)
- [5) Choix du dépôt d'image](#5-choix-du-dépôt-dimage)
- [6) Création de l'image](#6-création-de-limage)
- [7) Vérification de l'image](#7-vérification-de-limage)
- [8) Remise en état de la VM](#8-remise-en-état-de-la-vm)
- [Conclusion](#conclusion)

---

## 1) Les outils de déploiement

L'objectif est de déployer de nouvelles configurations sur les machines d'un réseau. Le principe consiste à préparer une machine de référence, le **master**, à copier son disque dans une image, puis à recopier cette image sur les autres postes.

| Famille | Outils |
|---|---|
| Windows | WDS (Windows Deployment Services), MDT (Microsoft Deployment Toolkit), WAIK (Windows Automated Installation Kit), SCCM (System Center Configuration Manager), AutoPilot (à tester) |
| Linux | FOG (Free Open-source Ghost), Clonezilla / DRBL, Partimage (création d'images et outils de partitionnement) |
| Payants | Acronis, Multidrive (à tester) |

L'outil historiquement le plus connu est Symantec Ghost.

---

## 2) Téléchargement de l'ISO Clonezilla

On prend la branche **stable**, basée sur Debian, au format ISO. Seule l'architecture amd64 (x86-64) est encore proposée. La version utilisée est la **3.3.5-3**.

Deux méthodes permettent d'envoyer l'ISO sur Proxmox :

- depuis Proxmox : dans **Centre de données > pve100 > local > Images ISO**, on clique sur **Télécharger depuis l'URL**, on colle le lien direct du fichier `.iso`, puis on clique sur **URL de requête** et **Télécharger** ;
- depuis le PC : on télécharge l'ISO sur clonezilla.org, puis on l'envoie avec **local > Images ISO > Téléverser**.

L'ISO apparaît ensuite dans la liste des images du stockage `local`.

<p align="center"><img src="captures/001-iso-clonezilla.png" alt="iso-clonezilla" width="750"></p>

---

## 3) Démarrage de l'ISO sur une VM existante

On choisit une VM « en stock » qui possède déjà un système installé (ici une VM Debian 13), puis on l'éteint. Dans **Matériel > Lecteur CD/DVD > Éditer**, on sélectionne l'ISO Clonezilla.

<p align="center"><img src="captures/002-lecteur-cd-iso.png" alt="lecteur-cd-iso" width="750"></p>

Dans **Options > Ordre de démarrage**, on coche le lecteur CD (`ide2`) et on le place en premier.

<p align="center"><img src="captures/003-ordre-demarrage-cd.png" alt="ordre-demarrage-cd" width="750"></p>

On démarre la VM et on ouvre la **Console**. Dans le menu de démarrage, on choisit la première entrée, **Clonezilla live (VGA 800x600)**.

<p align="center"><img src="captures/004-menu-clonezilla.png" alt="menu-clonezilla" width="750"></p>

On choisit la langue `fr_FR`, puis la disposition de clavier **Français (AZERTY)**.

<p align="center"><img src="captures/005-clavier.png" alt="clavier" width="750"></p>

L'écran **Démarrage de Clonezilla** propose de lancer l'assistant ou d'ouvrir une ligne de commande.

<p align="center"><img src="captures/006-demarrage-clonezilla.png" alt="demarrage-clonezilla" width="750"></p>

---

## 4) Préparation du disque de stockage de l'image

Clonezilla ne peut pas enregistrer l'image sur le disque qu'il copie. On ajoute donc à la VM un second disque virtuel de 8 Go (`scsi1`, vu comme `sdb`), puis on le prépare depuis la ligne de commande (**Enter_shell**).

On crée une partition sur `sdb` :

```bash
sudo parted /dev/sdb mklabel gpt mkpart primary ext4 0% 100%
```

<p align="center"><img src="captures/007-parted.png" alt="parted" width="750"></p>

On formate la partition en ext4 :

```bash
sudo mkfs.ext4 /dev/sdb1
```

<p align="center"><img src="captures/008-mkfs.png" alt="mkfs" width="750"></p>

On vérifie le résultat avec `lsblk` : `sdb1` apparaît maintenant sous `sdb`.

```bash
lsblk
```

<p align="center"><img src="captures/009-lsblk.png" alt="lsblk" width="750"></p>

On relance l'assistant Clonezilla, soit avec `sudo ocs-live-general`, soit en redémarrant sur Clonezilla et en choisissant cette fois **Start_Clonezilla**. Le disque reste formaté.

<p align="center"><img src="captures/010-start-clonezilla.png" alt="start-clonezilla" width="750"></p>

---

## 5) Choix du dépôt d'image

On choisit **device-image** (disque ou partition vers image), puis **local_dev** (un périphérique local sert de dépôt). Clonezilla demande de brancher un périphérique USB : on appuie sur Entrée. La liste des disques détectés s'affiche et se rafraîchit toutes les 3 secondes. Quand `sdb` apparaît, on appuie sur **Ctrl+C**.

<p align="center"><img src="captures/011-detection-disques.png" alt="detection-disques" width="750"></p>

On garde les noms de périphériques du noyau Linux (**Use Linux kernel block device name**), pour retrouver les noms vus avec `lsblk`.

<p align="center"><img src="captures/012-noms-peripheriques.png" alt="noms-peripheriques" width="750"></p>

On descend jusqu'à **sdb1 8G ext4 … drive-scsi1** et on valide. La partition `sda1` sélectionnée par défaut est celle du système : il ne faut pas la choisir.

<p align="center"><img src="captures/013-choix-sdb1.png" alt="choix-sdb1" width="750"></p>

Pour la vérification du système de fichiers, on choisit **no-fsck**, puisque le disque vient d'être formaté.

<p align="center"><img src="captures/014-no-fsck.png" alt="no-fsck" width="750"></p>

Dans l'explorateur de répertoires, on reste à la racine `/` et on choisit **Done**. Le dossier `lost+found`, créé par `mkfs.ext4`, n'est pas utilisé.

<p align="center"><img src="captures/015-repertoire-done.png" alt="repertoire-done" width="750"></p>

Un récapitulatif indique que `/dev/sdb1` est monté sur `/home/partimag`. On règle ensuite le fuseau horaire sur **Europe**, puis **Paris**.

<p align="center"><img src="captures/016-fuseau-horaire.png" alt="fuseau-horaire" width="750"></p>

---

## 6) Création de l'image

On choisit le mode **Beginner**, qui accepte les options par défaut.

<p align="center"><img src="captures/017-beginner.png" alt="beginner" width="750"></p>

On choisit **savedisk**, pour enregistrer le disque local entier dans une image.

<p align="center"><img src="captures/018-savedisk.png" alt="savedisk" width="750"></p>

On garde le nom d'image proposé, qui contient la date et l'heure.

<p align="center"><img src="captures/019-nom-image.png" alt="nom-image" width="750"></p>

On coche le disque source **sda** avec la barre Espace.

<p align="center"><img src="captures/020-disque-source.png" alt="disque-source" width="750"></p>

On garde la compression par défaut et on choisit **-sfsck** pour ne pas vérifier le système de fichiers source.

<p align="center"><img src="captures/021-sfsck.png" alt="sfsck" width="750"></p>

On demande la vérification de l'image après la sauvegarde, on choisit **-sgoc** (pas de chiffrement), on refuse la copie des journaux sur une clé USB, puis on choisit **-p choose** comme action de fin.

<p align="center"><img src="captures/022-action-fin.png" alt="action-fin" width="750"></p>

Clonezilla affiche la commande qui va être exécutée et un récapitulatif. On confirme avec **y**.

<p align="center"><img src="captures/023-confirmation.png" alt="confirmation" width="750"></p>

Partclone copie chaque partition (`sda1`, puis `sda5`), puis vérifie l'image.

<p align="center"><img src="captures/024-partclone.png" alt="partclone" width="750"></p>

---

## 7) Vérification de l'image

Dans le menu de fin, on choisit la ligne de commande et on liste le dépôt :

```bash
ls /home/partimag
```

L'image est créée dans le dossier `2026-1201-1434-img`, nommé avec la date et l'heure.

<p align="center"><img src="captures/025-ls-partimag.png" alt="ls-partimag" width="750"></p>

On affiche son contenu :

```bash
ls -lh /home/partimag/2026-1201-1434-img
```

<p align="center"><img src="captures/026-contenu-image.png" alt="contenu-image" width="750"></p>

Le dossier fait 605 Mo, alors que la partition système occupe 7,5 Go : Clonezilla ne copie que les blocs utilisés, puis les compresse en zstd.

| Fichier | Rôle |
|---|---|
| `sda1.ext4-ptcl-img.zst` (604 Mo) | Image de la partition système, créée par Partclone et compressée en zstd |
| `sda-mbr`, `sda-hidden-data-after-mbr` | Secteur de démarrage (MBR) et zone qui le suit, avec le chargeur GRUB |
| `sda-pt.sf`, `sda-pt.parted` | Table de partitions du disque |
| `sda2-ebr` | Partition étendue qui contient le swap |
| `swappt-sda5.info` | Informations du swap : son contenu n'est pas copié, il est recréé à la restauration |
| `disk`, `parts` | Disque (`sda`) et partitions sauvegardées |
| `clonezilla-img`, `Info-*.txt` | Journal de la sauvegarde et informations sur la machine source |

---

## 8) Remise en état de la VM

On éteint la VM avec `sudo poweroff`. Dans Proxmox, on retire l'ISO (**Lecteur CD/DVD > Ne pas utiliser de média**) et on remet `scsi0` en premier dans l'ordre de démarrage. Le second disque (`scsi1`) reste attaché, car il contient l'image.

<p align="center"><img src="captures/027-ordre-demarrage-disque.png" alt="ordre-demarrage-disque" width="750"></p>

Au redémarrage, la VM démarre normalement sur Debian.

<p align="center"><img src="captures/028-redemarrage-debian.png" alt="redemarrage-debian" width="750"></p>

---

## Conclusion

Ce test a permis de démarrer Clonezilla Live 3.3.5-3 depuis une ISO sur une VM Proxmox existante (Debian 13) et de créer une image complète de son disque système (`sda`) avec le mode `savedisk`. Le problème du stockage a été résolu en ajoutant un second disque virtuel (`sdb`), partitionné et formaté en ext4, utilisé comme dépôt d'image. L'image obtenue (605 Mo pour un disque de 8 Go) contient la partition système, le MBR et la table de partitions : elle peut servir de master à redéployer sur d'autres machines. La VM redémarre normalement, ce qui confirme que la sauvegarde n'a pas modifié le disque source.

---

[Sommaire](README.md) · [I. Introduction et installation de FOG →](Partie-I-installation-fog.md)
