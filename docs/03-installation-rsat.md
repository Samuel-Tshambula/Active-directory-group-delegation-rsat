# 03. Installation de RSAT

RSAT (Remote Server Administration Tools) regroupe les outils d'administration à distance de Windows Server. Installé sur le poste du technicien, il permet d'utiliser la console Active Directory (`dsa.msc`) depuis `CLIENT1-AD01`, sans passer par le contrôleur de domaine.

L'installation se fait sur `CLIENT1-AD01`, depuis une session avec un compte local.

## Étapes

1. **Paramètres, Applications, Fonctionnalités facultatives**.

   ![Fonctionnalités facultatives](../screenshots/12-rsat-fonctionnalites-facultatives.png)

2. Clic sur **Ajouter une fonctionnalité**.

   ![Ajouter une fonctionnalité](../screenshots/13-rsat-ajouter-fonctionnalite.png)

3. Sélection de **RSAT : Outils AD DS et AD LDS**.

   ![Sélection de RSAT AD DS et AD LDS](../screenshots/14-rsat-selection-adds-adlds.png)

4. RSAT est installé.

   ![RSAT installé](../screenshots/15-rsat-installe.png)

RSAT est installé sur le **poste**, et non pour un seul utilisateur : tous les comptes autorisés qui ouvrent une session sur ce poste peuvent l'utiliser.

## Problème rencontré

**Échec de l'installation de RSAT sur le poste du support IT.**

- **Constat :** Windows affichait un message d'échec lors de l'installation.
- **Ce que j'ai appris :** RSAT est une fonctionnalité facultative de Windows qui peut nécessiter un téléchargement via Windows Update. Une connexion Internet est généralement nécessaire.

- **Résolution :** connexion du poste à Internet, puis nouvelle installation. RSAT s'est installé correctement (voir la capture finale ci-dessus).

---

Précédent : [02. Groupe et délégation](02-groupe-et-delegation.md) · Suite : [04. Tests et résultats](04-tests-et-resultats.md)
