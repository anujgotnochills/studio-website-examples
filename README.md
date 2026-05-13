# Studio website examples (workspace)

This folder is the **parent workspace** for local projects.

## Git layout

- **This directory** has its own Git repository (for workspace-level files only).
- The main Vite / production site lives in **`studio website example/`**, which is a **separate** Git repository connected to the `studio` app repo on GitHub.

To work on the site and see the correct **Source Control** for that repo, open the inner folder in your editor:

`studio website example`

## Quick links

- Main app repo: [anujgotnochills/studio](https://github.com/anujgotnochills/studio)
- Start dev server (from inner folder): `npm install` then `npm run dev`
- Client URLs: add `?client=your_key` (see `public/clients.json` in the inner project)
