# I. Introduction et installation de FOG

[← 0. Déploiement et test de Clonezilla](Partie-0-deploiement-clonezilla.md) · [Sommaire](README.md) · [II. Configuration →](Partie-II-configuration.md)

**Dans cette partie :**

- [1) Présentation de FOG](#1-présentation-de-fog)
- [2) Architecture réseau](#2-architecture-réseau)
- [3) Création du réseau privé et du NAT](#3-création-du-réseau-privé-et-du-nat)
- [4) Création de la VM Ubuntu Fog](#4-création-de-la-vm-ubuntu-fog)
- [5) Installation d'Ubuntu Server](#5-installation-dubuntu-server)
- [6) Connexion SSH et correction du DNS](#6-connexion-ssh-et-correction-du-dns)
- [7) Installation de FOG](#7-installation-de-fog)
- [8) Connexion à l'interface web](#8-connexion-à-linterface-web)
- [9) Clients en DHCP](#9-clients-en-dhcp)
- [Conclusion](#conclusion)

---

## 1) Présentation de FOG

FOG (Free Open-source Ghost) sert à cloner et déployer des systèmes Windows et Linux sur des postes. Il permet de :

- capturer le disque d'un master et le déployer d'un poste à un autre ;
- démarrer les postes par le réseau grâce au boot PXE ;
- utiliser le Wake-on-LAN et déployer en unicast ou en multicast.

L'installation se fait sur un Ubuntu LTS vierge : on télécharge la dernière version de FOG (archive tgz), on la décompresse et on lance le script d'installation.

---

## 2) Architecture réseau

Sous Proxmox, la VM Ubuntu Fog possède deux cartes réseau :

- **ens18** sur **vmbr0**, le réseau de la salle 407 (`192.168.0.0/24`, passerelle `192.168.0.254`), pour l'accès à Internet et les mises à jour ;
- **ens19** sur un bridge interne, le réseau privé (`192.168.100.0/24`), sur lequel FOG distribue les adresses IP aux clients Linux et Windows en DHCP.

<p align="center"><img src="captures/029-architecture-reseau.png" alt="architecture-reseau" width="750"></p>

| Élément | Adresse |
|---|---|
| pve100 (vmbr0) | 192.168.0.102 |
| Ubuntu Fog, ens18 (vmbr0) | 192.168.0.101 |
| Ubuntu Fog, ens19 (vmbr2) | 192.168.100.254 |
| Réseau privé (vmbr2) | 192.168.100.0/24 |
| Clients Linux et Windows | DHCP |

---

## 3) Création du réseau privé et du NAT

### Bridge vmbr2

vmbr0 existe déjà par défaut. Le bridge vmbr1 étant déjà utilisé par un autre TP, on crée un bridge **vmbr2** pour le réseau privé de FOG : il joue le rôle du vmbr1 du schéma.

Dans **Centre de données > pve100 > Système > Réseau**, on clique sur **Créer > Linux Bridge**. On renseigne le nom `vmbr2`, on laisse les champs **IPv4/CIDR** et **Ports du bridge** vides (réseau isolé, sans carte physique), on coche **Démarrage automatique** et on ajoute le commentaire `Réseau privé FOG`.

<p align="center"><img src="captures/030-creation-vmbr2.png" alt="creation-vmbr2" width="750"></p>

On clique sur **Créer**, puis sur **Appliquer la configuration**. Sans cette dernière étape, le bridge n'est pas activé et les VM refusent de démarrer avec l'erreur `bridge 'vmbr2' does not exist`.

### Règle NAT

Dans **pve100 > Shell**, on ajoute une règle NAT qui masque le trafic du réseau privé derrière vmbr0 :

```bash
iptables -t nat -A POSTROUTING -s 192.168.100.0/24 -o vmbr0 -j MASQUERADE
```

On vérifie la règle :

```bash
iptables -t nat -L POSTROUTING -n -v
```

<p align="center"><img src="captures/031-regle-nat.png" alt="regle-nat" width="750"></p>

La règle `MASQUERADE` est en place pour le trafic venant de `192.168.100.0/24` et sortant par vmbr0. Les compteurs sont à 0, car aucune machine n'est encore sur le réseau privé. Cette règle est perdue si pve100 redémarre : il faut alors la retaper.

---

## 4) Création de la VM Ubuntu Fog

On utilise Ubuntu Server **24.04 LTS** plutôt que la 26.04, car l'installateur de FOG n'est pas toujours compatible avec les versions d'Ubuntu les plus récentes. On téléverse l'ISO `ubuntu-24.04.5-live-server-amd64.iso` dans **local > Images ISO**.

<p align="center"><img src="captures/032-iso-ubuntu.png" alt="iso-ubuntu" width="750"></p>

On crée la VM `srv-ubuntu` (ID 105) : BIOS SeaBIOS, 1 socket et 2 cœurs, 2048 Mo de RAM, disque de 32 Go et carte réseau VirtIO sur **vmbr0**.

<p align="center"><img src="captures/033-config-vm-ubuntu.png" alt="config-vm-ubuntu" width="750"></p>

On ajoute la deuxième carte dans **Matériel > Ajouter > Périphérique réseau** : bridge **vmbr2**, modèle **VirtIO**.

<p align="center"><img src="captures/034-carte-vmbr2.png" alt="carte-vmbr2" width="750"></p>

---

## 5) Installation d'Ubuntu Server

L'installation permet de fixer directement les adresses des deux cartes. La carte côté salle reçoit une passerelle pour accéder à Internet. La carte côté réseau privé n'en a pas besoin, car la VM Fog est elle-même la passerelle (`.254`) des clients.

On choisit **Try or Install Ubuntu Server**, la langue **Français**, le clavier **French**, puis le type d'installation **Ubuntu Server**.

### Configuration réseau

L'installateur détecte deux interfaces. ens18 (MAC `bc:24:11:6e:4e:0c`, sur vmbr0) reçoit d'abord une adresse du DHCP de la salle (`192.168.0.218`). L'autoconfiguration d'ens19 (MAC `bc:24:11:2a:a7:e3`, sur vmbr2) échoue, car aucun serveur DHCP n'existe encore sur le réseau privé : ce sera le rôle de FOG.

<p align="center"><img src="captures/035-interfaces-detectees.png" alt="interfaces-detectees" width="750"></p>

Les adresses MAC affichées dans Proxmox permettent d'identifier les cartes : net0 sur vmbr0 et net1 sur vmbr2.

<p align="center"><img src="captures/036-mac-net0.png" alt="mac-net0" width="750"></p>

<p align="center"><img src="captures/037-mac-net1.png" alt="mac-net1" width="750"></p>

On passe chaque carte en adressage manuel (**Edit IPv4 > Manuel**) :

| Paramètre | ens18 (net0 / vmbr0) | ens19 (net1 / vmbr2) |
|---|---|---|
| Sous-réseau | 192.168.0.0/24 | 192.168.100.0/24 |
| Adresse | 192.168.0.101 | 192.168.100.254 |
| Passerelle | 192.168.0.254 | (vide) |
| Serveurs DNS | 192.168.0.254 | (vide) |

<p align="center"><img src="captures/038-ipv4-ens18.png" alt="ipv4-ens18" width="750"></p>

<p align="center"><img src="captures/039-ipv4-ens19.png" alt="ipv4-ens19" width="750"></p>

Les deux interfaces sont maintenant en adressage statique, avec les valeurs du schéma.

<p align="center"><img src="captures/040-interfaces-statiques.png" alt="interfaces-statiques" width="750"></p>

### Proxy, miroir et stockage

On laisse le proxy vide.

<p align="center"><img src="captures/041-proxy.png" alt="proxy" width="750"></p>

Le test du miroir d'archive Ubuntu ne se termine pas. On choisit **Continuer** : l'installation de base se fait depuis l'ISO, et l'accès à Internet est vérifié après l'installation.

<p align="center"><img src="captures/042-miroir.png" alt="miroir" width="750"></p>

Pour le stockage, on garde **Utiliser un disque entier** (32 Go), avec LVM.

<p align="center"><img src="captures/043-disque-entier.png" alt="disque-entier" width="750"></p>

Par défaut, le volume logique `ubuntu-lv` (monté sur `/`) n'utilise que 15 Go sur 30 Go. On lui attribue toute la taille disponible, car FOG stocke les images dans `/images`. On valide avec **Terminé**, puis **Continuer**.

<p align="center"><img src="captures/044-resume-stockage.png" alt="resume-stockage" width="750"></p>

### Profil, SSH et fin de l'installation

On renseigne le profil : nom `fog`, nom du serveur `srv-ubuntu`, utilisateur `fog` et un mot de passe.

<p align="center"><img src="captures/045-profil.png" alt="profil" width="750"></p>

On passe l'écran Ubuntu Pro (**Skip for now**), puis on coche **Installer le serveur OpenSSH**, qui permet d'administrer le serveur à distance.

<p align="center"><img src="captures/046-openssh.png" alt="openssh" width="750"></p>

On ne coche aucun snap.

<p align="center"><img src="captures/047-snaps.png" alt="snaps" width="750"></p>

À la fin de l'installation, on choisit **Redémarrer maintenant**.

---

## 6) Connexion SSH et correction du DNS

On se connecte à la VM depuis PowerShell sur le PC, ce qui permet de copier-coller les commandes :

```bash
ssh fog@192.168.0.101
```

Pendant l'installation, la VM n'arrivait pas à joindre les serveurs Ubuntu (« Temporary failure resolving ») : le DNS `192.168.0.254` ne répond pas dans la salle. La commande `cat /etc/resolv.conf` sur pve100 montre que le DNS utilisé est `8.8.8.8`.

On affiche la configuration réseau de la VM :

```bash
sudo cat /etc/netplan/50-cloud-init.yaml
```

<p align="center"><img src="captures/048-netplan-avant.png" alt="netplan-avant" width="750"></p>

Le fichier montre ens18 en `192.168.0.101/24` avec la passerelle `192.168.0.254`, et ens19 en `192.168.100.254/24` sans passerelle. On remplace le DNS par `8.8.8.8` dans le bloc `nameservers`, sans toucher à la passerelle :

```bash
sudo sed -i '/nameservers:/,/search:/ s/192.168.0.254/8.8.8.8/' /etc/netplan/50-cloud-init.yaml
```

On vérifie le fichier : seule la ligne sous `nameservers` a changé.

```bash
sudo cat /etc/netplan/50-cloud-init.yaml
```

<p align="center"><img src="captures/049-netplan-apres.png" alt="netplan-apres" width="750"></p>

On applique la configuration, puis on teste la connectivité et la résolution DNS :

```bash
sudo netplan apply
ping -c 3 8.8.8.8
ping -c 3 google.com
```

<p align="center"><img src="captures/050-tests-ping.png" alt="tests-ping" width="750"></p>

Les deux commandes reçoivent des réponses sans perte de paquets : l'accès à Internet et la résolution DNS fonctionnent.

---

## 7) Installation de FOG

### Préparation du serveur

On met à jour le système avant d'installer FOG :

```bash
sudo apt update && sudo apt upgrade -y
```

<p align="center"><img src="captures/051-mise-a-jour.png" alt="mise-a-jour" width="750"></p>

À la fin, le message `Pending kernel upgrade` indique que le noyau 6.8.0-151 est installé, alors que le système tourne encore sur le 6.8.0-139. On redémarre la VM avec `sudo reboot`.

### Téléchargement de FOG

La consigne demande de télécharger la dernière version de FOG au format tgz. La page officielle fogproject.org indique la version **1.6.0-RC-20**.

```bash
cd ~
wget https://github.com/FOGProject/fogproject/archive/refs/tags/1.6.0-RC-20.tar.gz
ls -lh
```

<p align="center"><img src="captures/052-archive-fog.png" alt="archive-fog" width="750"></p>

On décompresse l'archive et on se place dans le dossier de l'installateur :

```bash
tar -xzf 1.6.0-RC-20.tar.gz
cd fogproject-1.6.0-RC-20/bin
ls
```

<p align="center"><img src="captures/053-dossier-bin.png" alt="dossier-bin" width="750"></p>

Le dossier `bin` contient le script `installfog.sh`, qui lance l'installation.

### Installation

On lance l'installateur avec les droits administrateur :

```bash
sudo ./installfog.sh
```

<p align="center"><img src="captures/054-installateur-fog.png" alt="installateur-fog" width="750"></p>

L'installateur pose une série de questions, dont la plupart portent sur la carte réseau à utiliser :

| Question | Réponse | Explication |
|---|---|---|
| Famille de Linux | 2 (Debian Based Linux) | Ubuntu est basé sur Debian |
| Type d'installation | N (Normal) | Serveur FOG principal, sans nœud de stockage |
| Changer l'interface réseau par défaut (ens18) | y, puis `ens19` | FOG travaille côté réseau privé (vmbr2) |
| Utiliser le serveur FOG pour le DHCP | y | FOG distribue les adresses IP aux clients |
| Adresse de routeur pour le DHCP | y, puis `192.168.100.254` | Remplace `192.168.0.254` : la VM Fog sert de passerelle aux clients |
| Le DHCP gère le DNS | y, puis `8.8.8.8` | Remplace `127.0.0.53`, résolveur local inutilisable par les clients |
| Paquets de langues supplémentaires | n | Inutile pour le TP |
| Changer le nom d'hôte (`srv-ubuntu`) | N | Le nom est conservé |
| Restreindre ou étendre les adresses autorisées | N | La valeur par défaut couvre les plages privées |
| Envoyer des informations à FOG Project | n | Non nécessaire |
| Mode HTTPS et netboot | 1 (standard) | Interface web en HTTPS, démarrage réseau en HTTP |
| Confirmation du récapitulatif | Y | Lance l'installation |
| Noms d'hôte supplémentaires pour le certificat | vide (Entrée) | Aucun nom supplémentaire |
| Domaine interne | vide (Entrée) | Aucun domaine utilisé |
| Installer le schéma de la base de données | Y | Crée les tables nécessaires à FOG |

À la fin, l'installateur liste les fichiers de configuration modifiés et leurs sauvegardes (`kea-dhcp4.conf`, `tftpd-hpa`, `vsftpd.conf`, `exports`). Le DHCP de FOG repose sur **Kea**.

On vérifie que le service DHCP fonctionne :

```bash
sudo systemctl status kea-dhcp4-server --no-pager
```

<p align="center"><img src="captures/055-service-kea.png" alt="service-kea" width="750"></p>

La ligne `Active:` affiche `active (running)`, et les journaux indiquent que le service écoute sur ens19 pour le réseau `192.168.100.0/24`.

---

## 8) Connexion à l'interface web

Depuis le PC, on ouvre l'interface web par l'adresse de la VM côté salle, car le réseau privé n'est pas joignable directement :

```text
https://192.168.0.101/fog/management
```

Le certificat est émis par l'autorité propre à FOG : le navigateur affiche un avertissement, que l'on passe avec **Avancé > Continuer vers le site**.

<p align="center"><img src="captures/056-page-connexion.png" alt="page-connexion" width="750"></p>

On se connecte avec les identifiants par défaut d'une installation neuve (utilisateur `fog`, mot de passe `password`), modifiés dans la partie II. Le tableau de bord confirme que le serveur web répond sur `192.168.0.101`, que le groupe de stockage `default` est actif et que le nœud `DefaultMember` (version 1.6.0-RC-20) dispose d'environ 21 Go libres pour les images.

<p align="center"><img src="captures/057-tableau-de-bord.png" alt="tableau-de-bord" width="750"></p>

---

## 9) Clients en DHCP

### Client Linux

On réutilise une VM Debian existante (`tp1-vm01`, VM 100) comme client Linux. On l'éteint, puis on passe sa carte réseau sur **vmbr2** (**Matériel > Carte réseau (net0) > Éditer**).

<p align="center"><img src="captures/058-client-linux-vmbr2.png" alt="client-linux-vmbr2" width="750"></p>

Le BIOS est bien en **SeaBIOS** (non EFI).

<p align="center"><img src="captures/059-client-linux-seabios.png" alt="client-linux-seabios" width="750"></p>

Au démarrage, la commande `ip a` montre que l'interface ens18 reçoit l'adresse `192.168.100.11/24`, attribuée par le DHCP de FOG.

```bash
ip a
```

<p align="center"><img src="captures/060-client-linux-ip.png" alt="client-linux-ip" width="750"></p>

Le réseau privé n'étant pas joignable depuis le PC, on se connecte au client en SSH en passant par la VM Fog (option `-J`, rebond) :

```bash
ssh -J fog@192.168.0.101 tp1-vm01@192.168.100.11
```

<p align="center"><img src="captures/061-ssh-rebond.png" alt="ssh-rebond" width="750"></p>

Le mot de passe de `fog` est demandé d'abord, puis celui de `tp1-vm01`. La connexion directe en `root` étant refusée par défaut sur Debian, on passe ensuite en root avec `su -` et on affiche la configuration réseau :

```bash
cat /etc/network/interfaces
```

<p align="center"><img src="captures/062-interfaces-dhcp.png" alt="interfaces-dhcp" width="750"></p>

La ligne `iface ens18 inet dhcp` confirme que la carte est en DHCP : le client Linux reçoit son adresse du serveur FOG.

### Client Windows

Le client Windows sert à tester FOG sur un deuxième système. On crée la VM `client-windows-fog` (ID 111) avec l'ISO `SERVER_EVAL_x64FRE_fr-fr.iso`, type **Microsoft Windows**. On passe le BIOS en **SeaBIOS** (non EFI) et on décoche le TPM. La VM reçoit 1 socket et 2 cœurs, 4096 Mo de RAM, un disque SATA de 40 Go et une carte **Intel E1000** sur vmbr2, reconnue par Windows sans pilote supplémentaire.

<p align="center"><img src="captures/063-config-vm-windows.png" alt="config-vm-windows" width="750"></p>

Au démarrage, on appuie sur une touche pour démarrer sur le DVD, on choisit la langue et le clavier Français, puis **Installer maintenant**. On sélectionne **Windows Server 2022 Standard Evaluation (Expérience de bureau)**.

<p align="center"><img src="captures/064-edition-windows.png" alt="edition-windows" width="750"></p>

On accepte la licence, on choisit l'installation **Personnalisée** et on sélectionne le disque de 40 Go non alloué.

<p align="center"><img src="captures/065-disque-windows.png" alt="disque-windows" width="750"></p>

À la fin de l'installation, on définit le mot de passe du compte **Administrateur**, qui doit respecter la complexité Windows (8 caractères minimum, avec majuscule, minuscule et chiffre).

<p align="center"><img src="captures/066-mot-de-passe-admin.png" alt="mot-de-passe-admin" width="750"></p>

Au premier accès au réseau, Windows demande s'il doit être détectable. On répond **Oui** pour placer le réseau en profil privé, adapté à un réseau de TP isolé. Ce message montre aussi que la carte a détecté un réseau.

<p align="center"><img src="captures/067-profil-reseau.png" alt="profil-reseau" width="750"></p>

On se connecte en Administrateur et on lance `ipconfig` dans une invite de commandes :

```bat
ipconfig
```

<p align="center"><img src="captures/068-ipconfig-windows.png" alt="ipconfig-windows" width="750"></p>

La carte est en DHCP et reçoit l'adresse `192.168.100.10/24`. Le serveur DHCP et la passerelle sont `192.168.100.254` (la VM Fog), et le DNS est `8.8.8.8`, comme configuré pendant l'installation de FOG.

---

## Conclusion

Le serveur FOG est installé sur une VM Ubuntu Server 24.04 qui relie deux réseaux : ens18 en `192.168.0.101` sur vmbr0 (réseau de la salle) et ens19 en `192.168.100.254` sur vmbr2 (réseau privé). Son service DHCP attribue automatiquement les adresses aux clients du réseau privé : `192.168.100.11` pour le client Linux et `192.168.100.10` pour le client Windows.

---

[← 0. Déploiement et test de Clonezilla](Partie-0-deploiement-clonezilla.md) · [Sommaire](README.md) · [II. Configuration →](Partie-II-configuration.md)
