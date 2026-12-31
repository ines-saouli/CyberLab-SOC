
# 🛡️ CyberLab-SOC

![Status](https://img.shields.io/badge/Status-En%20cours-orange)
![Wazuh](https://img.shields.io/badge/Wazuh-5.0.0-blue)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04.1%20LTS-E95420)
![VMware](https://img.shields.io/badge/VMware-Workstation%20Pro-607078)
![Domain](https://img.shields.io/badge/Cybersecurity-Blue%20Team-0078D4)

## 📌 Présentation du projet

Dans le cadre de mon Bachelor Administrateur d'Infrastructures Sécurisées (AIS) et de mon intérêt pour la cybersécurité, j'ai entrepris la création d'un laboratoire SOC personnel basé sur Wazuh.

Ce projet vise à mettre en pratique mes connaissances en administration systèmes et réseaux, supervision de sécurité, détection des menaces et réponse aux incidents.

L'objectif est de reproduire, à petite échelle, un environnement de supervision de sécurité permettant d'expérimenter les missions d'un analyste SOC.

## 🎯 Objectifs

- Concevoir une infrastructure virtualisée et isolée.
- Déployer une solution SIEM/XDR avec Wazuh.
- Superviser des endpoints Windows et Linux.
- Centraliser et analyser les événements de sécurité.
- Détecter les comportements suspects et les vulnérabilités.
- Simuler des incidents dans un environnement contrôlé.
- Investiguer les alertes et documenter les résultats.

## 🏗️ Architecture du laboratoire

```mermaid
flowchart TD
    HOST["PC hôte - VMware Workstation Pro"]
    NET["VMnet2 - Host-only<br/>192.168.50.0/24"]

    HOST --- NET

    NET --- SOC["SOC-SRV01<br/>Ubuntu Server<br/>192.168.50.10"]
    NET --- WIN["WIN-CLIENT01<br/>Windows 11 Enterprise<br/>192.168.50.20"]
    NET --- LINUX["LINUX-SRV01<br/>Ubuntu Server<br/>192.168.50.30"]

    subgraph WAZUH["Infrastructure Wazuh"]
        MANAGER["Wazuh Manager"]
        INDEXER["Wazuh Indexer"]
        DASHBOARD["Wazuh Dashboard"]
        MANAGER --> INDEXER
        INDEXER --> DASHBOARD
    end

    SOC --- WAZUH

    classDef deployed fill:#166534,color:#fff,stroke:#22c55e
    classDef planned fill:#334155,color:#fff,stroke:#94a3b8

    class SOC,MANAGER,INDEXER,DASHBOARD deployed
    class WIN,LINUX planned
```

> Architecture cible du laboratoire. Les machines clientes sont en cours de déploiement.

## 💻 Infrastructure

### Environnement physique

| Composant | Configuration |
|---|---|
| Processeur | AMD Ryzen 7 3800X |
| Mémoire vive | 32 Go |
| Stockage | HDD 1 To dédié à l'hébergement du lab |
| Hyperviseur | VMware Workstation Pro |
| Système hôte | Windows 10 Pro |

### Machines virtuelles

| Machine | Système | Adresse IP | Rôle | Statut |
|---|---|---|---|---|
| SOC-SRV01 | Ubuntu Server 26.04.1 LTS | 192.168.50.10 | Serveur Wazuh | Opérationnel |
| WIN-CLIENT01 | Windows 11 Enterprise | 192.168.50.20 | Endpoint Windows | En cours |
| LINUX-SRV01 | Ubuntu Server | 192.168.50.30 | Endpoint Linux | À venir |

## 🛠️ Technologies et outils

| Technologie | Utilisation |
|---|---|
| VMware Workstation Pro | Virtualisation |
| Ubuntu Server | Administration Linux |
| Windows 11 Enterprise | Endpoint Windows |
| Wazuh | SIEM / XDR |
| SSH | Administration à distance |
| PowerShell | Administration et automatisation |
| Sysmon | Collecte avancée des événements Windows (prévu) |
| MITRE ATT&CK | Classification des techniques d'attaque (prévu) |

## 🔐 Sécurité de l'environnement

Le laboratoire repose sur un réseau virtuel Host-only (VMnet2), permettant d'isoler les machines virtuelles du réseau physique.

Un accès NAT temporaire est utilisé pour l'installation des systèmes, le téléchargement des outils et les mises à jour.

Les simulations de sécurité seront réalisées exclusivement dans cet environnement contrôlé, après déconnexion des accès réseau externes.

## 🔎 Rapports d'investigation SOC

| Référence | Scénario | Qualification | Statut |
|---|---|---|---|
| [SOC-001](investigations/SOC-001-potential-brute-force.md) | Suspicion de force brute Windows | Benign True Positive | Clôturé |

## 📊 Avancement du projet

### Phase 1 — Infrastructure

- [x] Préparation de l'environnement physique
- [x] Déploiement de l'environnement virtualisé
- [x] Configuration du réseau et de l'adressage IP
- [x] Déploiement du serveur Ubuntu
- [x] Administration à distance et tests de connectivité
- [x] Création d'un snapshot de référence

### Phase 2 — Déploiement du SOC

- [x] Installation et validation de Wazuh
- [x] Déploiement du client Windows
- [x] Installation et enrôlement de l'agent Windows
- [x] Installation et intégration de Sysmon
- [x] Validation de la collecte des journaux Windows
- [x] Déploiement d'un endpoint Linux
- [x] Installation et enrôlement de l'agent Linux
- [x] Validation de la collecte des journaux Linux

### Phase 3 — Detection Engineering

- [x] Création de règles de détection personnalisées
- [x] Déploiement de detectors
- [x] Corrélation des événements d'authentification
- [x] Développement de monitors et triggers OpenSearch
- [x] Detection Tuning et dépannage via API
- [x] Validation des tests positifs et négatifs du monitor
- [ ] Validation complète des tests négatifs des règles
- [ ] Validation du mapping natif MITRE ATT&CK

### Phase 4 — Threat Hunting et investigation

- [x] Recherche d'événements avec DQL
- [x] Analyse des créations de processus
- [x] Analyse des échecs d'authentification
- [x] Classification MITRE ATT&CK
- [x] Investigation complète d'un incident simulé
- [x] Construction de chronologies d'incidents

### Phase 5 — Gestion de la posture de sécurité

- [x] Surveillance de l'intégrité des fichiers Linux (FIM)
- [x] Validation des tests de création, modification et suppression
- [x] Analyse des empreintes cryptographiques
- [x] Surveillance avancée avec Auditd et Who-data
- [ ] Surveillance de l'intégrité des fichiers Windows
- [ ] Détection et analyse des vulnérabilités
- [ ] Audit des configurations de sécurité (SCA)
- [ ] Durcissement des systèmes
- [ ] Validation des mesures de remédiation

### Phase 6 — Réponse aux incidents

- [ ] Procédures de réponse aux incidents
- [x] Simulation d'incidents de sécurité
- [x] Qualification et priorisation des alertes
- [x] Rédaction de rapports d'investigation
- [x] Recommandations de remédiation

## 🖥️ Dashboard Wazuh

Le serveur Wazuh est déployé selon une architecture All-in-one regroupant les trois composants principaux :

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

Les trois services sont opérationnels.

![Dashboard Wazuh](screenshots/06-wazuh-indexer-dashboard.png)

*Dashboard initial avant le déploiement des agents.*


## 🖥️ Premier endpoint supervisé

Le premier agent Windows a été déployé et enregistré avec succès auprès du serveur Wazuh.

![Agent Windows actif](screenshots/07-windows-agent-active.png)

## 📚 Documentation technique

| Documentation | Contenu |
|---|---|
| [Architecture réseau](docs/01-architecture.md) | Topologie et adressage IP |
| [Infrastructure](docs/02-infrastructure.md) | Virtualisation et administration système |
| [Déploiement Wazuh](docs/03-deploiement-wazuh.md) | Installation et validation du SIEM/XDR |
| [Déploiement des agents](docs/04-deploiement-agents.md) | Supervision des endpoints |
| [Intégration Sysmon](docs/05-integration-sysmon.md) | Collecte avancée des logs et première investigation SOC |
| [Detection Engineering](docs/06-detection-engineering.md) | Règle Sigma, tests, optimisation et résolution de dysfonctionnements |
| [Corrélation des authentifications](docs/07-correlation-authentification.md) | Détection des échecs répétés, agrégations et Detection Tuning |
| [File Integrity Monitoring](docs/08-fim-linux.md) | Surveillance de l'intégrité, Auditd et attribution des actions avec Who-data |

## 🧠 Compétences mobilisées

- Administration systèmes Linux
- Virtualisation d'infrastructures
- Configuration réseau et adressage IP
- Gestion des permissions NTFS
- Administration à distance via SSH
- Déploiement d'une solution SIEM/XDR
- Diagnostic et résolution d'incidents techniques
- Documentation technique

## ⚠️ Cadre éthique

Ce projet est réalisé exclusivement à des fins pédagogiques, sur une infrastructure personnelle et dans un environnement contrôlé.

## 👩‍💻 À propos

**Inès Saouli**

- Bachelor Administrateur d'Infrastructures Sécurisées (AIS)
- Certifiée Cisco CyberOps Associate
- Passionnée par la cybersécurité

[Mon profil GitHub](https://github.com/ines-saouli)

---

Projet initié en décembre 2026 — Documentation évolutive.
