# File Integrity Monitoring — Linux

## 1. Objectif

Mettre en place une surveillance de l'intégrité des
fichiers sur un endpoint Linux afin de détecter les
créations, modifications et suppressions de fichiers.

L'objectif complémentaire est d'enrichir les événements
avec l'identité de l'utilisateur et du processus
responsable de chaque modification grâce à Who-data.

## 2. Environnement technique

| Composant | Configuration |
|---|---|
| SIEM/XDR | Wazuh 5.0.0 |
| Endpoint | LIN-SRV01 |
| Système | Ubuntu Server 26.04 LTS |
| Adresse IP | 192.168.50.30 |
| Agent | 002 |
| Répertoire surveillé | /opt/cyberlab-fim |
| Système d'audit | Auditd |

Les tests sont réalisés dans un répertoire dédié
afin de ne pas modifier de fichiers système sensibles.

## 3. Configuration du FIM en temps réel

### Création du répertoire

    sudo mkdir -p /opt/cyberlab-fim
    sudo chown soc-user:soc-user /opt/cyberlab-fim

### Sauvegarde de la configuration

    sudo cp -a /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak-fim

### Configuration de l'agent Wazuh

Le fichier de configuration utilisé est :

    /var/ossec/etc/ossec.conf

La ligne suivante a été ajoutée dans le bloc syscheck :

    <directories realtime="yes">/opt/cyberlab-fim</directories>

La configuration a été vérifiée avant le redémarrage
de l'agent :

    sudo /var/ossec/bin/wazuh-syscheckd -t
    sudo systemctl restart wazuh-agent
    sudo systemctl status wazuh-agent

## 4. Tests de validation du FIM

### Création

    echo "CyberLab - Configuration initiale" > /opt/cyberlab-fim/test.conf

### Modification

    echo "CyberLab - Modification de configuration" >> /opt/cyberlab-fim/test.conf

### Suppression

    rm /opt/cyberlab-fim/test.conf

Les événements ont été retrouvés dans le module
File Integrity Monitoring de Wazuh.

| Opération | Event action | Sévérité | Résultat |
|---|---|---|---|
| Création | created | Low | PASS |
| Modification | modified | Medium | PASS |
| Suppression | deleted | Medium | PASS |

![Validation du cycle de vie du fichier](../screenshots/20-fim-linux-lifecycle-validation.PNG)

## 5. Analyse des modifications

L'analyse du finding de modification a permis
d'identifier les attributs ayant changé.

| Attribut | Avant | Après |
|---|---|---|
| Taille | 34 octets | 75 octets |
| MD5 | Empreinte initiale | Empreinte modifiée |
| SHA-1 | Empreinte initiale | Empreinte modifiée |
| SHA-256 | Empreinte initiale | Empreinte modifiée |
| Date de modification | 17:31:43 | 17:35:21 |

### Ancienne empreinte SHA-256

    e07e6a1771920e03b9387d8b12ee1ed2075d85cedf2f50d5d696f62c837409db

### Nouvelle empreinte SHA-256

    7846fb5f2a3eed026883bb9f4c9b097fb9b4548473b3fc94dbaf2ea7b984ca17

Les valeurs précédentes et actuelles ont été
retrouvées dans les champs event.reason et event.original.

