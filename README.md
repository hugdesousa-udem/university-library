# University Library

Application web de gestion de bibliothèque universitaire : un catalogue public pour les étudiants et une interface d'administration pour gérer les livres.

> Projet d'apprentissage réalisé en suivant le tutoriel [University Library](https://youtu.be/EZajJGOMWas) de JavaScript Mastery, pour maîtriser la stack Next.js, Drizzle et PostgreSQL. Cette base a ensuite été réutilisée et largement étendue dans [Helpr](https://github.com/hugdesousa/IFT3150).

## Fonctionnalités

- Inscription et connexion (NextAuth), avec un parcours d'accueil automatisé par courriel
- Page d'accueil mettant en avant des livres
- Fiche détaillée de chaque livre (disponibilité, résumé, vidéo)
- Profil étudiant
- Administration : liste des livres et formulaire d'ajout avec téléversement d'images
- Limitation du débit des requêtes (Upstash Redis)

## Technologies

- Next.js 15 (App Router), React, TypeScript
- Tailwind CSS, shadcn/ui
- PostgreSQL (Neon) et Drizzle ORM
- NextAuth
- Upstash Redis et Workflow (QStash), ImageKit

## Lancer le projet

```bash
git clone https://github.com/hugdesousa/university-library.git
cd university-library
cp .env.example .env.local   # puis remplir les valeurs
npm install
npm run db:migrate
npm run seed                 # optionnel : livres de démonstration
npm run dev
```

L'application est servie sur http://localhost:3000.
