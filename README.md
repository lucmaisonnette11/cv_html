# CV Web – page HTML statique

Un CV en ligne simple, lisible et responsive, publié avec GitHub Pages.

> IMPORTANT – Confidentialité
> N'ajoutez aucune donnée personnelle sensible : pas de numéro de téléphone, pas d'adresse postale, pas d'e‑mail personnel.
> Lien de contact conseillé : votre profil GitHub uniquement.

---

## 🎯 Objectifs d'apprentissage

- Publier un site statique avec GitHub Pages.
- Structurer un document HTML sémantique (H1–H6).
- Mettre en page responsive (CSS ou Bootstrap).
- Appliquer des bases d'UX, d'accessibilité et de SEO.
- Améliorer les performances (optimisation images, chargement des scripts).
- Utiliser des validateurs (W3C, Outiref, PageSpeed) et corriger les problèmes.

---

## ✅ Livrables

- **URL du dépôt GitHub** : `https://github.com/lucmaisonnette11/page_cv` *(à mettre à jour)*
- **URL du site en ligne via GitHub Pages** : `https://lucmaisonnette11.github.io/page_cv/` *(à compléter après publication)*

---

## 🛠️ Structure du projet

```
.
├── index.html          # Page principale du CV
├── css/
│   └── style.css       # Feuille de styles responsive
├── cv_1.md             # Contenu du CV en Markdown (brouillon)
├── prompt.md           # Grille d'évaluation du projet
└── README.md           # Ce fichier
```

---

## 🧪 Auto‑évaluation (à compléter)

### W3C HTML Validator
- **Statut** : ⏳ *En attente de validation*
- **URL de test** : https://validator.w3.org/
- **Erreurs** : *(à compléter)*
- **Avertissements** : *(à compléter)*
- **Observations** : *(à compléter)*

### Outiref (Structure H1–H6)
- **Statut** : ⏳ *En attente de validation*
- **URL de test** : https://www.outiref.fr/
- **H1 unique** : *(à vérifier)*
- **Hiérarchie H2–H6** : *(à vérifier)*
- **Observations** : *(à compléter)*

### PageSpeed Insights (Mobile)
- **Statut** : ⏳ *En attente de validation*
- **URL de test** : https://pagespeed.web.dev/?hl=fr
- **Performance** : XX/100 *(à compléter)*
- **Accessibilité** : XX/100 *(à compléter)*
- **Bonnes pratiques** : XX/100 *(à compléter)*
- **SEO** : XX/100 *(à compléter)*

---

## 🔄 Améliorations effectuées entre V1 et version finale

### Version 1 (brouillon)
- Fichier nommé `cd_index.html` (non conforme)
- CSS dans le dossier `.css/` (mauvaise nomenclature)
- Nom complet visible (problème de confidentialité)
- Pas d'attributs ARIA pour l'accessibilité
- Émojis dans les titres HTML
- Liens sans sécurisation (`rel="noopener noreferrer"`)

### Version finale (actuelle)
- ✅ Fichier renommé en `index.html` (conforme)
- ✅ CSS déplacé dans `css/style.css` (structure correcte)
- ✅ Nom anonymisé : `L** M**********`
- ✅ Ajout d'attributs ARIA (`aria-labelledby`) sur toutes les sections
- ✅ Utilisation de balises sémantiques (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`)
- ✅ Liens sécurisés avec `target="_blank" rel="noopener noreferrer"`
- ✅ Hiérarchie H1 → H2 → H3 strictement respectée
- ✅ CSS responsive avec Grid et 3 breakpoints (480px, 768px, desktop)
- ✅ Support du mode sombre système (`prefers-color-scheme: dark`)
- ✅ Support `prefers-reduced-motion` pour l'accessibilité
- ✅ Focus visibles pour navigation clavier
- ✅ Meta tags SEO optimisés (title, description)
- ✅ Performance : 0 dépendance externe, police système
- ✅ Feuille de styles d'impression (`@media print`)

---

## 📚 Checklist de conformité

### HTML Sémantique
- [x] Un seul `<h1>` pertinent
- [x] Hiérarchie H1 → H2 → H3 respectée
- [x] Balises structurelles (`header`, `main`, `section`, `article`, `footer`)
- [x] Attributs ARIA pour l'accessibilité

### Responsive & UX
- [x] Mobile-first (testé sur 3 breakpoints)
- [x] Pas de scroll horizontal
- [x] Contraste suffisant (ratio WCAG AA)
- [x] Police ≥ 16px
- [x] Navigation au clavier (focus visibles)
- [x] Liens avec textes explicites

### SEO Minimum
- [x] `<title>` descriptif
- [x] `<meta name="description">` renseignée
- [x] Balises sémantiques
- [x] Contenu clair et structuré

### Performance
- [x] CSS minimal (pas de framework lourd)
- [x] Police système (pas de webfonts externes)
- [x] Pas de JavaScript (site statique pur)
- [x] Pas d'images lourdes

### Accessibilité
- [x] Attributs `aria-labelledby`
- [x] Liens avec `aria-label` descriptif
- [x] Support `prefers-reduced-motion`
- [x] Support mode sombre système
- [x] Contraste optimisé

### Confidentialité
- [x] Pas de numéro de téléphone
- [x] Pas d'adresse postale
- [x] Pas d'e-mail personnel
- [x] Contact via GitHub uniquement
- [x] Nom anonymisé

---

## 🔗 Ressources utiles

- W3C Validator : https://validator.w3.org/
- Outiref (structure & SEO) : https://www.outiref.fr/
- PageSpeed Insights : https://pagespeed.web.dev/?hl=fr
- GTmetrix (optionnel) : https://gtmetrix.com/

---

## 📝 Notes techniques

### Choix d'implémentation

**HTML sémantique** :
- Un seul H1 pour le nom
- Sections avec attributs ARIA pour améliorer l'accessibilité
- Balises `<article>` pour les projets et formations (contenu autonome)

**CSS responsive** :
- Approche mobile-first
- CSS Grid pour la grille de compétences (plus moderne que Flexbox)
- 3 breakpoints : 480px (petit mobile), 768px (tablette), desktop
- Variables CSS natives pour les couleurs (cohérence)

**Performance** :
- Aucune dépendance externe (pas de Bootstrap, pas de jQuery)
- Police système pour éviter les requêtes externes
- CSS pur et optimisé (< 5 Ko)

**Accessibilité** :
- Navigation clavier complète avec focus visibles
- Support des préférences système (mode sombre, animations réduites)
- Contraste WCAG AA respecté (ratio > 4.5:1)
- Attributs ARIA pour les lecteurs d'écran

---

**Projet réalisé dans le cadre du BTS SIO option SISR**
**Date** : Janvier 2025
