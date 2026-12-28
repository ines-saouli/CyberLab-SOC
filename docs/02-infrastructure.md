
# Déploiement de l'infrastructure

## 1. Environnement physique

Le laboratoire est hébergé sur un ordinateur personnel, utilisé également pour des activités quotidiennes.

| Composant | Configuration |
|---|---|
| Processeur | AMD Ryzen 7 3800X |
| Cœurs / Threads | 8 / 16 |
| Mémoire vive | 32 Go |
| SSD | 250 Go |
| HDD | 1 To |
| Système hôte | Windows 10 Pro 22H2 |
| Hyperviseur | VMware Workstation Pro 17.6.4 |
| Virtualisation AMD-V | Activée |

## 2. Préparation de l'environnement

Avant le déploiement des machines virtuelles, plusieurs opérations ont été réalisées :

- Vérification des ressources matérielles disponibles.
- Activation du mode SVM dans le BIOS.
- Libération de l'espace disque.
- Installation de VMware Workstation Pro.
- Organisation des fichiers du laboratoire.
- Création des réseaux virtuels.

Les machines virtuelles sont hébergées sur le HDD afin de préserver l'espace disponible sur le SSD système.

## 3. Dimensionnement des machines virtuelles

| Machine | vCPU | RAM | Disque | Statut |
|---|---:|---:|---:|---|
| SOC-SRV01 | 4 | 8 Go | 80 Go | Opérationnel |
| WIN-CLIENT01 | 2 | 4 Go | 64 Go | En cours |
| LINUX-SRV01 | 2 | 2 Go | 25 Go | Prévu |
| Total prévisionnel | 8 | 14 Go | 169 Go | |

Le dimensionnement pourra évoluer selon la consommation réelle des ressources lors de la collecte et de l'analyse des événements.

## 4. Déploiement de SOC-SRV01

### Configuration système

| Paramètre | Valeur |
|---|---|
| Hostname | soc-srv01 |
| Système | Ubuntu Server 26.04.1 LTS |
| Architecture | 64 bits |
| Stockage | LVM |
| Adresse IP privée | 192.168.50.10/24 |
| Administration distante | OpenSSH |

L'installation du système a été réalisée manuellement afin de maîtriser la configuration réseau, le stockage et les services installés.

### Composants configurés

- Interfaces réseau NAT et Host-only.
- Adresse IPv4 statique.
- Partitionnement LVM.
- Serveur OpenSSH.
- Clavier français.
- Synchronisation horaire NTP.
- Fuseau horaire Europe/Paris.

## 5. Administration à distance

L'administration du serveur Ubuntu est effectuée depuis PowerShell sur le PC hôte à l'aide du protocole SSH.

```powershell
ssh ines@192.168.50.10
```

Cette méthode permet de gérer le serveur sans utiliser directement la console VMware.

L'authentification par mot de passe est utilisée à ce stade. Une authentification par clé SSH constitue une amélioration future.

## 6. Mise à jour du système

```bash
sudo apt update
sudo apt upgrade -y
```

Installation des utilitaires nécessaires au déploiement de Wazuh :

```bash
sudo apt install curl wget -y
```

## 7. Synchronisation horaire

La synchronisation horaire est essentielle dans un SOC pour corréler les événements provenant de différentes sources.

```bash
timedatectl
sudo timedatectl set-timezone Europe/Paris
```

Le service NTP permet de maintenir une référence temporelle cohérente. Le fuseau horaire modifie uniquement l'affichage local de l'heure.

## 8. Recette technique

Les commandes suivantes ont permis de vérifier l'état du serveur avant le déploiement de Wazuh.

| Commande | Objectif |
|---|---|
| hostname | Identification du serveur |
| ip -br a | Vérification des interfaces |
| ip route | Vérification du routage |
| free -h | Vérification de la mémoire |
| df -h | Vérification du stockage |
| lsb_release -a | Identification du système |
| timedatectl | Vérification de la synchronisation horaire |
| systemctl status ssh | Vérification du service SSH |

![Validation du serveur](../screenshots/03-server-validation.png)

## 9. Snapshot de référence

Un snapshot nommé `SNAP-01-UBUNTU-CLEAN` a été créé avant l'installation de Wazuh.

Il permet de revenir à un état fonctionnel du serveur en cas de problème lors du déploiement.

Un snapshot ne remplace pas une sauvegarde indépendante.

## 10. Difficultés rencontrées

### Problème de permissions NTFS

Lors de la création de la première machine virtuelle, VMware ne disposait pas des permissions nécessaires pour écrire dans le dossier du laboratoire.

**Diagnostic :** permissions d'écriture insuffisantes.

**Solution :**

- Identification du compte utilisateur avec la commande `whoami`.
- Vérification des permissions NTFS.
- Attribution du droit Modification au compte utilisateur concerné.

Cette résolution évite d'utiliser systématiquement VMware avec des droits administrateur et respecte le principe du moindre privilège.

### Configuration du clavier Ubuntu

Des difficultés liées à la disposition du clavier et au comportement du verrouillage des majuscules ont été rencontrées.

**Diagnostic :**

```bash
sudo showkey
cat /etc/default/keyboard
```

Ces vérifications ont permis de confirmer la réception des signaux du clavier et la configuration française.

L'administration via SSH facilite désormais la saisie des commandes depuis Windows.

## 11. Limites et améliorations possibles

| Limite identifiée | Amélioration envisagée |
|---|---|
| Stockage sur HDD mécanique | Migration vers un SSD dédié |
| Authentification SSH par mot de passe | Authentification par clé |
| Ressources limitées du serveur Wazuh | Ajustement de la RAM et du stockage |
| Windows 10 hors support standard | Migration vers un système maintenu |
| Absence de sauvegarde indépendante | Mise en place de sauvegardes régulières |

## 12. Compétences mobilisées

- Administration Linux.
- Virtualisation.
- Dimensionnement des infrastructures.
- Gestion des permissions NTFS.
- Gestion du stockage LVM.
- Administration à distance.
- Synchronisation NTP.
- Diagnostic et résolution d'incidents techniques.

---

[Retour à la présentation du projet](../README.md)
