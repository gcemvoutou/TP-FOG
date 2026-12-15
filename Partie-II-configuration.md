# II. Configuration

[← I. Introduction et installation de FOG](Partie-I-installation-fog.md) · [Sommaire](README.md) · [III. Inventaire d'un hôte →](Partie-III-inventaire-hote.md)

**Dans cette partie :**

- [1) Rappel de la consigne](#1-rappel-de-la-consigne)
- [2) Démarrage PXE](#2-démarrage-pxe)
- [3) Utilisateur et mot de passe](#3-utilisateur-et-mot-de-passe)
- [Conclusion](#conclusion)

---

## 1) Rappel de la consigne

La configuration porte sur trois points :

- le compte utilisateur et son mot de passe ;
- le démarrage PXE (Preboot Execution Environment), qui a besoin du serveur DHCP de FOG et d'un serveur TFTP hébergeant le fichier de démarrage ;
- les fichiers PXE déclarés dans `dhcpd.conf`, à récupérer sur `http://boot.ipxe.org` et à placer dans `/srv/tftp`.

La consigne a été écrite pour une ancienne version de FOG. La version 1.6 utilise Kea pour le DHCP (`kea-dhcp4.conf` et non `dhcpd.conf`). On vérifie donc la configuration mise en place par l'installateur.

---

## 2) Démarrage PXE

Le démarrage PXE permet à un client de démarrer par le réseau, sans disque ni clé. Au démarrage, le client demande une adresse au serveur DHCP, qui lui indique aussi l'adresse du serveur TFTP et le nom du fichier de démarrage à télécharger.

### Paramètres PXE du DHCP

En SSH sur la VM Fog, on affiche les paramètres PXE déclarés dans le DHCP :

```bash
grep -E "boot-file-name|next-server" /etc/kea/kea-dhcp4.conf
```

<p align="center"><img src="captures/069-kea-pxe.png" alt="kea-pxe" width="750"></p>

- **next-server** (`192.168.100.254`) : le serveur TFTP auquel les clients demandent le fichier de démarrage, c'est-à-dire la VM Fog elle-même.
- **boot-file-name** : le fichier envoyé dépend du type de client. Les clients du TP étant en SeaBIOS, ils reçoivent `undionly.kkpxe`, une variante d'iPXE qui garde le pilote réseau du BIOS chargé. Les autres lignes (`snponly.efi`, `secureboot/…`) servent aux clients UEFI.

### Serveur TFTP

On vérifie que le serveur TFTP fonctionne :

```bash
sudo systemctl status tftpd-hpa --no-pager
```

<p align="center"><img src="captures/070-service-tftp.png" alt="service-tftp" width="750"></p>

La ligne `Active:` affiche `active (running)`, et la dernière ligne montre que le service écoute sur le port 69 et sert le dossier `/tftpboot`.

On affiche sa configuration :

```bash
cat /etc/default/tftpd-hpa
```

<p align="center"><img src="captures/071-config-tftp.png" alt="config-tftp" width="750"></p>

FOG a modifié ce fichier pendant l'installation (« FOG Modified version ») : le dossier utilisé est `/tftpboot` (et non `/srv/tftp`), sur le port 69. L'option `-s` fait de ce dossier la racine du serveur TFTP.

### Fichiers de démarrage

On liste le contenu du dossier :

```bash
ls -l /tftpboot
```

<p align="center"><img src="captures/072-fichiers-tftpboot.png" alt="fichiers-tftpboot" width="750"></p>

Les fichiers iPXE pour BIOS (`undionly.kkpxe`, `undionly.kpxe`) et pour UEFI (`ipxe.efi`, `snponly.efi`, dossiers `i386-efi`, `arm64-efi`, `secureboot`) sont déjà présents, ainsi que le script `default.ipxe`, qui affiche le menu FOG. Il n'y a donc rien à télécharger : les remplacer par ceux de boot.ipxe.org supprimerait ce script, et les clients n'atteindraient plus le menu FOG. L'étape de la consigne concerne les anciennes versions de FOG, où ces fichiers étaient ajoutés à la main.

---

## 3) Utilisateur et mot de passe

Le compte `fog` de l'interface web utilise un mot de passe par défaut connu de tous. On le remplace par un mot de passe personnel.

Dans le menu ☰, on ouvre **Users > List All Users**. La liste affiche un seul utilisateur, **fog - (1)**, où `(1)` est son identifiant dans la base de données. Sa fiche s'ouvre sur l'onglet **General** : nom d'utilisateur, nom d'affichage facultatif (**Friendly Name**) et option **API Only Account**, qui réserve le compte aux échanges par API. On laisse cette option décochée, car le compte doit pouvoir se connecter à l'interface.

<p align="center"><img src="captures/073-fiche-utilisateur.png" alt="fiche-utilisateur" width="750"></p>

L'onglet **Password** affiche deux champs : **User Password** et **User Password (confirm)**.

<p align="center"><img src="captures/074-onglet-password.png" alt="onglet-password" width="750"></p>

On saisit le nouveau mot de passe dans les deux champs, puis on clique sur **Update**.

<p align="center"><img src="captures/075-user-updated.png" alt="user-updated" width="750"></p>

On se déconnecte, puis on se reconnecte avec l'utilisateur `fog` et le nouveau mot de passe : le tableau de bord s'affiche, la modification est prise en compte.

<p align="center"><img src="captures/076-reconnexion.png" alt="reconnexion" width="750"></p>

---

## Conclusion

Le démarrage PXE est opérationnel : le DHCP Kea indique aux clients le serveur TFTP (`192.168.100.254`) et le fichier de démarrage adapté à leur firmware, et le serveur TFTP sert les fichiers iPXE installés par FOG dans `/tftpboot`. Le mot de passe par défaut du compte `fog` a été remplacé.

---

[← I. Introduction et installation de FOG](Partie-I-installation-fog.md) · [Sommaire](README.md) · [III. Inventaire d'un hôte →](Partie-III-inventaire-hote.md)
