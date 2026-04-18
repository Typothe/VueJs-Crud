# Gestionnaire de Contacts (Vue 3 + Tailwind + json-server)

Application SPA de gestion de contacts (CRUD) avec:
- Vue 3 (Composition API)
- Tailwind CSS via PostCSS/Vite
- Axios pour les appels HTTP
- json-server comme API REST locale

## Installation

```bash
npm install
```

## Lancer le projet

1. Lancer Frontend + API en meme temps:

```bash
npm run dev:all
```

2. (Optionnel) Lancer separement:

```bash
npm run dev
npm run api
```

## Endpoints API

- Base URL: `http://localhost:3000`
- Contacts: `GET/POST/PUT/DELETE /contacts`

## Structure

- `src/App.vue`: Etat principal, appels API, gestion loading/errors/messages
- `src/components/ContactForm.vue`: Formulaire reutilisable Create/Update + validation
- `src/components/ContactList.vue`: Affichage liste/table + loading/empty/error
- `src/components/ContactItem.vue`: Ligne de contact + actions Modifier/Supprimer
- `db.json`: Base de donnees json-server