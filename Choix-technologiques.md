# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend
## Technologies choisies avec justification

### 1.1 Justification du choix
La stack backend choisie repose sur **Supabase** et **PostgreSQL**. Ce choix a été effectué après une analyse comparative des technologies concurrentes, notamment Firebase, MongoDB et MySQL.

- **Supabase vs Firebase** :
  - Supabase est une alternative open-source à Firebase, offrant une compatibilité SQL complète via PostgreSQL.
  - Contrairement à Firebase qui utilise Firestore (NoSQL), Supabase permet des requêtes SQL avancées, essentielles pour des relations complexes.
  - Supabase héberge son propre système d'authentification et de stockage de fichiers, ce qui simplifie l'intégration backend.

- **PostgreSQL vs MySQL/MongoDB** :
  - PostgreSQL est reconnu pour sa robustesse, ses fonctionnalités avancées (transactions ACID, support JSONB) et sa performance sur des données relationnelles.
  - MongoDB, en tant que base NoSQL, aurait pu être un choix viable pour des données peu structurées, mais notre projet nécessite des relations strictes entre utilisateurs, films et interactions.
  - MySQL, bien qu'efficace, présente moins de flexibilité et de scalabilité par rapport à PostgreSQL.

📌 **Sources :**
1. [Comparaison Supabase vs Firebase](https://supabase.com/blog/supabase-vs-firebase)
2. [Pourquoi PostgreSQL ?](https://www.postgresql.org/about/advantages/)

---

# 2. Backend : base de données
## Technologies choisies avec justification

### 2.1 Justification du choix
- Nous avons opté pour **PostgreSQL**, intégré via **Supabase**, pour bénéficier d’une base relationnelle robuste et évolutive.
- PostgreSQL permet des **requêtes complexes et optimisées**, particulièrement utiles pour les recommandations et filtres avancés de films.
- Le support natif du **JSONB** offre une certaine flexibilité en combinant le meilleur des bases SQL et NoSQL.

📌 **Sources :**
1. [PostgreSQL vs MySQL : Comparaison](https://www.hostinger.fr/tutoriels/postgresql-vs-mysql)

---

# 3. Frontend
## Technologies choisies avec justification

### 3.1 Justification du choix
Nous avons retenu **React et SolidJS** pour le frontend, après une comparaison avec Vue.js et Svelte.

- **React vs Vue vs SolidJS :**
  - **React** est le framework le plus utilisé, bénéficiant d’une immense communauté et d’un large écosystème (Next.js, Tailwind, etc.).
  - **SolidJS**, plus récent, offre une **performance supérieure à React** en évitant le Virtual DOM, ce qui améliore l’interactivité et réduit la charge du navigateur.
  - Vue.js aurait été une alternative solide, mais React/SolidJS offrent une meilleure flexibilité et une meilleure intégration avec notre backend.

📌 **Sources :**
1. [Comparaison React vs SolidJS](https://blog.openreplay.com/solidjs-vs-react-a-deep-dive/)
2. [Vue.js vs React](https://www.freecodecamp.org/news/react-vs-vue-which-one-should-you-use/)

---

# 4. Autres choix
- **Tailwind CSS** pour le design : rapide à mettre en place, performant et adapté aux composants réutilisables.
- **Vercel** pour le déploiement du frontend : optimisé pour React et SolidJS, avec une configuration simplifiée.
- **GitHub Actions** pour l’intégration continue (CI/CD) et les tests automatisés.

📌 **Sources :**
1. [Pourquoi Tailwind CSS ?](https://tailwindcss.com/docs/why-tailwind)
2. [Comparaison Vercel vs Netlify](https://www.netlify.com/blog/vercel-vs-netlify/)