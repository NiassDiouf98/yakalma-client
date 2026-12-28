# Yakalma — espace client

Interface client de Yakalma, une application de restaurant : le client ouvre le menu d'un restaurant, filtre les plats, consulte le détail d'un plat et l'ajoute à sa commande.

## Fonctionnalités

- menu d'un restaurant chargé depuis l'API à partir de son identifiant (`/restaurant/:restaurantId`) ;
- filtres sur les plats ;
- page de détail d'un plat (`/dish/:id`) ;
- ajout à la commande avec messages de confirmation ou d'erreur.

## Structure

```
src/app/pages/        accueil (menu), détail d'un plat
src/app/components/   liste du menu, filtres, détail, notifications
src/app/core/         services (plats, restaurants), modèles, intercepteurs, guards
```

## Lancer en local

```bash
npm install
npx ng serve
```

Puis ouvrir http://localhost:4200/restaurant/<id-du-restaurant>.

## Technologies

Angular 20, TypeScript, Tailwind CSS
