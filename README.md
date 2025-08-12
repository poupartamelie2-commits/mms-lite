# MMS Lite (MVP)

Un mini logiciel de gestion d'école de musique (élèves, profs, leçons, factures).

## Utilisation rapide en local
1. Installer Node.js (LTS).
2. Créer une base Postgres (Neon) et récupérer `DATABASE_URL`.
3. Copier `.env.example` en `.env` et remplir `DATABASE_URL`, `ADMIN_PASSWORD`, `APP_URL`.
4. `npm install`
5. `npx prisma db push`
6. `npm run prisma:seed`
7. `npm run dev` puis http://localhost:3000

## Déploiement (Vercel + Neon)
- Ajouter `DATABASE_URL`, `ADMIN_PASSWORD`, `APP_URL` en variables d'environnement.
- Après le déploiement : exécuter `npx prisma db push --force-reset` puis `node prisma/seed.cjs`.
