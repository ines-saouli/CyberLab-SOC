
# Déploiement du SIEM/XDR Wazuh

## 1. Objectif

Déployer une solution centralisée de supervision de sécurité permettant la collecte, l'analyse et la visualisation des événements provenant des machines du laboratoire.

## 2. Présentation de Wazuh

Wazuh est une solution open source de sécurité intégrant des fonctionnalités SIEM et XDR.

Les principales fonctionnalités étudiées dans ce projet sont :
 
- Analyse des journaux de sécurité.
- Détection des menaces.
- Détection des vulnérabilités.
- Surveillance de l'intégrité des fichiers (FIM).
- Audit des configurations de sécurité (SCA).
- Classification des détections selon MITRE ATT&CK.

## 3. Architecture All-in-one

Les trois composants principaux sont installés sur un serveur unique.

```mermaid
flowchart TD
    AGENT["Agents Wazuh"]
    MANAGER["Wazuh Manager<br/>Collecte et analyse"]
    INDEXER["Wazuh Indexer<br/>Indexation et stockage"]
    DASHBOARD["Wazuh Dashboard<br/>Visualisation et investigation"]
    ANALYST["Analyste SOC"]

    AGENT --> MANAGER
    MANAGER --> INDEXER
    INDEXER --> DASHBOARD
    DASHBOARD --> ANALYST

    classDef component fill:#1e40af,color:#fff,stroke:#60a5fa
    class MANAGER,INDEXER,DASHBOARD component
```

Cette architecture est adaptée à un laboratoire pédagogique de petite taille. Elle ne fournit cependant pas de haute disponibilité.

## 4. Environnement de déploiement

| Paramètre | Valeur |
|---|---|
| Serveur | SOC-SRV01 |
| Système | Ubuntu Server 26.04.1 LTS |
| Adresse IP | 192.168.50.10 |
| Version Wazuh | 5.0.0 |
| Mémoire vive | 8 Go |
| Processeur | 4 vCPU |
| Stockage | 80 Go |
| Architecture | All-in-one |

## 5. Installation

L'installation a été effectuée à distance via SSH à l'aide de l'assistant officiel Wazuh.

Téléchargement de l'assistant :

```bash
curl -fSLO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh
```

Déploiement :

```bash
sudo bash ./wazuh-install-5.0.0.sh -a -id -as 192.168.50.10
```

L'assistant assure le déploiement et la configuration des composants centraux de Wazuh.

## 6. Vérification des services

```bash
sudo systemctl status wazuh-manager --no-pager
sudo systemctl status wazuh-indexer --no-pager
sudo systemctl status wazuh-dashboard --no-pager
```

| Service | Résultat |
|---|---|
| wazuh-manager | Active (running) |
| wazuh-indexer | Active (running) |
| wazuh-dashboard | Active (running) |

![Validation du Manager Wazuh](../screenshots/05-wazuh-manager.png)
![Validation du Indexer + Dashboard Wazuh](../screenshots/05.1wazuh-indexer-dashboard.png)

## 7. Accès au Dashboard

L'interface web est accessible depuis le PC hôte à l'adresse :

`https://192.168.50.10`

![Dashboard initial](../screenshots/06-wazuh-indexer-dashboard.png)

Ce premier Dashboard a été obtenu avant le déploiement des agents.

## 8. Gestion du certificat TLS

Lors du premier accès, le navigateur affiche un avertissement de sécurité lié à l'autorité de certification non reconnue.

Une exception locale a été acceptée pour accéder au serveur du laboratoire.

La configuration d'une autorité de certification de confiance constitue une amélioration future.

Les contrôles de certificats du navigateur n'ont pas été désactivés globalement.

## 9. Surveillance des ressources

La vérification des services a révélé une consommation importante de mémoire par le Manager et l'Indexer, ainsi qu'une utilisation du swap.

Les ressources devront être surveillées après le déploiement des agents.

## 10. Résultats

- [x] Installation des trois composants.
- [x] Validation des services.
- [x] Accès au Dashboard.
- [x] Déploiement du premier agent Windows.
- [ ] Déploiement de l'agent Linux.
- [ ] Configuration avancée des détections.
- [ ] Investigation des événements de sécurité.

## 11. Compétences mobilisées

- Déploiement d'une solution SIEM/XDR.
- Administration Linux via SSH.
- Gestion des services systemd.
- Compréhension de l'architecture Wazuh.
- Analyse des ressources système.
- Compréhension des certificats TLS.

---

[Retour à la présentation du projet](../README.md)
