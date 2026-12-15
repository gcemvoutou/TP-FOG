# TP FOG – Déploiement de systèmes et d'applications

![Proxmox VE](https://img.shields.io/badge/Proxmox%20VE-pve100-E57000?logo=proxmox&logoColor=white)
![Ubuntu Server](https://img.shields.io/badge/Ubuntu%20Server-24.04.5%20LTS-E95420?logo=ubuntu&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D6?logo=windows&logoColor=white)
![FOG Project](https://img.shields.io/badge/FOG%20Project-1.6.0--RC--20-1F6FB2)
![FOG Agent](https://img.shields.io/badge/FOG%20Agent-0.1.48-1F6FB2)
![Clonezilla](https://img.shields.io/badge/Clonezilla-3.3.5--3-F7941D)
![Kea DHCP](https://img.shields.io/badge/Kea%20DHCP-FOG-4B8BBE)
![7-Zip](https://img.shields.io/badge/7--Zip-26.06-000000)

## Présentation du projet

Ce TP de BTS SIO option SISR porte sur le déploiement de systèmes et d'applications sur un parc de machines. Il commence par un test de Clonezilla, qui crée l'image d'un disque à partir d'une ISO, puis met en place un serveur **FOG** (Free Open-source Ghost) sur une VM Ubuntu Server hébergée par Proxmox.

Le serveur FOG relie le réseau de la salle à un réseau privé, sur lequel il distribue les adresses IP (DHCP Kea) et démarre les clients par le réseau (PXE). Il inventorie les clients Linux et Windows, capture l'image d'un master Debian, la déploie en unicast et en multicast, puis installe une application Windows à distance grâce à un snapin et au FOG Agent.

## Objectifs

- Comparer les principales solutions de déploiement et tester Clonezilla.
- Installer FOG sur Ubuntu Server avec deux cartes réseau et un réseau privé sous Proxmox.
- Configurer le démarrage PXE (DHCP Kea et TFTP) et sécuriser le compte de l'interface web.
- Enregistrer et inventorier des clients Linux et Windows, puis les classer en groupes.
- Capturer l'image d'un master et la déployer en unicast et en multicast.
- Déployer une application Windows avec un snapin et le FOG Agent.

## Environnement

| Élément | Valeur |
|---|---|
| Hyperviseur | Proxmox VE, nœud `pve100` (192.168.0.102) |
| Réseau de la salle | vmbr0 – 192.168.0.0/24, passerelle 192.168.0.254 |
| Réseau privé FOG | vmbr2 – 192.168.100.0/24 |
| Serveur FOG | VM 105 `srv-ubuntu`, Ubuntu Server 24.04.5 LTS, 192.168.0.101 / 192.168.100.254 |
| Client Linux (master) | VM 100 `client-linux`, Debian 13 |
| Machine vide | VM 112 `client-linux-2` |
| Client Windows | VM 111 `client-windows`, Windows Server 2022 |
| Logiciels | FOG 1.6.0-RC-20, Kea DHCP, tftpd-hpa, FOG Agent 0.1.48, Clonezilla Live 3.3.5-3, 7-Zip 26.06 |

## Sommaire

| Partie | Contenu |
|---|---|
| [0. Déploiement et test de Clonezilla](Partie-0-deploiement-clonezilla.md) | Outils de déploiement, création d'une image de disque avec Clonezilla |
| [I. Introduction et installation de FOG](Partie-I-installation-fog.md) | Réseau privé et NAT, VM Ubuntu Fog, installation de FOG, clients en DHCP |
| [II. Configuration](Partie-II-configuration.md) | Démarrage PXE (DHCP Kea, TFTP), mot de passe de l'interface web |
| [III. Inventaire d'un hôte](Partie-III-inventaire-hote.md) | Enregistrement, inventaire et groupes des clients Linux et Windows |
| [IV. Création d'une image](Partie-IV-creation-image.md) | Création de l'image, capture du master avec Partclone |
| [V. Déploiement de l'image](Partie-V-deploiement-image.md) | Machine vide, déploiement unicast et multicast |
| [VI. Déploiement d'application](Partie-VI-deploiement-application.md) | FOG Agent, snapin 7-Zip et tâche Single Snapin |

## Organisation du dépôt

```text
TP-FOG/
├── README.md
├── Partie-0-deploiement-clonezilla.md
├── Partie-I-installation-fog.md
├── Partie-II-configuration.md
├── Partie-III-inventaire-hote.md
├── Partie-IV-creation-image.md
├── Partie-V-deploiement-image.md
├── Partie-VI-deploiement-application.md
└── captures/
```
