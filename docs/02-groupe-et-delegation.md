# 02. Groupe et délégation

Toutes les étapes de ce document se font sur `SRV-AD01`, dans la console **Utilisateurs et ordinateurs Active Directory** (`dsa.msc`).

## 1. Créer le groupe GRP-Helpdesk

Création du groupe de sécurité `GRP-Helpdesk`. Le compte du technicien du support (`PIlunga`) en est membre.

![Groupe GRP-Helpdesk (1/2)](../screenshots/01-groupe-grp-helpdesk.png)

![Groupe GRP-Helpdesk (2/2)](../screenshots/02-groupe-grp-helpdesk-suite.png)

## 2. Retirer l'ancienne délégation sur l'OU RH

Dans le LAB 01, les droits avaient été donnés directement à l'utilisateur `PIlunga`. Il faut les retirer, sinon les tests suivants ne prouveraient rien.

1. Clic droit sur l'OU **RH**, puis **Propriétés**.

   ![Clic droit sur l'OU RH](../screenshots/03-clic-droit-ou-rh-proprietes.png)

2. Dans la fenêtre **Paramètres de sécurité avancés pour RH**, sélection des **trois entrées** au nom de `PIlunga`, puis suppression. Une délégation crée plusieurs entrées d'autorisation dans l'OU : ici, trois entrées.

   ![Suppression des trois entrées de PIlunga](../screenshots/04-supprimer-delegation-pilunga.png)

3. Vérification : plus aucune entrée au nom de `PIlunga`.

   ![Ancienne délégation retirée](../screenshots/05-ancienne-delegation-retiree.png)

## 3. Déléguer la réinitialisation de mot de passe au groupe

Clic droit sur l'OU **RH**, **Délégation de contrôle**, puis ajout du groupe `GRP-Helpdesk` (et non d'un utilisateur). Tâche déléguée : réinitialiser les mots de passe utilisateur et forcer le changement de mot de passe à la prochaine ouverture de session.

![Ajout du groupe GRP-Helpdesk](../screenshots/06-ajout-grp-helpdesk.png)

![Tâche déléguée : réinitialiser les mots de passe](../screenshots/07-delegation-reinitialiser-mdp.png)

## 4. Déléguer le déblocage de comptes au groupe

Deuxième délégation sur l'OU **RH**, pour le groupe `GRP-Helpdesk`.

1. **Créer une tâche personnalisée à déléguer**.

   ![Tâche personnalisée](../screenshots/08-tache-personnalisee.png)

2. **Seulement les objets suivants du dossier**, avec **Objets Utilisateur**.

   ![Objets utilisateur](../screenshots/09-objets-utilisateur.png)

3. Autorisations **Spécifiques aux propriétés** : **Lire lockoutTime** et **Écrire lockoutTime**.

   ![lockoutTime lecture et écriture](../screenshots/10-lockouttime-lecture-ecriture.png)

4. L'autorisation est accordée au groupe `GRP-Helpdesk`.

   ![Autorisation accordée au groupe](../screenshots/11-autorisation-accordee-grp-helpdesk.png)

---

Précédent : [01. Présentation](01-presentation.md) · Suite : [03. Installation de RSAT](03-installation-rsat.md)
