
# Déploiement des agents Wazuh

## 1. Objectif
 
Connecter les endpoints du laboratoire au serveur central Wazuh afin de permettre la remontée et l'analyse des événements de sécurité.

## 2. Agent Windows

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

```powershell
ipconfig
ping 192.168.50.10
```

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

La validation de la collecte des différents événements de sécurité fera l'objet de tests complémentaires.

## 4. Agent Linux

Déploiement prévu lors d'une prochaine phase du projet.

| Paramètre | Valeur cible |
|---|---|
| Hostname | LINUX-SRV01 |
| Système | Ubuntu Server |
| Adresse IP | 192.168.50.30 |
| Statut | À déployer |

## 5. Prochaines étapes

- [x] Installation du client Windows.
- [x] Configuration réseau.
- [x] Installation de l'agent Windows.
- [x] Validation du statut Active.
- [ ] Installation de Sysmon.
- [ ] Configuration de la collecte des journaux Windows.
- [ ] Déploiement de l'agent Linux.
- [ ] Tests de détection.

## 6. Compétences mobilisées

- Administration Windows.
- Configuration réseau statique.
- Déploiement d'un agent de sécurité.
- Enrôlement d'un endpoint.
- Validation de la communication agent-serveur.

---

[Retour à la présentation du projet](../README.md)
