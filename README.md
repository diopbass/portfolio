# Portfolio — Bassirou Diop

Portfolio personnel : développeur Full Stack Senior & consultant technique
(Next.js, Prisma, PostgreSQL, Docker, CI/CD).

**En ligne : https://diopbass.github.io/portfolio/**

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | Page unique, autonome (HTML + CSS + JS inline) |
| `assets/` | Captures d'écran des projets présentés |
| `PROJETS.md` | Inventaire annoté des projets et méthode de comptage des commits |
| `DESIGN-HANDOFF.md` | Contrat de design pour l'implémentation |
| `DESIGN-MANIFEST.json` | Tokens et métadonnées du design exporté |
| `CV_Bassirou_Diop.pdf` | CV téléchargeable depuis la page |

## Lancer en local

Aucune dépendance, aucun build. Ouvrir le fichier directement :

```bash
start index.html   # Windows
```

Ou servir le dossier pour que les liens relatifs et le PDF se comportent comme en production :

```bash
npx serve .
```

## Déploiement

Site statique : déployable tel quel sur GitHub Pages, Netlify ou Vercel.

GitHub Pages est déjà actif (*Deploy from a branch → `main` / root*) : tout push sur
`main` redéploie automatiquement. Le fichier `.nojekyll` désactive le traitement Jekyll,
inutile ici.

## Contact

- Email : diopbass.dev@gmail.com
- Site : voir la page du portfolio
