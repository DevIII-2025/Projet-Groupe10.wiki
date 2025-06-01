# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

Dans ce projet, nous avons mis en place plusieurs types de tests pour garantir la qualité et la robustesse de l'application :
- **Tests unitaires** (backend Django, frontend React)
- **Tests d'intégration et d'API** (backend Django)

**Technologies utilisées :**
- **Backend Django** : `unittest` (via `django.test.TestCase`), `coverage`
- **Frontend React** : `@testing-library/react`, `jest`
- **Justification** : Ces outils sont standards, bien documentés, et adaptés à nos frameworks.

---

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

- **Outil de test** : Django TestCase (`python manage.py test`)
- **Nombre de tests** :  
  - `back/tests/test_reviews.py` : 3 tests principaux (`test_add_review`, `test_report_review_and_auto_delete`, `test_delete_review`)
- **Code coverage** :  
  - Utilisation de `coverage` (voir `coverage report` dans le README)
- **Méthodologie** :  
  - Création d'utilisateurs, de films, de reviews, puis simulation d'actions (ajout, suppression, signalement)
  - Choix des valeurs d'input : utilisateurs valides, reviews valides, cas limites (10 signalements)
- **Tableaux input/output** :
  | Test                                 | Input (actions)                  | Output attendu                |
  |---------------------------------------|----------------------------------|-------------------------------|
  | test_add_review                       | POST review                      | 201, review créé              |
  | test_report_review_and_auto_delete    | 10 signalements sur une review   | review supprimée, message OK  |
  | test_delete_review                    | DELETE review                    | 204, review supprimée         |
- **Lien vers le code** : [`back/tests/test_reviews.py`](back/tests/test_reviews.py)
- **Mise en place** : _Etudiant 1_

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

- **Outil de test** : Django TestCase (mêmes fichiers)
- **Nombre de tests** : inclus dans les tests unitaires, car ils testent aussi l'intégration entre modèles et vues (API)
- **Méthodologie** :  
  - Utilisation du client Django pour simuler des requêtes HTTP sur les endpoints de l'API
- **Tableaux input/output** :
  | Endpoint testé                        | Input                           | Output attendu                |
  |---------------------------------------|----------------------------------|-------------------------------|
  | /movies/{id}/add_review/              | POST review                      | 201, review créé              |
  | /movies/{id}/report_review/           | POST report                      | 201 ou suppression            |
  | /movies/{id}/delete_review/           | DELETE review                    | 204, review supprimée         |
- **Lien vers le code** : [`back/tests/test_reviews.py`](back/tests/test_reviews.py)
- **Mise en place** : _Etudiant 2_

## 2.3 Tests end-to-end : Bilan 

- **Outil de test** :  
  - Frontend : `@testing-library/react` (voir `my-movie-app/src/App.test.js`)
- **Nombre de tests** :  
  - 1 test de base généré par défaut (présence du lien "learn react")
- **Méthodologie** :  
  - Test de rendu du composant principal
- **Lien vers le code** : [`my-movie-app/src/App.test.js`](my-movie-app/src/App.test.js)
- **Mise en place** : _Etudiant 3_

---

# 3. Rapport de test et interprétation

- **Résultats** :  
  - Les tests unitaires et d'intégration passent avec succès, validant les principales fonctionnalités critiques (ajout, suppression, signalement de reviews).
  - Le code coverage est satisfaisant pour la partie critique du backend.
  - Les tests frontend sont à étoffer pour couvrir les cas d'usage réels.
- **Interprétation** :  
  - Le backend est robuste sur la gestion des reviews et des signalements.
  - Il reste à améliorer la couverture des tests côté frontend et à ajouter des tests end-to-end plus complets.

---

# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Gaspard Derruine

Rédaction et mise en place des tests unitaires backend (Django)

## 4.2 Hugo Noppe

Tests d'intégration et API (Django)

## 4.3 Edouard Adam

Tests frontend (React, jest)

## 4.4 Gaspard Servais

Rapport de test et interprétation

## 4.5 Loan Istas

Compilation du document, tableaux de synthèse, vérification finale 

---

**Répartition du travail**  
- Etudiant 1 : Rédaction et mise en place des tests unitaires backend (Django)
- Etudiant 2 : Tests d'intégration et API (Django)
- Etudiant 3 : Tests frontend (React, jest)
- Etudiant 4 : Rapport de test et interprétation
- Etudiant 5 : Compilation du document, tableaux de synthèse, vérification finale 