![Analyse des changements d'intégrité](../screenshots/21-fim-hash-modification-analysis.PNG)

Une modification d'intégrité ne constitue pas
nécessairement une activité malveillante.
Son contexte doit être analysé.

## 6. Classification MITRE ATT&CK

Le finding de modification contient un mapping
MITRE ATT&CK natif.

| Classification | Valeur |
|---|---|
| Tactique | TA0040 - Impact |
| Technique | T1565 - Data Manipulation |
| Sous-technique | T1565.001 - Stored Data Manipulation |

Cette classification décrit un comportement potentiel
et ne constitue pas une confirmation de compromission.

## 7. Configuration avancée : Who-data

La surveillance Who-data permet d'enrichir les événements
avec l'identité de l'utilisateur, ses privilèges et
le processus responsable du changement.

### Installation d'Auditd

    sudo apt update
    sudo apt install auditd -y
    sudo systemctl enable --now auditd

### Sauvegarde de la configuration

    sudo cp -a /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak-whodata

### Activation de Who-data

La configuration realtime précédente a été remplacée
par la ligne suivante, à l'intérieur du bloc syscheck :

    <directories check_all="yes" whodata="yes">/opt/cyberlab-fim</directories>

Le fournisseur Auditd par défaut est utilisé.

Après validation de la configuration, l'agent
Wazuh a été redémarré.

### Vérification des règles d'audit

    sudo auditctl -l

Wazuh a automatiquement ajouté la règle suivante :

    -w /opt/cyberlab-fim -p wa -k wazuh_fim

Cette règle permet de surveiller les écritures et
les modifications d'attributs dans le répertoire.

## 8. Dépannage et validation

Une première erreur XML a été détectée lors de
la vérification de la configuration.

La directive directories était située en dehors
du bloc syscheck.

Son emplacement a été corrigé avant le redémarrage
de l'agent.

Lors de la configuration Who-data, les premières
opérations sur les fichiers n'ont pas généré les
findings attendus.

Les vérifications suivantes ont été effectuées :

    sudo systemctl status auditd
    sudo auditctl -l
    sudo auditctl -s
    sudo ausearch -k wazuh_fim -ts recent -i

Les journaux de l'agent Wazuh ont également été
analysés afin de confirmer le démarrage du moteur
Who-data.

Un nouveau test avec le processus tee a permis
d'observer les opérations dans Auditd, puis dans Wazuh.

La cause exacte de l'absence des premiers findings
n'a pas été confirmée.

## 9. Attribution des modifications

Un fichier a été créé avec le processus tee
en utilisant des privilèges root.

    echo "CyberLab - Test Who-data" | sudo tee /opt/cyberlab-fim/whodata-test02.conf

L'analyse du finding a permis de retrouver :

| Champ | Valeur |
|---|---|
| user.name | soc-user |
| user.id | 1000 |
| user.effective.name | root |
| user.effective.id | 0 |
| process.name | tee |
| process.executable | /usr/lib/cargo/bin/coreutils/tee |
| process.pid | 22633 |
| process.parent.name | sudo |
| process.parent.pid | 22632 |
| file.owner | root |

### Arbre de processus reconstitué

    soc-user (UID 1000)
    └── sudo (PID 22632)
        └── tee (PID 22633, UID 0)
            └── whodata-test02.conf

![Attribution de l'action avec Who-data](../screenshots/22-fim-whodata-attribution.PNG)

Un second test a permis de valider la remontée
d'un événement de modification avec Who-data.

## 10. Comparaison des modes de surveillance

| Fonctionnalité | Real-time | Who-data |
|---|---|---|
| Détection des créations | Oui | Oui |
| Détection des modifications | Oui | Oui |
| Détection des suppressions | Oui | Oui |
| Analyse des empreintes | Oui | Oui |
| Identification de l'utilisateur responsable | Non | Oui |
| Identification des privilèges | Non | Oui |
| Identification du processus | Non | Oui |

## 11. Résultats finaux

- [x] Configuration du FIM Linux
- [x] Surveillance en temps réel
- [x] Validation de la création de fichiers
- [x] Validation de la modification de fichiers
- [x] Validation de la suppression de fichiers
- [x] Analyse des empreintes cryptographiques
- [x] Observation du mapping natif MITRE ATT&CK
- [x] Installation et configuration d'Auditd
- [x] Activation de Who-data
- [x] Attribution des actions aux utilisateurs et processus

## 12. Limites et améliorations

- Extension de la surveillance aux fichiers sensibles.
- Adaptation des répertoires surveillés au contexte métier.
- Réduction du bruit et des faux positifs.
- Déploiement du FIM sur Windows.
- Corrélation des modifications avec d'autres événements.
- Vérification des performances et du volume de journaux.
- Validation de la suppression de fichiers en mode Who-data.

## 13. Compétences mobilisées

- Administration Linux.
- Configuration XML.
- File Integrity Monitoring.
- Analyse des empreintes cryptographiques.
- Linux Audit Framework.
- Analyse des processus et des privilèges.
- Attribution des actions avec Who-data.
- Dépannage des agents Wazuh.
- Classification MITRE ATT&CK.
- Validation de mécanismes de détection.

---

[Retour à la présentation du projet](../README.md)
