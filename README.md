# Délégation par groupe et administration à distance avec RSAT dans Active Directory

Projet pratique réalisé dans un laboratoire Windows Server avec Active Directory Domain Services.

Ce projet couvre la délégation du déblocage de comptes et de la réinitialisation de mots de passe à un groupe de sécurité (`GRP-Helpdesk`), puis leur exécution depuis le poste du support IT grâce aux outils RSAT, selon le principe du moindre privilège.

> Toutes les machines, comptes et données présents dans ce projet sont fictifs.

📅 LAB 02 : 17/12/2026. Suite du [LAB 01 : gestion des verrouillages de comptes](https://github.com/Samuel-Tshambula/active-directory-account-lockout-delegation).

## Objectif

Déléguer le déblocage et la réinitialisation de mots de passe à un groupe, et les exécuter depuis le poste du support IT avec RSAT, sans donner de droits d'administrateur du domaine.

## Compétences démontrées

- Création d'un groupe de sécurité et attribution des droits au groupe plutôt qu'à chaque utilisateur
- Suppression d'une délégation existante dans les paramètres de sécurité avancés d'une OU
- Délégation de contrôle : réinitialisation des mots de passe et déverrouillage de comptes (`lockoutTime`)
- Installation de RSAT sur un poste client Windows 10
- Administration d'Active Directory depuis le poste du support
- Vérification du principe du moindre privilège (tests de refus)
- Documentation technique

## Environnement

| Élément | Valeur |
|---|---|
| Domaine | `wazi.lan` |
| Contrôleur de domaine | `SRV-AD01` (Windows Server 2016 / 2022) |
| Poste client | `CLIENT1-AD01` (Windows 10, avec RSAT) |
| OU concernée | `RH` (dans `WAZI BANK`) |
| Groupe | `GRP-Helpdesk` |
| Comptes de test | `PIlunga` (technicien du support, membre du groupe), `MKabeya` (utilisateur RH) |

**Outils utilisés :** console ADUC (`dsa.msc`), GPMC, RSAT.

La procédure est identique sous Windows Server 2016 et Windows Server 2022.

## Documentation

| Document | Contenu |
|---|---|
| [01. Présentation](docs/01-presentation.md) | Contexte, principe et droits délégués |
| [02. Groupe et délégation](docs/02-groupe-et-delegation.md) | Création du groupe, retrait de l'ancienne délégation, délégation au groupe |
| [03. Installation de RSAT](docs/03-installation-rsat.md) | Installation sur le poste client et problème rencontré |
| [04. Tests et résultats](docs/04-tests-et-resultats.md) | Déblocage, réinitialisation et tests de moindre privilège |

## Structure du dépôt

```
active-directory-group-delegation-rsat/
├── README.md
├── docs/
│   ├── 01-presentation.md
│   ├── 02-groupe-et-delegation.md
│   ├── 03-installation-rsat.md
│   └── 04-tests-et-resultats.md
└── screenshots/
```

## Problème rencontré

L'installation de RSAT a d'abord échoué sur le poste du support IT. RSAT est une fonctionnalité facultative de Windows qui peut nécessiter un téléchargement via Windows Update : une connexion Internet est généralement nécessaire. Après connexion du poste à Internet, l'installation a réussi. Détails dans [03. Installation de RSAT](docs/03-installation-rsat.md).

## Ce que j'ai appris

- Pourquoi il est préférable d'attribuer les permissions à un groupe plutôt qu'à chaque utilisateur individuellement.
- Il est possible de déléguer certaines tâches sans donner les droits d'administrateur du domaine.
- `lockoutTime` est un attribut important d'Active Directory, utilisé dans les mécanismes de verrouillage des comptes : sa gestion permet de déverrouiller un compte.
- RSAT s'installe sur le poste, pas uniquement pour un utilisateur.
- Principe du moindre privilège : éviter de donner trop de privilèges aux techniciens.
