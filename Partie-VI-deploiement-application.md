# VI. Déploiement d'application

[← V. Déploiement de l'image](Partie-V-deploiement-image.md) · [Sommaire](README.md)

**Dans cette partie :**

- [1) Principe des snapins](#1-principe-des-snapins)
- [2) Installation du client FOG](#2-installation-du-client-fog)
- [3) Création du snapin](#3-création-du-snapin)
- [4) Affectation du snapin](#4-affectation-du-snapin)
- [5) Lancement de la tâche](#5-lancement-de-la-tâche)
- [Conclusion](#conclusion)

---

## 1) Principe des snapins

Un snapin est un programme Windows (`.exe` ou `.msi`) envoyé sur le serveur FOG, puis associé à des hôtes. L'agent FOG installé sur le poste détecte les snapins qui lui sont destinés, les télécharge et les exécute. Les snapins complètent le déploiement d'image : une fois les postes installés, ils permettent d'ajouter ou de mettre à jour des logiciels sur tout un parc depuis le serveur, sans intervenir sur chaque machine.

La procédure comporte quatre étapes : installation du client FOG, création du snapin, affectation du snapin et lancement de la tâche.

---

## 2) Installation du client FOG

### Téléchargement de l'agent

Dans Proxmox, on remet le disque (`sata0`) en premier dans l'ordre de démarrage du client Windows (VM 111), pour qu'il démarre directement sur Windows, puis on se connecte en Administrateur.

<p align="center"><img src="captures/119-ordre-sata0.png" alt="ordre-sata0" width="750"></p>

Sur le client, on ouvre `http://192.168.100.254/fog/client`. Dans FOG 1.6, l'ancien client FOG est remplacé par le **FOG Agent**. La page propose son installateur et une commande d'installation silencieuse, utile pour l'installer sur de nombreux postes.

<p align="center"><img src="captures/120-page-fog-agent.png" alt="page-fog-agent" width="750"></p>

Le bouton **Download the FOG Agent** renvoie vers GitHub, que le client ne peut pas joindre depuis le réseau privé. On télécharge donc l'installateur depuis la VM Fog, qui a accès à Internet. On affiche d'abord les liens des fichiers de la dernière version :

```bash
curl -s https://api.github.com/repos/FOGProject/fog-agent/releases/latest | grep browser_download_url
```

<p align="center"><img src="captures/121-liens-github.png" alt="liens-github" width="750"></p>

La version est la **0.1.48**. Pour Windows 64 bits, on prend `fog-agent-0.1.48-x64.msi`, que l'on télécharge dans `/var/www/html`, la racine du serveur web de la VM Fog, pour le rendre accessible aux clients du réseau privé :

```bash
sudo wget -P /var/www/html https://github.com/FOGProject/fog-agent/releases/download/v0.1.48/fog-agent-0.1.48-x64.msi
ls -lh /var/www/html/fog-agent-0.1.48-x64.msi
```

<p align="center"><img src="captures/122-telechargement-agent.png" alt="telechargement-agent" width="750"></p>

Le fichier de 12 Mo est enregistré. Sur le client Windows, on le télécharge depuis `http://192.168.100.254/fog-agent-0.1.48-x64.msi`.

<p align="center"><img src="captures/123-agent-telecharge.png" alt="agent-telecharge" width="750"></p>

### Installation et approbation

On lance l'installateur. L'assistant demande l'adresse du serveur : on saisit `https://192.168.100.254/fog`, l'adresse de l'interface web côté réseau privé. Le jeton d'enrôlement est facultatif : on le laisse vide, et la machine est approuvée manuellement dans l'interface web.

<p align="center"><img src="captures/124-assistant-agent.png" alt="assistant-agent" width="750"></p>

L'installation se termine sans autre question. L'agent démarre en tâche de fond et contacte le serveur. Sans jeton, la machine doit être approuvée avant de recevoir des tâches.

Dans **Hosts > Pending Agents**, l'agent apparaît avec sa plateforme (`windows/amd64`), sa version (0.1.48) et son adresse IP. La raison **known-host-no-agent** indique que FOG l'a associé à un hôte déjà enregistré, `client-windows`, grâce à son adresse MAC.

<p align="center"><img src="captures/125-pending-agents.png" alt="pending-agents" width="750"></p>

On sélectionne la ligne de l'agent et on clique sur le bouton d'approbation. La fenêtre de confirmation indique que chaque agent approuvé reçoit un certificat, qu'il récupère lors de son prochain contact avec le serveur. On clique sur **Approve**.

<p align="center"><img src="captures/126-approbation.png" alt="approbation" width="750"></p>

La liste **Pending Agents** est vide : l'agent est autorisé à recevoir des tâches.

<p align="center"><img src="captures/127-liste-vide.png" alt="liste-vide" width="750"></p>

Dans la fiche de `client-windows`, le champ **Last Agent Check-In** indique la date du dernier contact de l'agent avec le serveur. Il confirme que l'agent est installé, approuvé et communique avec FOG.

<p align="center"><img src="captures/128-last-check-in.png" alt="last-check-in" width="750"></p>

Le FOG Agent est installé sur le client Windows et approuvé sur le serveur : le poste peut maintenant recevoir des snapins.

---

## 3) Création du snapin

On utilise 7-Zip au format `.msi`, qui s'installe sans intervention de l'utilisateur. Le fichier est téléchargé sur le PC depuis `https://www.7-zip.org/download.html`, puis envoyé au serveur depuis l'interface web.

Dans **Snapins > Create New Snapin**, on renseigne le nom `7-Zip`, on choisit le modèle **MSI** et on sélectionne le fichier `7z2606-x64.msi`. Le modèle remplit automatiquement la commande d'installation :

```bat
msiexec.exe /i 7z2606-x64.msi /quiet
```

`msiexec.exe` est l'installateur de Windows, `/i` lance l'installation et `/quiet` la rend silencieuse. Le type **Normal Snapin** correspond à un seul fichier envoyé au serveur.

<p align="center"><img src="captures/129-creation-snapin.png" alt="creation-snapin" width="750"></p>

On clique sur **Create** : le fichier est envoyé sur le serveur et le snapin est créé.

---

## 4) Affectation du snapin

Dans la fiche de `client-windows`, onglet **Associations > Snapins**, on ajoute le snapin `7-Zip`. Il apparaît dans **Host Snapin Associations**, avec la colonne **Associated** cochée.

<p align="center"><img src="captures/130-association-snapin.png" alt="association-snapin" width="750"></p>

---

## 5) Lancement de la tâche

Dans l'onglet **Tasks** de `client-windows`, on déplie **Advanced Tasks** et on choisit **Single Snapin**.

<p align="center"><img src="captures/131-single-snapin.png" alt="single-snapin" width="750"></p>

On sélectionne le snapin `7-Zip`, on garde les autres options par défaut et on clique sur **Create**. Contrairement aux tâches de capture et de déploiement, cette tâche ne nécessite pas de démarrage PXE : l'agent la récupère lors de son prochain contact avec le serveur.

<p align="center"><img src="captures/132-tache-snapin.png" alt="tache-snapin" width="750"></p>

Après quelques minutes, l'agent installe 7-Zip en silence. Le dossier `C:\Program Files\7-Zip` est présent sur le client Windows, à côté du dossier `FOG`, qui contient l'agent.

<p align="center"><img src="captures/133-7zip-installe.png" alt="7zip-installe" width="750"></p>

---

## Conclusion

Le FOG Agent a été installé sur le client Windows et approuvé sur le serveur. L'installateur de 7-Zip a été envoyé sur le serveur sous forme de snapin, associé à l'hôte `client-windows`, puis déployé par une tâche **Single Snapin**. L'agent a récupéré la tâche et installé l'application automatiquement, ce qui permet d'installer un logiciel sur plusieurs postes depuis le serveur, sans intervenir sur chaque machine.

---

[← V. Déploiement de l'image](Partie-V-deploiement-image.md) · [Sommaire](README.md)
