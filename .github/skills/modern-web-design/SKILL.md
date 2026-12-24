# Modern UI/UX Design Skills & Guidelines (`skills.md`)

Ce fichier définit les standards visuels, ergonomiques et techniques actuels pour moderniser l'interface d'un projet web existant. Il peut servir de checklist d'audit ou de fichier d'instructions (system prompt / rules) pour un assistant de code IA (Cursor, Copilot, etc.).

---

## 1. Principes Visuels & Esthétique Actuelle

- **Hiérarchie par le vide (Whitespace) :** Privilégier des espacements généreux plutôt que d'empiler les bordures. Utiliser une échelle d'espacement stricte basée sur des multiples de `4px` ou `8px` (`8, 16, 24, 32, 48, 64, 96`).
- **Minimalisme Structuré (Bento Grids) :** Organiser les contenus complexes et les dashboards dans des grilles modulaires asymétriques aux coins arrondis cohérents (`rounded-xl` à `rounded-3xl`), avec des bordures très fines et subtiles (`1px solid`).
- **Profondeur Subtile (Elevation) :**
  - Éviter les ombres portées noires, dures et épaisses.
  - Préférer des ombres très diffuses à faible opacité (`0 8px 30px rgba(0, 0, 0, 0.04)`) combinées à une fine bordure semi-transparente.
  - Utiliser le *glassmorphism* avec parcimonie (ex. barres de navigation flottantes ou modales avec `backdrop-filter: blur(12px)`).
- **Coins Arrondis Imbriqués (Nested Border Radius) :** Pour une harmonie visuelle parfaite, le rayon d'un élément enfant doit être égal au rayon du parent moins le padding :
  $$R_{enfant} = R_{parent} - \text{padding}$$

---

## 2. Typographie Moderne

- **Choix de Polices :** Utiliser des polices sans-serif géométriques ou néo-grotesques propres et lisibles à l'écran (ex. *Inter*, *Geist*, *Plus Jakarta Sans*, *Manrope*, *Space Grotesk*).
- **Contraste de Graisse & Taille :** Créer de la hiérarchie grâce à de forts écarts de taille et de graisse (`600`/`700` pour les titres, `400`/`500` pour le corps de texte).
- **Interlignage & Approche (Tracking) :**
  - **Grands titres (`H1`, `H2`) :** Resserrer légèrement les lettres (`letter-spacing: -0.02em` à `-0.04em`) et utiliser un interlignage court (`line-height: 1.1` à `1.2`).
  - **Corps de texte :** Interlignage confortable (`line-height: 1.5` à `1.65`) et largeur maximale de lecture limitée (`max-width: 65ch`).
- **Chiffres Tabulaires :** Toujours activer `font-variant-numeric: tabular-nums` sur les tableaux, prix, compteurs et dashboards pour que les chiffres restent parfaitement alignés.

---

## 3. Couleurs, Contrastes & Dark Mode

- **Règle des 60 / 30 / 10 :**
  - **60 %** : Couleur de fond neutre (éviter le blanc pur `#FFFFFF` agressif ou le noir pur `#000000` plat ; préférer des teintes très légèrement cassées comme `#FAFAFA` / `#09090B`).
  - **30 %** : Surfaces secondaires (cartes, barres latérales, bordures subtiles).
  - **10 %** : Couleur d'accentuation unique pour les appels à l'action (CTA), liens actifs et états de focus.
- **Hiérarchie du Texte :** Ne pas utiliser uniquement du noir ou du blanc pur pour tout le texte. Utiliser 3 niveaux :
  1. Texte principal (titres, contenu clé) : contraste élevé.
  2. Texte secondaire (descriptions, labels) : gris neutre doux.
  3. Texte tertiaire (placeholders, métadonnées) : gris plus discret.
- **Accessibilité (WCAG) :** Garantir un ratio de contraste minimum de `4.5:1` pour le texte courant et `3:1` pour les grands titres et composants graphiques.
- **Dark Mode Natif :** Gérer les couleurs via des variables CSS sémantiques (`--bg-primary`, `--text-muted`, `--border-subtle`) plutôt que des codes hexadécimaux en dur.

---

## 4. Micro-interactions & Mouvement

- **Transitions Fluides & Naturelles :** Éviter les animations linéaires (`linear`). Préférer des courbes d'accélération douces (ex. `cubic-bezier(0.16, 1, 0.3, 1)` ou ressorts/springs) avec des durées courtes (`150ms` à `300ms`).
- **États d'Interface Complets :** Chaque élément interactif (bouton, lien, champ de formulaire, carte cliquable) doit avoir un feedback visuel clair pour les états : `hover`, `active` (légère réduction d'échelle type `scale(0.98)`), `focus-visible` (anneau de focus accessible), et `disabled`.
- **Chargement Moderne :** Remplacer les *spinners* centrés par des **skeleton screens** reproduisant la structure du contenu à venir.
- **Respect des Préférences :** Intégrer `@media (prefers-reduced-motion: reduce)` pour désactiver les animations superflues si l'utilisateur le demande.

---

## 5. Composants & Iconographie

- **Icônes Cohérentes :** Utiliser un seul set d'icônes vectorielles à épaisseur de trait uniforme (ex. *Lucide Icons*, *Phosphor*, *Heroicons* avec un trait de `1.5px` ou `1.75px`). Ne jamais mélanger icônes pleines et filaires sans logique d'état (actif/inactif).
- **Boutons & Formulaires :**
  - Des hauteurs confortables et cliquables (`min-height: 40px` à `44px` sur mobile).
  - Un seul bouton primaire (fort contraste) par section ou vue ; utiliser des variantes *secondary*, *outline* ou *ghost* pour les actions secondaires.
- **États Vides (Empty States) :** Un écran ou tableau sans données doit afficher une icône sobre, un message explicite et un bouton d'action pour guider l'utilisateur.

---

## 6. Checklist d'Audit Rapide avant Déploiement

- [ ] **Mobile-First :** L'interface est-elle parfaitement fluide et utilisable au pouce sur `375px` de large sans scroll horizontal ?
- [ ] **Alignement :** Tous les éléments sont-ils alignés sur une grille cohérente ?
- [ ] **Densité :** Y a-t-il assez d'air autour des textes et des cartes pour éviter l'effet « surchargé » ?
- [ ] **Médias :** Les images sont-elles optimisées (`WebP` / `AVIF`), nettes, et avec des ratios (`aspect-ratio`) qui évitent le saut de mise en page (*CLS*) ?
- [ ] **Cohérence :** Les rayons de bordure, les polices et les couleurs d'accent sont-ils strictement identiques d'une page à l'autre ?