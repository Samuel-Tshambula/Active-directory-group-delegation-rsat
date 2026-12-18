# 04. Tests et résultats

Tous les tests se font sur `CLIENT1-AD01`, depuis la session du technicien du support (`PIlunga`, membre de `GRP-Helpdesk`).

## 1. Connexion avec le compte du support

Ouverture de session avec le compte du technicien, membre du groupe `GRP-Helpdesk`. Les commandes `whoami` et `whoami /groups` permettent de vérifier le compte connecté et les groupes de la session.

## 2. Ouvrir la console Active Directory depuis le poste client

Ouverture de `dsa.msc` depuis la session du technicien, grâce à RSAT.

![dsa.msc ouvert depuis le client](../screenshots/16-dsa-ouvert-depuis-client.png)

## 3. Déblocage d'un compte verrouillé

Un compte de test est verrouillé. Le technicien consulte l'information dans sa console, puis déverrouille le compte.

![Compte verrouillé](../screenshots/17-compte-verrouille-test.png)

![Information de verrouillage vue depuis la console du support](../screenshots/18-compte-bloque-info-dsa-support.png)

![Déverrouillage depuis la console du support](../screenshots/19-deverrouiller-depuis-dsa-support.png)

## 4. Réinitialisation du mot de passe

Depuis la session du support, réinitialisation du mot de passe de `MKabeya`, avec changement obligatoire à la prochaine ouverture de session.

![Réinitialisation du mot de passe depuis le support](../screenshots/20-reinitialiser-mdp-depuis-support.png)

## 5. Test de moindre privilège : création d'utilisateur

Le technicien ne peut pas créer d'utilisateur dans l'annuaire : le bouton **Nouveau** n'apparaît pas.

![Pas de bouton Nouveau pour créer un utilisateur](../screenshots/21-pas-de-bouton-nouveau-utilisateur.png)

## 6. Test de moindre privilège : hors de l'OU RH

Le technicien ne peut pas administrer les comptes situés en dehors de l'OU RH. Tentative de réinitialisation du mot de passe d'un compte d'un autre département : la modification est refusée.

![Modification du mot de passe refusée hors de l'OU RH](../screenshots/22-modification-mdp-refusee-hors-ou.png)

## Résultats

| Test | Résultat attendu | Résultat |
|---|---|---|
| Ouvrir `dsa.msc` depuis le poste du support | Console disponible grâce à RSAT | Réussi |
| Déverrouiller un compte de l'OU RH | Autorisé | Réussi |
| Réinitialiser le mot de passe de `MKabeya` | Autorisé | Réussi |
| Créer un utilisateur | Refusé | Refusé (pas de bouton Nouveau) |
| Réinitialiser un mot de passe hors de l'OU RH | Refusé | Refusé |

## Commandes utiles

| Commande | Utilité |
|---|---|
| `whoami` | Identifier le compte actuellement connecté |
| `whoami /groups` | Afficher les groupes de sécurité auxquels appartient la session |
| `dsa.msc` | Ouvrir la console Utilisateurs et ordinateurs Active Directory |
| `sysdm.cpl` | Ouvrir les propriétés système pour modifier le nom du poste ou son appartenance au domaine |

---

Précédent : [03. Installation de RSAT](03-installation-rsat.md) · [Retour au README](../README.md)
