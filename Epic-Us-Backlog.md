# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : [Explication du métier]

* Client connecté : [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

* Secrétaire: [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

# 2. EPICs

_Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories) des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)_

# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici c'est votre choix._
_Au fur et à mesure de l'avancement du projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté

# Backlog Produit - Application de Gestion de Films

## EPIC 1 : Création de compte  
- Permettre aux utilisateurs de créer un compte avec un nom, un pseudo, une adresse mail et un mot de passe.  
- Assurer la connexion sécurisée des utilisateurs via email et mot de passe.  
- Mettre en place une fonctionnalité de récupération de compte par email.  

### US-1.1 : Créer un compte  
**Description** : En tant qu’utilisateur, je souhaite ajouter un nom, un pseudo, une adresse mail et un mot de passe à mon compte afin de m’identifier et me connecter.  

**Critères d’acceptation** :  
- L’utilisateur peut remplir les champs requis (nom, pseudo, mail, mot de passe).  
- Un message d’erreur s’affiche si un champ obligatoire est vide ou invalide.  
- Une vérification de l’unicité de l’email et du pseudo est effectuée.  
- Le compte est enregistré et l’utilisateur peut se connecter.  

**Priorité** : TH (Très Haute)  
**Dépendances** : Aucune  

### US-1.2 : Se connecter  
**Description** : En tant qu’utilisateur, je souhaite me connecter à mon compte via mon adresse mail et mon mot de passe pour accéder aux fonctionnalités du site.  

**Critères d’acceptation** :  
- L’utilisateur peut entrer son email et son mot de passe pour se connecter.  
- Un message d’erreur apparaît si les informations sont incorrectes.  
- Une session est créée après une connexion réussie.  

**Priorité** : TH (Très Haute)  
**Dépendances** : US-1.1 (Créer un compte)  

### US-1.3 : Récupérer son compte  
**Description** : En tant qu’utilisateur, je souhaite pouvoir réinitialiser mon mot de passe via mon adresse mail afin de récupérer mon compte.  

**Critères d’acceptation** :  
- L’utilisateur peut demander un email de réinitialisation de mot de passe.  
- Un email contenant un lien de réinitialisation est envoyé.  
- L’utilisateur peut définir un nouveau mot de passe via ce lien.  

**Priorité** : H (Haute)  
**Dépendances** : US-1.1 (Créer un compte)  

---

## EPIC 2 : Recherche  
- Permettre aux utilisateurs de rechercher des films et d’accéder aux détails d’un film.  
- Offrir la possibilité de rechercher d’autres utilisateurs et d’interagir avec eux.  

### US-2.1 : Rechercher un film  
**Description** : En tant qu’utilisateur, je souhaite pouvoir rechercher un film afin d’obtenir une liste affichant un aperçu des films correspondants.  

**Critères d’acceptation** :  
- L’utilisateur peut taper un titre de film dans un champ de recherche.  
- Une liste de résultats pertinents s’affiche avec l’affiche et le titre des films.  
- Un clic sur un film redirige vers sa page détaillée.  

**Priorité** : H (Haute)  
**Dépendances** : Aucune  

### US-2.2 : Rechercher un utilisateur  
**Description** : En tant qu’utilisateur, je souhaite pouvoir rechercher d’autres utilisateurs pour consulter leur profil et interagir avec eux (suivre, bloquer/débloquer).  

**Critères d’acceptation** :  
- L’utilisateur peut entrer un pseudo dans la barre de recherche.  
- Une liste d’utilisateurs correspondant à la recherche s’affiche.  
- L’utilisateur peut cliquer sur un profil pour accéder à la page de l’utilisateur.  

**Priorité** : M (Moyenne)  
**Dépendances** : Aucune  

### US-2.3 : Accéder à un film  
**Description** : En tant qu’utilisateur, je souhaite accéder à la page détaillée d’un film pour voir ses informations (titre, réalisateur, synopsis, date de sortie, casting, affiche, notes, commentaires).  

**Critères d’acceptation** :  
- L’utilisateur peut cliquer sur un film pour voir ses détails.  
- La page affiche les informations principales du film.  
- La note moyenne et les commentaires les plus populaires/récents sont visibles.  
- Avoir intégré un système d'évaluation (étoiles, notes /5, ...)

**Priorité** : TH (Très Haute)  
**Dépendances** : US-2.1 (Rechercher un film)  

---

## EPIC 3 : Gestion des listes  
- Permettre aux utilisateurs de créer, gérer et partager des listes de films.  

