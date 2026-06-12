# T Blanc Sec — Domaine du Tastet

Site vitrine immersif : la video de la bouteille est pilotee par le defilement de la page (scroll-scrubbing sur canvas).

## Deployer sur GitHub Pages

1. Creer un depot sur GitHub (ex. `tastet-site`).
2. Y envoyer tout le contenu de ce dossier (`index.html`, `assets/`, `.nojekyll`) :
   ```bash
   git init
   git add .
   git commit -m "Site T Blanc Sec"
   git branch -M main
   git remote add origin https://github.com/VOTRE-USER/tastet-site.git
   git push -u origin main
   ```
3. Dans le depot : **Settings > Pages > Source : Deploy from a branch > Branch : main / (root)** puis **Save**.
4. Le site est en ligne sous `https://VOTRE-USER.github.io/tastet-site/` au bout de quelques minutes.

Aucune compilation ni dependance : HTML/CSS/JS statiques, chemins relatifs.

## Structure

```
index.html          page unique (scroll-scrubbing + fiche produit)
assets/frames/      73 images de la sequence video (1440px)
assets/img/         logo SVG + 3 visuels de la galerie
.nojekyll           desactive Jekyll sur GitHub Pages
```
