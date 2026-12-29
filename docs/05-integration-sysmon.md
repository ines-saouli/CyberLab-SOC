
# Intégration de Sysmon à Wazuh

## 1. Objectif

Enrichir la collecte des événements Windows afin de disposer d'informations détaillées sur les activités système et de faciliter les investigations de sécurité.

## 2. Architecture de collecte

```mermaid
flowchart LR
    WIN["WIN-CLIENT01"] --> SYSMON["Sysmon"]
    SYSMON --> LOGS["Windows Event Logs"]
    LOGS --> AGENT["Wazuh Agent"]
    AGENT --> MANAGER["Wazuh Manager"]
    MANAGER --> INDEXER["Wazuh Indexer"]
    INDEXER --> DASHBOARD["Wazuh Dashboard"]
```

## 3. Installation de Sysmon

Sysmon est un outil Microsoft Sysinternals permettant de journaliser les activités système, notamment les créations de processus, les connexions réseau et les modifications de fichiers, selon sa configuration.

L'installation a été réalisée sur WIN-CLIENT01 depuis PowerShell avec les droits administrateur.

```powershell
cd C:\Sysmon
.\Sysmon64.exe -accepteula -i
```

La configuration par défaut est utilisée pour cette première phase.

### Vérification du service

```powershell
Get-Service Sysmon64
```

Résultat : Running.

### Vérification des événements locaux

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

Les événements de création et d'arrêt de processus ont été observés.

## 4. Configuration de l'agent Wazuh

Le fichier de configuration de l'agent Windows se trouve à l'emplacement suivant :

`C:\Program Files (x86)\ossec-agent\ossec.conf`

Une sauvegarde du fichier a été réalisée avant modification.

```powershell
Copy-Item ossec.conf ossec.conf.bak
```

Le bloc suivant a été ajouté à la configuration :

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Cette configuration permet à l'agent Wazuh de collecter les événements du journal Sysmon.

### Redémarrage de l'agent

```powershell
Restart-Service -Name WazuhSvc
Get-Service -Name WazuhSvc
```

## 5. Génération d'un événement de test

La commande suivante a été exécutée volontairement sur WIN-CLIENT01 :

```powershell
whoami.exe
```

Deux événements associés au processus ont été observés :

| Event ID | Description |
|---|---|
| 1 | Création du processus |
| 5 | Arrêt du processus |

## 6. Recherche dans le SIEM

Depuis Explore > Discover, la requête DQL suivante a permis d'isoler l'événement de création du processus :

```text
event.dataset: "sysmon" AND process.name: "whoami.exe" AND event.code: "1"
```

![Événement Sysmon collecté dans Wazuh](../screenshots/08-sysmon-events-wazuh.png)

## 7. Première investigation SOC

### Informations collectées

| Indicateur | Valeur |
|---|---|
| Date | 29 décembre 2026 |
| Machine | WIN-CLIENT01 |
| Source | Sysmon |
| Event ID | 1 |
| Processus | whoami.exe |
| Chemin | C:\Windows\System32\whoami.exe |
| Processus parent | powershell.exe |
| Utilisateur | soc-user |
| PID | 6336 |
| Action | started |

Le hash SHA-256 de l'exécutable a également été identifié dans les données de l'événement.

### Arbre de processus

```mermaid
flowchart TD
    USER["soc-user"]
    PS["powershell.exe"]
    PROC["whoami.exe - PID 6336"]

    USER --> PS
    PS --> PROC
```

### Analyse MITRE ATT&CK

| Élément | Classification potentielle |
|---|---|
| Tactique | Discovery - TA0007 |
| Technique | System Owner/User Discovery - T1033 |

La commande whoami peut être utilisée par un attaquant afin d'identifier le compte avec lequel il opère. Cependant, son exécution seule ne constitue pas une preuve de compromission.

### Qualification

Activité légitime dans le contexte du laboratoire.

La commande a été exécutée volontairement afin de valider la chaîne de collecte.

Dans un environnement professionnel, une investigation complémentaire serait nécessaire pour vérifier :

- L'identité et la légitimité de l'utilisateur.
- Le processus parent.
- La ligne de commande.
- Les événements d'authentification.
- Les activités précédentes et suivantes.
- Le contexte opérationnel.

## 8. Résultats de validation

| Test | Résultat |
|---|---|
| Installation de Sysmon | Réussi |
| Génération des événements locaux | Réussi |
| Intégration à Wazuh | Réussi |
| Collecte des événements | Réussi |
| Recherche DQL | Réussi |
| Analyse d'un événement | Réussi |
| Création d'une règle de détection | À venir |

## 9. Compétences acquises

- Journalisation avancée Windows.
- Configuration de la collecte de logs.
- Manipulation de fichiers XML.
- Recherche d'événements avec DQL.
- Analyse des arbres de processus.
- Identification des indicateurs techniques.
- Qualification d'une activité de sécurité.
- Classification MITRE ATT&CK.

## 10. Axes d'amélioration

- Personnalisation de la configuration Sysmon.
- Collecte des connexions réseau.
- Création de règles de détection.
- Corrélation de plusieurs événements.
- Investigation de scénarios d'attaque simulés.

## Sources

- [Microsoft Sysinternals - Sysmon](https://learn.microsoft.com/fr-fr/sysinternals/downloads/sysmon)
- [Documentation Wazuh](https://documentation.wazuh.com/)
- [MITRE ATT&CK - T1033](https://attack.mitre.org/techniques/T1033/)

---

[Retour à la présentation du projet](../README.md)
