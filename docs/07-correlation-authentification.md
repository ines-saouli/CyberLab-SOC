# Détection et corrélation des échecs d'authentification

## 1. Objectif

Mettre en place un mécanisme de corrélation permettant
d'identifier des tentatives répétées d'authentification
échouées sur un endpoint Windows.

Contrairement à une détection individuelle, cette approche
s'appuie sur l'analyse de plusieurs événements dans une
fenêtre temporelle définie.

## 2. Environnement technique

| Composant | Configuration |
|---|---|
| SIEM/XDR | Wazuh 5.0.0 |
| Endpoint | WIN-CLIENT01 |
| Système | Windows 11 |
| Source | Windows Security Logs |
| Event ID | 4625 |
| Langage de requête | OpenSearch DSL |
| Langage du trigger | Painless |
| Index | wazuh-findings-v5-* |

## 3. Analyse des événements

Les événements Windows 4625 correspondent aux échecs
d'authentification.

Les champs suivants ont été analysés :

| Champ | Utilité |
|---|---|
| event.code | Identification de l'événement |
| event.action | Type d'action |
| event.outcome | Résultat de l'authentification |
| user.name | Utilisateur associé à l'action |
| user.target.name | Compte ciblé |
| source.ip | Adresse IP source |
| wazuh.agent.name | Endpoint supervisé |
| @timestamp | Horodatage |

Un échec d'authentification isolé ne constitue pas une
preuve de compromission.

## 4. Configuration du monitor

Un Per Bucket Monitor a été créé afin de regrouper les
findings selon la machine et le compte utilisateur ciblé.

| Paramètre | Valeur |
|---|---|
| Monitor | CyberLab - Multiple Authentication Failures |
| Trigger | CyberLab - Potential Brute Force |
| Fréquence d'exécution | 1 minute |
| Fenêtre d'analyse | 5 minutes |
| Seuil | 5 findings ou plus |
| Sévérité | 3 - Medium |
| Réponse automatique | Aucune |

La configuration du monitor est disponible ici :

[Configuration JSON du monitor](../rules/authentication-correlation-monitor.json)

![Configuration du monitor](../screenshots/11-authentication-correlation-monitor.png)

## 5. Detection Tuning et dépannage

La fenêtre temporelle initiale était configurée à
60 secondes.

Lors des premiers tests, les événements remontaient
correctement dans Threat Hunting, mais aucune alerte
de corrélation n'était générée.

Une démarche de dépannage a été mise en place :

- Vérification des événements collectés.
- Validation de la requête OpenSearch DSL.
- Vérification des champs utilisés pour l'agrégation.
- Analyse des résultats de la requête.
- Élargissement de la fenêtre temporelle à 5 minutes.
- Exécution manuelle du monitor via l'API OpenSearch.
- Analyse des résultats du trigger en mode dry run.

Les délais de remontée des findings et la fenêtre
temporelle initiale ont été identifiés comme des
hypothèses expliquant l'absence de déclenchement.

Après ajustement, le déclenchement automatique de
l'alerte a été observé.

## 6. Tests de validation

Les tests ont été réalisés dans un environnement
de laboratoire autorisé, avec un compte fictif.

| Test | Tentatives | Alerte observée | Résultat |
|---|---:|---|---|
| Test négatif | 4 | Non | PASS |
| Test positif au seuil exact | 5 | Oui | PASS |
| Test positif initial | 10 | Oui | PASS |

![Première alerte](../screenshots/12-brute-force-alert-triggered.png)

![Validation du seuil](../screenshots/13-brute-force-threshold-validation.png)

## 7. MITRE ATT&CK

- Tactique : Credential Access (TA0006)
- Technique associée : Brute Force (T1110)

Cette classification est une association analytique.
Elle ne constitue pas une confirmation de compromission
ni un mapping natif validé dans Wazuh.

## 8. Limites et améliorations

- Risque de faux positifs lors d'erreurs légitimes.
- Seuil et fenêtre temporelle à adapter en production.
- Vérification des éventuels doublons.
- Prise en compte du domaine du compte ciblé.
- Corrélation future avec les authentifications réussies.
- Enrichissement avec le type de connexion et l'adresse IP.

## 9. Compétences acquises

- Analyse des journaux de sécurité Windows.
- Threat Hunting.
- OpenSearch Query DSL.
- Agrégation et corrélation d'événements.
- Création de monitors et triggers personnalisés.
- Utilisation de scripts Painless.
- Detection Tuning.
- Débogage via l'API OpenSearch.
- Validation des tests positifs et négatifs.
