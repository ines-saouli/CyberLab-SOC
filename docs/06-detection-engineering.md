
# Detection Engineering — System Discovery

## 1. Objectif

Concevoir, déployer et valider une règle de détection personnalisée permettant d'identifier l'exécution de commandes de découverte système sur un endpoint Windows.

Cette expérimentation s'inscrit dans une démarche de Detection Engineering et de Detection Tuning.

## 2. Environnement technique

| Composant | Configuration |
|---|---|
| SIEM/XDR | Wazuh 5.0.0 |
| Endpoint | WIN-CLIENT01 |
| Source des événements | Sysmon |
| Format de la règle | Sigma / YAML |
| Intégration | cyberlab_detection |
| Detector | cyberlab_discovery_detector |
| Sévérité | Low |
| Statut | Experimental |

## 3. Scénario de détection

Les commandes de découverte système peuvent être utilisées par un attaquant pour obtenir des informations sur son environnement après une compromission.

| Processus | Fonction | Technique MITRE ATT&CK |
|---|---|---|
| whoami.exe | Identification de l'utilisateur | T1033 |
| hostname.exe | Identification de la machine | T1082 |
| ipconfig.exe | Identification de la configuration réseau | T1016 |

Tactique associée : Discovery (TA0007).

Ces commandes possèdent également des usages légitimes. Leur exécution seule ne permet donc pas de conclure à une compromission.

## 4. Logique de détection

```mermaid
flowchart TD
    A["Événement Sysmon"] --> B{"Event ID = 1 ?"}
    B -->|Non| E["Aucune détection"]
    B -->|Oui| C{"Processus ciblé ?"}
    C -->|Non| E
    C -->|Oui| D["Finding - Low"]

    classDef detected fill:#166534,color:#fff
    classDef ignored fill:#334155,color:#fff

    class D detected
    class E ignored
```

La règle vérifie simultanément :

- La provenance de l'événement : Sysmon.
- Le type d'événement : création de processus.
- Le nom du processus : whoami, hostname ou ipconfig.

La sévérité Low a été choisie afin de tenir compte des nombreux usages légitimes de ces commandes.

## 5. Règle Sigma

[Consulter la règle Sigma complète](../rules/system-discovery.yml)

La règle est écrite au format YAML avec les extensions spécifiques à Wazuh 5.0.

## 6. Déploiement de la règle

Une intégration personnalisée nommée `cyberlab_detection` a été créée dans Wazuh.

La règle a ensuite été promue selon le cycle suivant :

```mermaid
flowchart LR
    A["Draft"] --> B["Test"]
    B --> C["Custom"]
    C --> D["Detector"]
    D --> E["Findings"]
```

### Configuration du Detector

| Paramètre | Valeur |
|---|---|
| Nom | cyberlab_discovery_detector |
| Source | wazuh-events-v5-system-activity |
| Espace | Custom |
| Intégration | cyberlab_detection |
| Fréquence | 1 minute |

## 7. Recette de détection

Les commandes suivantes ont été exécutées dans le laboratoire :

```powershell
whoami.exe
hostname.exe
ipconfig.exe
notepad.exe
```

| Test | Résultat attendu | Résultat observé |
|---|---|---|
| whoami.exe | Finding | Réussi |
| ipconfig.exe | Finding | Réussi |
| hostname.exe | Finding | Réussi après correction |
| notepad.exe | Aucun finding associé à la règle | Aucun finding observé |

La présence de l'événement source Notepad dans Discover reste à confirmer pour compléter formellement le test négatif.

![Findings générés par la règle personnalisée](../screenshots/09-custom-rule-findings.png)

## 8. Detection Tuning — Correction d'un faux négatif

### Problème rencontré

La première version de la règle détectait whoami.exe et ipconfig.exe, mais ne générait pas de finding pour hostname.exe.

### Diagnostic

La journalisation locale a été vérifiée depuis PowerShell :

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 100 |
Where-Object { $_.Id -eq 1 -and $_.Message -match "hostname.exe" } |
Select-Object -First 1 -ExpandProperty Message
```

L'événement était bien présent dans Sysmon et dans Wazuh.

Le nom du processus était cependant enregistré sous la forme :

`HOSTNAME.EXE`

La règle initiale recherchait uniquement :

`hostname.exe`

### Correction

Les variantes de casse ont été ajoutées à la règle Sigma.

Après promotion de la nouvelle version et répétition du test, le processus HOSTNAME.EXE a été détecté.

### Résultat

Le faux négatif observé a été corrigé.

Une amélioration future consistera à rendre la comparaison indépendante de la casse afin de couvrir toutes les variantes possibles.

## 9. Intégration MITRE ATT&CK

Le mapping suivant a été configuré dans une version expérimentale de la règle :

| Tactique | Technique |
|---|---|
| TA0007 - Discovery | T1033 - System Owner/User Discovery |
| TA0007 - Discovery | T1082 - System Information Discovery |
| TA0007 - Discovery | T1016 - System Network Configuration Discovery |

![Configuration expérimentale du mapping MITRE ATT&CK](../screenshots/10-custom-rule-mitre-mapping.png)

Ces techniques représentent le périmètre global de la règle. Elles ne sont pas nécessairement toutes associées à chaque événement individuel.

### Dysfonctionnement rencontré

Après l'ajout du bloc MITRE ATT&CK et sa promotion dans l'espace Custom, aucun nouveau finding n'a été observé.

Les vérifications suivantes ont été réalisées :

- Vérification de la journalisation Sysmon.
- Vérification de la collecte dans Discover.
- Vérification de l'état du Detector.
- Redémarrage du Detector.
- Génération de nouveaux événements de test.

La collecte des événements restait fonctionnelle.

### Rollback

Le bloc MITRE ATT&CK expérimental a été retiré afin de restaurer la dernière version fonctionnelle.

Après promotion et réalisation d'un nouveau test, les findings ont de nouveau été générés.

### Conclusion

Le dysfonctionnement est associé à la dernière modification, mais sa cause technique exacte n'a pas encore été établie.

La version fonctionnelle est conservée. Le mapping natif MITRE ATT&CK reste un axe d'investigation.

## 10. Qualification SOC

L'exécution des commandes a été réalisée volontairement dans le cadre du laboratoire.

Les findings correspondent à des activités de test légitimes.

Dans un environnement professionnel, une investigation complémentaire serait nécessaire pour identifier une éventuelle utilisation malveillante de ces commandes.

## 11. Compétences mobilisées

- Création de règles Sigma.
- Detection Engineering.
- Detection Tuning.
- Configuration de detectors.
- Tests positifs et négatifs.
- Identification et correction d'un faux négatif.
- Troubleshooting d'une chaîne de détection.
- Gestion du cycle de déploiement.
- Rollback de configuration.
- Classification MITRE ATT&CK.

## 12. Axes d'amélioration

- Comparaison indépendante de la casse.
- Détections distinctes par technique MITRE ATT&CK.
- Résolution du problème de mapping natif.
- Corrélation de plusieurs événements rapprochés.
- Réduction des faux positifs.
- Enrichissement du contexte d'investigation.

---

[Retour à la présentation du projet](../README.md)
