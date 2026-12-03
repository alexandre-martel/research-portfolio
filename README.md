# research-portfolio

Site académique personnel d'Alexandre Martel. Statique (HTML + CSS), aucune étape de build.
Mise en page et couleurs reprises du [site de Jon Barron](https://github.com/jonbarron/website), polices Source Serif 4 / Source Sans 3.

## Structure

```
index.html          la page
stylesheet.css      le style
images/             photo, vignettes des projets, favicon
data/               PDF à lier (CV, éventuellement le mémoire)
cv/                 source LaTeX du CV
```

## À compléter

- **Photo** : `images/alexandre-martel.jpg` (carrée, affichée en cercle).
- **CV** : source dans `cv/Alexandre-Martel-CV.tex` (pdflatex, Tectonic ou Overleaf). Copier le PDF compilé vers `data/Alexandre-Martel-CV.pdf`, le fichier vers lequel pointe le lien « CV » du site.
- **Vignettes** : les SVG dans `images/` sont des schémas provisoires. Une vraie figure de chaque projet (PNG/JPG 320×320) les remplacera avantageusement.
- **Mémoire** : non publié (données LexiFi), indiqué « available upon request » sur le site et le CV.

## Mise en ligne (GitHub Pages)

1. Pousser le repo sur GitHub.
2. *Settings → Pages → Source : Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Le site sera servi sur `https://alexandre-martel.github.io/research-portfolio/`.
   Pour l'avoir à la racine (`https://alexandre-martel.github.io/`), renommer le repo en `alexandre-martel.github.io`.
