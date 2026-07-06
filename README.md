# 🔐 OSSI — Open Source Security Infrastructure

> Une infrastructure de sécurité réseau 100 % open source, pensée pour les PME multi-sites qui ne peuvent pas se payer une solution propriétaire.

Projet réalisé dans le cadre du Mastercamp EFREI Paris, en réponse à l'appel d'offres **« Réseaux et sécurité »**.

---

## 🎯 Contexte

La cybersécurité reste hors de portée de trop de PME :

- **48 %** des victimes de rançongiciel recensées par l'ANSSI sont des PME, TPE et ETI *(ANSSI, Panorama de la cybermenace 2025)*
- **67 %** des entreprises françaises ont subi au moins une cyberattaque en 2024 *(Rapport Hiscox, Cyber Readiness 2024)*
- **77 %** des TPE-PME consacrent moins de 2 000 €/an à leur sécurité informatique *(Baromètre Cybermalveillance.gouv.fr / OpinionWay, 2025)*

**OSSI** répond à ce constat avec une solution aussi efficace que les offres propriétaires (Fortinet, Cisco Meraki, Palo Alto), sans coût de licence ni dépendance à un éditeur.

## 👤 Cas d'usage

Solution conçue et démontrée sur le cas d'**ARCADIA Ingénierie** : une PME de 38 collaborateurs, répartie sur 2 sites (Lyon / Grenoble), avec 15 ingénieurs travaillant sur chantier et se connectant depuis des réseaux wifi publics non maîtrisés.

## 🏗️ Architecture

Le parcours d'un collaborateur, du chantier jusqu'à ses documents de travail :

```
1. Il se connecte   → Tunnel chiffré, quel que soit le wifi utilisé
2. Il est filtré    → Pare-feu qui bloque ce qui n'est pas autorisé
3. Il est surveillé → Détection et blocage automatique des intrusions
4. On supervise     → Tableau de bord clair sur ce qui se passe sur le réseau
```

> 📌 Schéma d'architecture détaillé : à ajouter dans `/docs`

## 🛠️ Stack technique

| Fonction | Outil | Rôle |
|---|---|---|
| Pare-feu & segmentation | **pfSense** | Zones, NAT, règles de filtrage |
| VPN site-à-site | **IPSec** | Interconnexion chiffrée entre sites |
| VPN d'accès distant | **OpenVPN** | Connexion sécurisée des collaborateurs mobiles |
| IDS/IPS | **Suricata** | Détection et blocage des intrusions |
| Analyse du trafic | **ntopng** | Supervision et visibilité réseau |
| Gestion des clés | **PKI (Easy-RSA)** | Émission et gestion des certificats |

## ✨ Points clés

- **Accessible** — aucun coût de licence, budget maîtrisé quelle que soit la taille de l'entreprise
- **Cohérente** — des briques open source choisies et intégrées, pas assemblées au hasard
- **Efficace** — filtrage, chiffrement, détection et supervision réels
- **Accompagnée** — installation, maintenance et hotline assurées par l'équipe

## 📊 Comparatif (coût sur 3 ans, 2 sites / 38 utilisateurs)

| Solution | Coût sur 3 ans* |
|---|---|
| Fortinet FortiGate 100F | ≈ 13 100 € |
| Cisco Meraki MX | ≈ 12 000 € |
| Palo Alto PA-440 | ≈ 30 200 € |
| **OSSI** | **≈ 9 300 €** |

*Estimations, grilles tarifaires publiques, hors remises volume.*

## 🚀 Déploiement

> 📌 À compléter : prérequis matériels, procédure d'installation pas à pas, scripts d'automatisation utilisés.

## 📁 Structure du dépôt

```
├── docs/           # Rapport, schémas d'architecture, support de soutenance
├── config/         # Fichiers de configuration (pfSense, Suricata, OpenVPN/IPSec)
├── scripts/        # Scripts d'automatisation (PKI, déploiement)
└── README.md
```

## 👥 Équipe

| Nom | Rôle |
|---|---|
| Meledj LASME | Chef de projet |
| Ghali KADIRI | Besoins utilisateurs |
| Eléonore GUELLUY | Solution technique |
| Kevin JIANG | Communication |
| Naelle IBOHN MANDJOMBE | Qualité & Risques |

## 📄 Documentation

Le rapport complet du projet est disponible dans `/docs`.

---

*Projet Mastercamp — EFREI Paris, 2025-2026*
