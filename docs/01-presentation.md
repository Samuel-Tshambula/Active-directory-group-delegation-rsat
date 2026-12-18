# 01. Présentation du LAB

## Contexte

Dans le [LAB 01](https://github.com/Samuel-Tshambula/active-directory-account-lockout-delegation), le déblocage et la réinitialisation de mots de passe avaient été délégués directement à un utilisateur du support IT sur l'OU RH.

Ce LAB reprend le même environnement et améliore la délégation :

- les droits sont attribués à un **groupe de sécurité** (`GRP-Helpdesk`) et non plus à un utilisateur ;
- le technicien utilise **son propre poste** avec les outils **RSAT**, sans intervenir sur le contrôleur de domaine.

## Objectif

Déléguer le déblocage et la réinitialisation de mots de passe à un groupe, et les exécuter depuis le poste du support IT avec RSAT.

## Pourquoi déléguer à un groupe

Quand les droits sont attribués à un groupe, l'arrivée ou le départ d'un technicien se gère en modifiant les membres du groupe, sans retoucher les permissions de l'OU. Les droits restent au même endroit et sont plus faciles à contrôler.

## Environnement

| Élément | Valeur |
|---|---|
| Domaine | `wazi.lan` |
| Contrôleur de domaine | `SRV-AD01` |
| Poste client | `CLIENT1-AD01` (Windows 10, avec RSAT) |
| OU concernée | `RH` (dans `WAZI BANK`) |
| Groupe | `GRP-Helpdesk` |
| Technicien du support | `PIlunga`, membre de `GRP-Helpdesk` |
| Utilisateur de test | `MKabeya` (OU RH) |

Outils et versions : Windows Server 2016 / 2022, Windows 10 (client), console ADUC, GPMC, RSAT.

## Droits délégués à GRP-Helpdesk sur l'OU RH

| Droit | Détail |
|---|---|
| Réinitialiser les mots de passe | Avec changement obligatoire à la prochaine ouverture de session |
| Déverrouiller les comptes | Lecture et écriture de l'attribut `lockoutTime`, sur les objets Utilisateur uniquement |

Aucun autre droit n'est accordé : c'est le principe du moindre privilège.

---

Suite : [02. Groupe et délégation](02-groupe-et-delegation.md)
