# SOC-001 — Suspicion de force brute

## 1. Informations générales

| Information | Valeur |
|---|---|
| Référence | SOC-001 |
| Analyste | Ines Saouli |
| Date de détection | 29/12/2026 |
| Date d'investigation | 31/12/2026 |
| Alerte | CyberLab - Potential Brute Force |
| Endpoint | WIN-CLIENT01 |
| Sévérité initiale | Medium |
| Sévérité finale | Low |
| Qualification | Benign True Positive |
| Statut du ticket | Clôturé |
| Environnement | CyberLab-SOC |

## 2. Résumé exécutif

Une alerte de sécurité a été déclenchée à la suite de
plusieurs échecs d'authentification sur un endpoint Windows.

L'investigation a permis d'identifier cinq tentatives
d'authentification échouées en 8,57 secondes, concernant
un même compte utilisateur inexistant.

L'analyse croisée des journaux Windows Security et Sysmon
a permis d'associer cette activité à l'utilisation de
l'utilitaire Windows runas.exe.

Aucun élément de compromission n'a été identifié dans
le périmètre analysé.

L'activité correspond à une simulation autorisée réalisée
dans un environnement de laboratoire.

## 3. Origine de la détection

L'alerte a été générée par un monitor OpenSearch
personnalisé, configuré pour détecter au moins cinq
findings d'échec d'authentification concernant un même
compte sur un même endpoint en cinq minutes.

| Paramètre | Valeur |
|---|---|
| Event ID | 4625 |
| Seuil | 5 findings |
| Fenêtre temporelle | 5 minutes |
| Fréquence d'analyse | 1 minute |
| Sévérité | 3 - Medium |

![Alerte de corrélation](../screenshots/13-brute-force-threshold-validation.png)

[Configuration du monitor](../rules/authentication-correlation-monitor.json)

## 4. Indicateurs observés

| Indicateur | Valeur |
|---|---|
| Endpoint | WIN-CLIENT01 |
| Utilisateur associé | soc-user |
| Compte ciblé | soc-lab-test |
| Adresse IP source | ::1 |
| Type de connexion observé | 2 - Interactive |
| Processus rapporté | svchost.exe |
| Code d'erreur | 0xC0000064 |
| Nombre d'échecs | 5 |
| Durée | 8,57 secondes |

L'adresse IPv6 ::1 correspond à l'interface de boucle
locale.

Le code 0xC0000064 indique que le compte ciblé
n'existe pas.

![Échecs d'authentification](../screenshots/15-investigation-failed-logons.png)

## 5. Chronologie des événements

## 5. Chronologie des événements

Horodatages exprimés en heure française (CET, UTC+1).

| Heure | Événement | Description |
|---|---|---|
| 19:24:01 | 4624 | Authentification du compte Système |
| 19:25:59 | 4625 | Premier échec |
| 19:26:01 | 4625 | Deuxième échec |
| 19:26:03 | 4625 | Troisième échec |
| 19:26:05 | 4625 | Quatrième échec |
| 19:26:07 | 4625 | Cinquième échec |
| 19:28 | Alerte | Déclenchement du monitor |
| 19:32:04 | 4624 | Authentification du compte Système |
| 19:33:43 | 4624 | Authentification du compte Système |
| 19:37:21 | 4624 | Authentification du compte Système |

Les horodatages des événements proviennent du champ
event.start, afin de privilégier l'heure de génération
des événements Windows.

## 6. Analyse des authentifications réussies

Une recherche des événements Windows 4624 a été
effectuée entre 19h23 et 19h38.

Quatre authentifications réussies ont été identifiées.

Elles concernent le compte LocalSystem
(S-1-5-18) et le processus services.exe.

Aucune authentification réussie concernant le compte
soc-lab-test n'a été observée durant cette période.

L'absence d'authentification réussie ne permet cependant
pas, à elle seule, d'exclure toute compromission.

## 7. Analyse des processus avec Sysmon

Une recherche des événements Sysmon Event ID 1
a permis d'identifier cinq exécutions de runas.exe
sur la période étudiée.

### Processus analysé

| Champ | Valeur |
|---|---|
| Processus | runas.exe |
| Chemin | C:\Windows\System32\runas.exe |
| Processus parent | powershell.exe |
| Utilisateur | soc-user |
| PID de l'exécution analysée | 3512 |

### Ligne de commande

    "C:\WINDOWS\system32\runas.exe" /user:WIN-CLIENT01\soc-lab-test cmd.exe

### Arbre de processus reconstitué

    soc-user
    └── powershell.exe
        └── runas.exe
            ├── Tentative d'authentification
            └── cmd.exe (exécution demandée, non confirmée)

La commande tente d'exécuter cmd.exe sous une autre
identité utilisateur.

L'authentification du compte ciblé a échoué.

PowerShell et Runas sont des outils Windows légitimes.
Leur utilisation doit être évaluée selon le contexte
et les autres éléments de télémétrie disponibles.

![Analyse Sysmon](../screenshots/14-investigation-sysmon-runas.png)

## 8. Classification MITRE ATT&CK

| Catégorie | Référence |
|---|---|
| Tactique | TA0006 - Credential Access |
| Technique associée | T1110 - Brute Force |

Cette association décrit le comportement simulé.
Elle ne confirme pas une attaque réelle.

## 9. Évaluation de la criticité

| Critère | Évaluation |
|---|---|
| Compromission de compte démontrée | Non |
| Authentification réussie du compte ciblé | Non observée |
| Impact sur la confidentialité | Non identifié |
| Impact sur l'intégrité | Non identifié |
| Impact sur la disponibilité | Non identifié |
| Isolation de l'endpoint | Non justifiée |
| Criticité finale | Low |

## 10. Qualification finale

L'alerte est classée Benign True Positive.

Le mécanisme de détection a correctement identifié
le comportement attendu.

L'activité est néanmoins légitime, car elle correspond
à une simulation autorisée dans le laboratoire.

Aucune mesure de confinement n'est nécessaire dans
ce contexte.

## 11. Recommandations

Dans un environnement de production :

- Confirmer l'origine et l'autorisation de l'activité.
- Vérifier les activités associées au compte initiateur.
- Rechercher d'éventuelles anomalies supplémentaires.
- Maintenir une surveillance adaptée de l'endpoint.
- Corréler les échecs avec les authentifications réussies.
- Adapter les seuils au contexte opérationnel.

## 12. Limites de l'investigation

L'alerte historique n'était plus visible dans le module
Alerting lors de l'investigation.

Les données ont été retrouvées directement dans
OpenSearch et exploitées à l'aide de Dev Tools
et Discover.

La conservation de l'historique des alertes constitue
une piste d'amélioration du laboratoire.

Les conclusions restent limitées aux sources de
télémétrie et à la période analysées.

## 13. Compétences mobilisées

- Qualification des alertes SOC.
- Recherche et analyse des journaux Windows.
- Threat Hunting avec DQL.
- Requêtes OpenSearch DSL.
- Analyse de la télémétrie Sysmon.
- Corrélation de plusieurs sources de données.
- Reconstruction d'un arbre de processus.
- Construction d'une chronologie.
- Évaluation de la criticité.
- Classification MITRE ATT&CK.
- Rédaction d'un rapport d'investigation.
