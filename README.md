# Nix Stellata — site

Site public de **Nix Stellata**, éditeur d’image natif (dessin, peinture, calques,
retouche, couleur, pixel art et export de production) édité par Ars Aeterna.

Le site présente le produit sans discours commercial : périmètre réel, capacités
vérifiées, limites publiées, fonctionnement de la retouche assistée et accès à une
version de test sur demande.

## Aperçu local

Aucun build, aucune dépendance, aucun appel réseau à l’exécution.

```sh
cd nix-stellata-website
python3 -m http.server 4173
# http://127.0.0.1:4173/
```

Un serveur local est recommandé pour prévisualiser le site dans les mêmes
conditions qu’en ligne.

Le formulaire de contact n’a pas de backend : il ouvre le logiciel de messagerie
du visiteur avec un courriel prérempli. Le visiteur confirme l’envoi ; aucune
donnée n’est stockée sur le site.

## Structure

```
.
├── index.html                 # page unique : outil, ateliers, capacités, périmètre, assistance, essayer, contact
├── confidentialite.html
├── mentions-legales.html
├── 404.html
├── assets/
│   ├── site.css               # tokens + mise en page + plaque de l’atelier Dessin
│   ├── site.js                # navigation, révélation, contact, année
│   ├── nix-stellata.png       # icône officielle de l’application
│   ├── favicon.svg            # favicon officiel de l’application
│   ├── fonts/                 # Ars Aeterna (SIL OFL) + licence
│   └── lettrines/             # lettrines A–Z (SVG enluminé + sobre) et CSS
├── .github/workflows/pages.yml
├── robots.txt
└── README.md
```

## Contenu et sources

Les textes sont tirés de la documentation du dépôt `nix-stellata` :

- `README.md` : vision, plateformes, périmètre, rendu natif, retouche assistée,
  distribution et état de publication du pack IA ;
- `docs/documents.md`, `workspaces.md`, `history.md` : documents `.ma`,
  canevas, références, onglets, autosave, espaces de travail, modèles ;
- `docs/layers.md`, `layer-effects.md`, `corrections.md`, `text.md`,
  `svg-handoff.md`, `paths.md` : calques, groupes, masques, effets, corrections
  rééditables, texte, chemins et échange SVG ;
- `docs/input-and-brushes.md`, `construction-guides.md`, `symmetry.md`,
  `selections.md`, `fills.md`, `gradients.md`, `patterns.md`, `pixel-art.md` :
  dessin, brosses, guides, symétrie, sélections, aplats, dégradés, motifs,
  pixel art et planches de sprites ;
- `docs/colors.md` : profils ICC, profondeurs, palettes, assignation et
  conversion ;
- `docs/clone-repair.md`, `local-retouch.md`, `deformations.md` : retouche
  déterministe, tons locaux, fréquences, déformations ;
- `docs/export-format-matrix.md`, `automation.md`, `asset-library.md` :
  formats, préflight, recettes, CLI locale et bibliothèques d’assets ;
- `docs/ai-retouch-architecture.md`, `ai-pack-release.md` : pack local, modèles,
  consentement cloud, publication macOS et état Windows ;
- `docs/native-renderer.md`, `performance.md`, `ux-accessibility.md` : rendu
  D3D11/Vulkan/Metal, budgets et interface.

Le schéma du héros est une illustration de l’atelier Dessin (toile pixel,
sélection, calques et profil), pas une capture d’écran ; il est légendé comme tel.

## Identité

Le thème reprend celui du site `ars-aeterna-website`, du site
`via-infinita-website`, du site `vox-aetherea-website` et du dépôt
`ars-aeterna-design-system` :

- fond anthracite `#090b0f` / `#15181d` ;
- or champagne `#f5e8bd`, or profond `#d7b06a` ;
- gris chauds pour le texte secondaire ;
- angles nets, filets fins, ombres sobres ;
- `Ars Aeterna` (Capitalis 0.7) pour tous les textes, titres, étiquettes et données ;
- titres composés en capitales Capitalis (esprit inscrit romain), minuscules humanistes réservées au texte courant ;
- lettrines sobres pour l’ouverture du texte ;
- plaques techniques, grandes compositions typographiques, or réservé aux
  accents et aux états.

Le favicon et l’icône produit sont les fichiers officiels de l’application
(`favicon.svg`, `src-tauri/icons/icon.png`).

## À personnaliser avant publication

- Adresse de contact : `bonjour@ars-aeterna.studio` (présente dans `index.html`,
  le formulaire et les pages légales).
- Accès à la version de test : remplacer les liens de la section `#essayer` par
  les URLs réelles lorsqu’elles existent, et ajuster le texte « distribution sur
  demande ».
- Mentions légales : hébergeur, immatriculation, responsable de publication.
- Domaine et URLs canoniques / Open Graph.
- Réseaux sociaux éventuels (aucun lien n’est présent aujourd’hui).

## Accessibilité et qualité

- Structure sémantique, lien d’évitement, focus visible, navigation clavier.
- Contrastes alignés sur la charte (texte courant sur fond sombre).
- `prefers-reduced-motion` respecté : révélation et animations désactivées.
- Aucun cookie, aucun traceur, aucune ressource tierce.
- Le contenu reste visible sans JavaScript (les animations sont additives).

## Licence des polices

La police du site est **Ars Aeterna** (Capitalis 0.7), distribuée sous SIL Open Font License 1.1. Les fichiers embarqués sont `assets/fonts/ars-aeterna-regular.woff2` (texte) et `assets/fonts/ars-aeterna-semibold.woff2` (titres, graisses 500–700), la licence dans `assets/fonts/OFL.txt`.

Les lettrines sont des SVG originaux dérivés des capitales Capitalis ; la feuille de style `assets/lettrines/lettrines.css` fournit les classes `.lettrine`, `.lettrine--a` … `--z` et la variante `.lettrine--sobre`.