### US-3.1 : Créer une liste  
**Description** : En tant qu’utilisateur, je souhaite pouvoir créer une liste de films et lui attribuer un nom ainsi qu’une visibilité (publique ou privée).  

**Critères d’acceptation** :  
- L’utilisateur peut nommer sa liste et choisir sa visibilité.  
- La liste est créée et accessible depuis son profil.  

**Priorité** : H (Haute)  
**Dépendances** : Aucune  

### US-3.2 : Modifier une liste
**Description** : En tant qu’utilisateur, je souhaite pouvoir modifier une liste de films existante afin d’ajouter, retirer ou réorganiser des films.  

**Critères d’acceptation** :  
- L’utilisateur peut ajouter ou retirer des films de sa liste.  
- L’utilisateur peut modifier le nom et la visibilité de la liste.  
- Les modifications sont enregistrées et visibles immédiatement.

### **Priorité** : H (Haute)  
### **Dépendances** : US-3.1 
---

## EPIC 4 : Interaction et Engagement  
- Permettre aux utilisateurs d’évaluer, commenter et interagir avec les films et commentaires.  

### US-4.1 : Évaluer un film  
**Description** : En tant qu’utilisateur, je souhaite attribuer une note de 0,5 à 5 étoiles à un film depuis sa page.  

**Critères d’acceptation** :  
- L’utilisateur peut sélectionner une note par pas de 0,5 étoiles.  
- La note moyenne du film est mise à jour en conséquence.  

**Priorité** : H (Haute)  
**Dépendances** : US-2.3 (Accéder à un film)  

### US-4.2 : Mettre un commentaire  
**Description** : En tant qu’utilisateur, je souhaite commenter un film pour donner mon avis.  

**Critères d’acceptation** :  
- L’utilisateur peut rédiger et publier un commentaire.  
- Les commentaires les plus populaires et récents sont affichés.  

**Priorité** : H (Haute)  
**Dépendances** : US-2.3 (Accéder à un film)  

---

## EPIC 5 : Modération  
- Offrir aux modérateurs la possibilité de gérer les commentaires inappropriés.  

### US-5.1 : Supprimer un commentaire  
**Description** : En tant que modérateur, je souhaite pouvoir supprimer un commentaire qui ne respecte pas les conditions d’utilisation.  

**Critères d’acceptation** :  
- Un modérateur peut voir la liste des commentaires signalés.  
- Un modérateur peut supprimer un commentaire, et celui-ci disparaît du site.  

**Priorité** : H (Haute)  
**Dépendances** : US-4.2 (Mettre un commentaire)

## EPIC 6 : Déploiement et Infrastructure
### US-6.1 : Déploiement de l'application via Docker  
**Description** : En tant que développeur, je souhaite déployer l’application sur un Raspberry Pi ou un serveur local en utilisant Docker, afin de simplifier la gestion des dépendances et assurer une portabilité optimale.  

**Critères d’acceptation** :  
- L’application doit pouvoir être conteneurisée avec Docker.  
- Le déploiement doit être automatisé via un script ou un fichier de configuration.  
- L’application fonctionne correctement après le déploiement sur l’infrastructure cible.  

**Priorité** : TH (Très Haute)  
**Dépendances** : Aucune  

### US-6.2 : Gestion de la base de données et des services associés  
**Description** : En tant qu’administrateur, je souhaite configurer et gérer la base de données ainsi que les services associés afin d’assurer la persistance et l’intégrité des données.  

**Critères d’acceptation** :  
- La base de données doit être accessible et opérationnelle après le déploiement.  
- Les services associés (ex : authentification, stockage, logs) doivent être configurés et fonctionnels.  
- Un mécanisme de sauvegarde et de restauration des données doit être mis en place.  

**Priorité** : H (Haute)  
**Dépendances** : US-6.1 (Déploiement de l'application via Docker)  

### US-6.3 : Support de plusieurs caméras et localisations (futur)  
**Description** : En tant qu’architecte système, je souhaite configurer l’infrastructure pour supporter plusieurs caméras et localisations afin d’assurer une évolutivité du projet.  

**Critères d’acceptation** :  
- L’infrastructure doit être conçue pour accueillir plusieurs flux vidéo simultanés.  
- Une architecture distribuée doit être envisagée pour gérer la charge.  
- Des tests de performance doivent être réalisés pour évaluer la scalabilité.  

**Priorité** : M (Moyenne)  
**Dépendances** : US-6.1 (Déploiement de l'application via Docker), US-6.2 (Gestion de la base de données et des services associés)