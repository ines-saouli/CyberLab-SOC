
# Architecture réseau du CyberLab-SOC

## 1. Objectif

L'objectif de cette architecture est de mettre en place un environnement virtualisé permettant la centralisation et l'analyse des événements de sécurité provenant de plusieurs systèmes d'exploitation.

Le laboratoire est conçu pour permettre des simulations d'incidents dans un environnement contrôlé, sans exposer directement les machines virtuelles au réseau domestique.

## 2. Architecture cible

```mermaid
flowchart TD
    INTERNET((Internet))
    NAT["VMnet8 - NAT temporaire"]
    HOST["PC hôte - Windows 10 Pro"]
    NET["VMnet2 - Host-only<br/>192.168.50.0/24"]

    INTERNET --- NAT
    HOST --- NET

    NAT -.-> SOC
    NAT -.-> WIN
    NAT -.-> LINUX

    NET --- SOC["SOC-SRV01<br/>192.168.50.10<br/>Wazuh"]
    NET --- WIN["WIN-CLIENT01<br/>192.168.50.20<br/>Windows 11"]
    NET --- LINUX["LINUX-SRV01<br/>192.168.50.30<br/>Ubuntu Server"]

    classDef soc fill:#166534,color:#fff,stroke:#22c55e
    classDef endpoint fill:#1e40af,color:#fff,stroke:#60a5fa
    classDef network fill:#334155,color:#fff,stroke:#94a3b8

    class SOC soc
    class WIN,LINUX endpoint
    class NET,NAT network
```

Les connexions NAT sont temporaires et réservées aux installations et aux mises à jour.

## 3. Configuration des réseaux virtuels

Deux types de réseaux sont utilisés dans VMware Workstation Pro.

| Réseau | Type | Adresse réseau | Fonction |
|---|---|---|---|
| VMnet2 | Host-only | 192.168.50.0/24 | Communications internes du laboratoire |
| VMnet8 | NAT | 192.168.233.0/24 | Accès temporaire à Internet |

### Configuration de VMnet2

- Type : Host-only
- Adresse réseau : 192.168.50.0
- Masque : 255.255.255.0
- Adaptateur réseau hôte : activé
- Serveur DHCP : désactivé

![Configuration VMnet2](../screenshots/01-network-vmnet2.png)

### Justification des choix techniques

Le mode Host-only permet de séparer le laboratoire du réseau physique tout en autorisant les communications entre les machines virtuelles et le PC hôte.

La désactivation du DHCP permet d'attribuer des adresses IP statiques aux équipements et de faciliter leur identification.

Le mode NAT permet temporairement aux machines virtuelles d'accéder à Internet sans être directement exposées sur le réseau physique.

## 4. Plan d'adressage IP

| Équipement | Adresse IP | Rôle | Statut |
|---|---|---|---|
| PC hôte | 192.168.50.1/24 | Administration | À vérifier |
| SOC-SRV01 | 192.168.50.10/24 | Serveur SIEM/XDR | Opérationnel |
| WIN-CLIENT01 | 192.168.50.20/24 | Endpoint Windows | En cours |
| LINUX-SRV01 | 192.168.50.30/24 | Endpoint Linux | Prévu |

### Caractéristiques du sous-réseau

| Paramètre | Valeur |
|---|---|
| Adresse réseau | 192.168.50.0 |
| CIDR | /24 |
| Masque | 255.255.255.0 |
| Première adresse utilisable | 192.168.50.1 |
| Dernière adresse utilisable | 192.168.50.254 |
| Adresse de broadcast | 192.168.50.255 |
| Nombre d'adresses utilisables | 254 |

## 5. Configuration réseau de SOC-SRV01

Le serveur Ubuntu dispose de deux interfaces réseau.

| Interface | Mode | Adresse IP | Attribution |
|---|---|---|---|
| ens33 | NAT | 192.168.233.129/24 | DHCP |
| ens34 | Host-only | 192.168.50.10/24 | Statique |

La passerelle par défaut est fournie par le réseau NAT.

Aucune passerelle supplémentaire n'est configurée sur l'interface Host-only afin d'éviter les conflits de routage.

![Configuration réseau Ubuntu](../screenshots/02-network-ubuntu.png)

## 6. Tests de connectivité

Les commandes suivantes ont été utilisées pour vérifier la configuration réseau :

```bash
ip -br a
ip route
ping -c 4 192.168.50.1
ping -c 4 8.8.8.8
ping -c 4 google.com
```

| Test | Résultat |
|---|---|
| Vérification des interfaces réseau | Conforme |
| Vérification du routage | Conforme |
| Accès Internet | Réussi |
| Résolution DNS | Réussie |
| Connexion SSH depuis le PC hôte | Réussie |
| Ping vers le PC hôte | Absence de réponse ICMP |

![Tests de connectivité](../screenshots/04-connectivity-tests.png)

### Analyse de l'absence de réponse ICMP

Le PC hôte ne répond pas aux requêtes ICMP envoyées depuis le serveur Ubuntu.

Une hypothèse est le filtrage des requêtes ICMP entrantes par le pare-feu Windows. La connexion SSH depuis le PC hôte vers le serveur est néanmoins fonctionnelle.

Le pare-feu Windows n'a pas été désactivé.

## 7. Mesures de sécurité

- Utilisation d'un réseau virtuel privé.
- Attribution d'adresses IP statiques.
- Absence d'exposition directe des machines sur le réseau physique.
- Conservation du pare-feu du système hôte.
- Utilisation temporaire du NAT pour les installations.
- Déconnexion des interfaces NAT avant les simulations d'incidents (prévue).

Le mode Host-only autorise les communications avec le PC hôte : il ne constitue donc pas une isolation absolue de celui-ci.

## 8. Compétences mobilisées

- Conception d'une architecture réseau.
- Adressage IPv4 et subnetting.
- Virtualisation réseau.
- Configuration des interfaces Linux.
- Compréhension du NAT et du DHCP.
- Analyse des tables de routage.
- Diagnostic des problèmes de connectivité.

---

[Retour à la présentation du projet](../README.md)
