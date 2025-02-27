# Résumé coaching 4 
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.

```
## 1. Explication et justification du git workflow utilisé

# 🚀 Workflow GitHub pour la gestion de projet 🔧

1️⃣ **Création des branches**
   
- Chaque nouvelle tâche (fonctionnalité, bug, etc.) doit avoir **sa propre branche** pour éviter les conflits.
- Nommez vos branches clairement :
`feature/nom-fonctionnalité` (pour une nouvelle fonctionnalité)
`bugfix/nom-bug` (pour corriger un bug)
`hotfix/nom-correction` (pour une correction rapide)

🔹Exemple : 
```git checkout -b feature/ajout-page-login```


2️⃣ **Travail sur la branche**
- Faites vos modifications et effectuez des **commits clairs** à chaque étape.
- Suivez cette convention pour vos messages de commit :
`feat: description de la fonctionnalité ajoutée`
`fix: description du bug corrigé`

🔹Exemple de commit :
```git commit -m "feat: ajout de la page de login avec validation"```


3️⃣ **Push vers GitHub**
- Une fois terminé, poussez vos changements vers GitHub :

```git push origin feature/ajout-page-login```


4️⃣ **Créer une Pull Request (PR)**
- Allez sur GitHub et créez une **PR** de votre branche vers `main` (ou `develop`).
- Donnez un titre clair à la PR et une **description détaillée** des changements.
- Assignez un **relecteur** pour la revue de code.

🔹Exemple de titre :
```feat: ajout de la page de login```


🔹Description :  
Cette PR ajoute la page de login avec :   
- Validation des champs (email, mot de passe)  
- Redirection après connexion réussie   
- Affichage des messages d'erreur  
   
Référence : Issue #23


5️⃣ **Revue de code (Code Review)**
- Un membre de l’équipe révise la PR avant qu’elle ne soit fusionnée.
- Si des changements sont demandés, faites les modifications, puis **push** à nouveau :

```git add . git commit -m "fix: corrections suite à la revue" git push origin feature/ajout-page-login```


6️⃣ **Merge de la Pull Request**
- Une fois approuvée, fusionnez la branche dans `main` ou `develop`.
- Utilisez l’option **Squash and Merge** si nécessaire pour combiner les commits.

7️⃣ **Suppression de la branche**
- Après le merge, supprimez la branche localement et à distance :
```git branch -d feature/ajout-page-login git push origin --delete feature/ajout-page-login```


8️⃣ **CI/CD (optionnel)**
- Si des pipelines CI/CD sont en place, le merge déclenche les tests automatiques ou le déploiement via GitHub Actions.

---

💡 **Convention des branches :**
- **main :** code stable en production.
- **develop :** branche de développement principal.
- **feature/ :** pour le développement de nouvelles fonctionnalités.
- **bugfix/ :** pour la correction de bugs.
- **hotfix/ :** pour des corrections rapides.