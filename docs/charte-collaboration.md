# Charte de collaboration Git

**Projet :** devops-s1-abdoulaye-issa-bio  
**Version :** 1.0  
**Contexte :** Activité DevOps – Semaine 1

## 1. Objectif

Cette charte définit les règles de collaboration et de gestion du code source au sein du projet. Elle vise à garantir une organisation cohérente du travail, une meilleure traçabilité des modifications et une intégration maîtrisée des contributions.

## 2. Organisation des branches

Le projet utilise une stratégie de gestion des branches permettant de séparer le développement des fonctionnalités de la version principale.

Les branches suivantes sont utilisées :

- `main` : branche principale contenant uniquement les versions validées et stables du projet.
- `feature/nom-fonctionnalite` : branche dédiée au développement d'une nouvelle fonctionnalité.
- `fix/nom-correction` : branche destinée à la correction d'anomalies.
- `docs/nom-documentation` : branche consacrée aux modifications documentaires.
- `hotfix/nom-correction` : branche réservée aux corrections urgentes en production.

**Règles à respecter :**
- Ne jamais effectuer directement des modifications fonctionnelles sur `main`.
- Créer une branche spécifique avant chaque intervention.
- Utiliser des noms courts, explicites et en minuscules.
- Supprimer les branches temporaires après leur fusion, lorsque cela est approprié.

## 3. Convention des commits

Chaque commit doit représenter une modification cohérente, identifiable et facilement compréhensible.

La convention retenue est :

`type: description courte de la modification`

Types autorisés :

| Type | Utilisation |
|---|---|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction d'une anomalie |
| `docs` | Modification de la documentation |
| `refactor` | Réorganisation du code |
| `test` | Ajout ou modification de tests |
| `chore` | Maintenance et configuration |

**Exemples :**
- `docs: ajouter les règles de collaboration`
- `docs: préciser le processus de revue`
- `feat: ajouter le module d'authentification`
- `fix: corriger la validation du formulaire`

Les commits doivent être atomiques, avec un message décrivant précisément leur objectif.

## 4. Règles de revue du code

Toute modification destinée à être intégrée dans `main` doit faire l'objet d'une Pull Request.

La revue doit permettre de vérifier :

- La conformité de la modification avec les objectifs du projet.
- La lisibilité et la cohérence des fichiers modifiés.
- L'absence de modifications inutiles.
- La qualité des messages de commit.
- L'absence de données sensibles ou de secrets.
- Le bon fonctionnement des fonctionnalités concernées.

La fusion ne doit intervenir qu'après vérification et validation du changement.

## 5. Gestion des conflits

En cas de conflit lors d'une fusion :

1. Identifier les fichiers concernés avec `git status`.
2. Examiner les modifications concurrentes.
3. Comparer les différentes versions du contenu.
4. Résoudre manuellement les conflits en conservant les modifications pertinentes.
5. Vérifier les fichiers corrigés.
6. Exécuter les tests nécessaires.
7. Finaliser la fusion et vérifier l'historique Git.

Aucun conflit ne doit être résolu sans comprendre les modifications impliquées.

## 6. Definition of Done (DoD)

Une contribution est considérée comme terminée lorsque :

- Le développement est effectué sur une branche dédiée.
- Les modifications sont enregistrées dans des commits atomiques.
- Les messages de commit respectent la convention définie.
- Les vérifications et tests nécessaires sont réalisés.
- La documentation est mise à jour si nécessaire.
- La Pull Request a été examinée et validée.
- La fusion dans `main` est effectuée sans erreur.
- Le dépôt distant est synchronisé.
- Aucun secret ou fichier inutile n'est exposé.

## 7. Sécurité et bonnes pratiques

- Ne jamais publier de mots de passe, tokens ou clés API.
- Utiliser un fichier `.gitignore` adapté au projet.
- Vérifier les fichiers avant chaque commit avec `git status` et `git diff`.
- Maintenir une copie locale et distante synchronisée.
- Privilégier des modifications courtes, documentées et vérifiables.

## 8. Conclusion

L'application de cette charte contribue à instaurer une culture de collaboration basée sur la transparence, la responsabilité, la traçabilité et l'amélioration continue.

Chaque contributeur est responsable de la qualité de ses modifications et du respect du processus de développement collectif.
