# Déploiement des agents Wazuh

## 1. Objectif

Connecter les endpoints du laboratoire au serveur central Wazuh afin de permettre la collecte, la centralisation et l'analyse des événements de sécurité dans un environnement multiplateforme Windows et Linux.

## 2. Déploiement de l'agent Windows

### Configuration de WIN-CLIENT01

| Paramètre | Valeur |
|---|---|
| Hostname | WIN-CLIENT01 |
| Système | Windows 11 Enterprise Evaluation |
| Processeur | 2 vCPU |
| RAM | 4 Go |
| Stockage | 64 Go |
| Firmware | UEFI |
| Secure Boot | Activé |
| TPM | vTPM 2.0 |
| Adresse IP | 192.168.50.20/24 |

### Configuration réseau

La machine possède deux interfaces réseau.

| Interface | Réseau | Attribution |
|---|---|---|
| Ethernet0 | VMnet8 - NAT | DHCP |
| Ethernet1 | VMnet2 - Host-only | Statique |

L'interface Ethernet1 est configurée sans passerelle supplémentaire.

### Validation de la connectivité

Les commandes suivantes ont été utilisées pour vérifier la configuration réseau et la communication avec le serveur Wazuh.

    ipconfig
    ping 192.168.50.10

La communication entre le client Windows et le serveur Wazuh a été validée.

### Installation de l'agent

L'installation a été effectuée depuis la fonctionnalité Deploy new agent du Dashboard Wazuh.

Paramètres sélectionnés :

- Plateforme : Windows.
- Package : MSI 32/64 bits.
- Adresse du serveur : 192.168.50.10.
- Nom de l'agent : WIN-CLIENT01.
- Groupe : default.
- Enrôlement : token.

La commande générée par le Dashboard a été exécutée dans PowerShell avec les droits administrateur.

Le token d'enrôlement n'est pas publié dans cette documentation.

## 3. Validation de l'agent Windows

| Paramètre | Résultat |
|---|---|
| ID | 001 |
| Nom | WIN-CLIENT01 |
| Adresse IP | 192.168.50.20 |
| Version | 5.0.0 |
| Groupe | default |
| Statut | Active |

![Agent Windows actif](../screenshots/07-windows-agent-active.png)

L'apparition de l'agent avec le statut Active confirme son enrôlement et sa connexion au serveur Wazuh.

La collecte des journaux Windows et des événements Sysmon a également été validée lors des tests de détection et d'investigation.

## 4. Déploiement de l'agent Linux

### Configuration de LIN-SRV01

| Paramètre | Valeur |
|---|---|
| Hostname | LIN-SRV01 |
| Système | Ubuntu Server 26.04 LTS |
| Processeur | 2 vCPU |
| RAM | 2 Go |
| Stockage | 25 Go |
| Adresse IP | 192.168.50.30/24 |
| Administration | SSH |
| Agent Wazuh | 5.0.0 |

### Configuration réseau

Le serveur Linux possède deux interfaces réseau.

| Interface | Réseau | Attribution |
|---|---|---|
| ens33 | VMnet8 - NAT | DHCP |
| ens34 | VMnet2 - Host-only | Statique |

L'interface ens33 permet l'accès à Internet pour les mises à jour et l'installation des paquets.

L'interface ens34 est configurée avec l'adresse 192.168.50.30/24, sans passerelle supplémentaire, afin de permettre les communications internes du laboratoire.

### Validation réseau

Les commandes suivantes ont été utilisées pour vérifier la configuration réseau et la connectivité.

    ip -br a
    ip route
    ping -c 4 192.168.50.10
    ping -c 4 192.168.50.20

Les tests de connectivité entre les différents endpoints du laboratoire ont été réalisés avec succès.

Une règle ICMP entrante a été utilisée sur le client Windows afin d'autoriser les requêtes provenant du réseau du laboratoire sans désactiver son pare-feu.

![Validation réseau Linux](../screenshots/16-linux-endpoint-network-validation.PNG)

### Administration à distance

L'administration du serveur Linux est réalisée via SSH depuis la machine physique.

    ssh soc-user@192.168.50.30

Cette méthode facilite l'administration du serveur et l'exécution des commandes à distance.

![Connexion SSH](../screenshots/17-linux-endpoint-ssh-validation.PNG)

### Installation et enrôlement

L'installation a été effectuée depuis la fonctionnalité Deploy new agent du Dashboard Wazuh.

Paramètres sélectionnés :

- Plateforme : Linux.
- Package : DEB amd64.
- Adresse du serveur : 192.168.50.10.
- Nom de l'agent : LIN-SRV01.
- Groupe : default.
- Enrôlement : token.

La commande générée par le Dashboard a été exécutée depuis une session SSH.

L'activation et le démarrage du service ont été réalisés avec les commandes suivantes :

    sudo systemctl daemon-reload
    sudo systemctl enable --now wazuh-agent
    sudo systemctl status wazuh-agent

Les tokens d'enrôlement ne sont pas publiés dans le dépôt GitHub.

### Validation de l'agent Linux

Les deux endpoints Windows et Linux sont désormais enregistrés et supervisés par Wazuh.

| Agent | Adresse IP | Système | Statut |
|---|---|---|---|
| WIN-CLIENT01 | 192.168.50.20 | Windows 11 | Active |
| LIN-SRV01 | 192.168.50.30 | Ubuntu Server | Active |

![Agents Windows et Linux actifs](../screenshots/18-windows-linux-agents-active.PNG)

### Validation de la collecte des journaux Linux

Un test d'authentification SSH échouée a été réalisé avec un compte fictif dans le laboratoire.

Les journaux ont été vérifiés directement à la source :

    sudo journalctl -u ssh.service --since "10 minutes ago" --no-pager

Les événements ont ensuite été retrouvés dans Wazuh Discover à l'aide de la requête DQL suivante :

    wazuh.agent.name: "LIN-SRV01" AND event.outcome: "failure"

Les différents messages observés comprennent :

- Invalid user
- Failed password
- PAM authentication failure
- Connection closed

![Collecte des journaux SSH](../screenshots/19-linux-ssh-log-collection.PNG)

### Analyse et affinage de la détection

Plusieurs documents peuvent être générés au cours d'une même tentative d'authentification SSH.

Lors du test, six événements ont été observés :

| Type de message | Nombre |
|---|---|
| Connection closed | 2 |
| Invalid user | 2 |
| PAM authentication failure | 1 |
| Failed password | 1 |

Une requête plus précise a été utilisée afin d'identifier uniquement les échecs de mot de passe :

    wazuh.agent.name: "LIN-SRV01" AND event.action: "authentication-failure" AND message: "Failed password"

Cette approche permet de limiter le double comptage des événements lors de futures corrélations.

Elle couvre spécifiquement les échecs d'authentification par mot de passe.

### Validation de la détection native

Une recherche dans Threat Hunting a permis de confirmer la génération d'un finding correspondant à l'échec d'authentification SSH.

| Information | Résultat |
|---|---|
| Règle native | Failed authentication attempt - soc-lab-test |
| Sévérité | Low |
| Mapping MITRE ATT&CK | Non renseigné |

La collecte et la détection native des échecs d'authentification SSH ont été validées.

## 5. Résultat du déploiement

Le laboratoire dispose désormais d'une supervision multiplateforme Windows et Linux.

| Fonctionnalité | Windows | Linux |
|---|---|---|
| Agent installé | Validé | Validé |
| Enrôlement | Validé | Validé |
| Communication agent-serveur | Validée | Validée |
| Collecte des journaux | Validée | Validée |
| Détection des échecs d'authentification | Validée | Validée |
| Collecte Sysmon | Validée | Non applicable |

Cette infrastructure permet de centraliser et d'analyser différentes sources de télémétrie au sein d'un même environnement SOC.

## 6. Avancement et prochaines étapes

- [x] Déploiement des endpoints Windows et Linux
- [x] Configuration réseau
- [x] Installation et enrôlement des agents Wazuh
- [x] Validation du statut Active des deux agents
- [x] Installation et intégration de Sysmon
- [x] Validation de la collecte des journaux Windows
- [x] Validation de la collecte des journaux Linux
- [x] Premiers tests de détection
- [ ] Configuration avancée de Sysmon
- [ ] File Integrity Monitoring (FIM)
- [ ] Security Configuration Assessment (SCA)
- [ ] Détection des vulnérabilités

## 7. Compétences mobilisées

- Administration Windows et Linux.
- Configuration réseau statique et DHCP.
- Administration à distance via SSH.
- Gestion du pare-feu Windows.
- Déploiement et enrôlement d'agents de sécurité.
- Validation de la communication agent-serveur.
- Centralisation des journaux de sécurité.
- Analyse des journaux avec journalctl.
- Supervision multiplateforme.
- Recherche d'événements avec DQL.
- Validation des détections natives.
- Identification des risques de double comptage.

---

[Retour à la présentation du projet](../README.md)
