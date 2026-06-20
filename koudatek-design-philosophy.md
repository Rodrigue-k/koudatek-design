# Koudatek — Design Philosophy

> Document de référence pour tous les projets Koudatek.
> À utiliser avant chaque prompt envoyé à un outil de développement IA (Antigravity, Codex, Claude Code).
> Niveau cible : getscale.africa, Stripe, Linear.

---

## 1. Principe fondateur

> **L'IA génère la structure. L'humain insuffle la vie.**

Un site généré par IA sans direction ressemble à tous les autres sites générés par IA. Ce document existe pour casser ce pattern. Chaque projet Koudatek doit avoir une identité visuelle qui lui appartient — pas une palette choisie par défaut, pas des icônes génériques, pas un hero vide.

---

## 2. Ce qu'on ne fait jamais

| ❌ Interdit | Pourquoi |
|---|---|
| Fond de section uni et plat | Aucune profondeur, aucune vie |
| Grille d'icônes colorées (6 features = 6 icônes multicolores) | Générique, daté, sans identité |
| Transitions `fade-in` basiques au scroll | Tout le monde le fait, ça ne dit rien |
| Placeholder `Lorem Ipsum` | Remplacer par du vrai contenu ou un emplacement nommé |
| Même police pour tout le projet | Display et body doivent être deux familles distinctes choisies pour le projet |
| Coins arrondis partout par défaut | Le border-radius doit être une décision, pas un réflexe |
| Ombres portées partout | Utilisées avec parcimonie, uniquement quand elles servent la hiérarchie |
| Section "hero" avec juste texte + bouton sur fond uni | Toujours y mettre un élément visuel fort |

---

## 3. Ce qu'on fait toujours

### Fonds
- Les fonds ne sont jamais complètement unis sur les sections importantes
- Utiliser des **formes géométriques en SVG** intégrées dans le code (pas des images)
- Overlaps, angles, dégradés de formes — pas de dégradés de couleur sauf exception justifiée
- Les formes géométriques de fond sont générées par l'outil directement dans le code

### Hero
- Le hero est une **thèse** — il doit exprimer l'identité du produit en 3 secondes
- Toujours prévoir un emplacement pour un visuel humain ou une illustration de marque
- Le fond du hero n'est jamais uni — formes géométriques, texture ou asset visuel

### Typographie
- **2 familles minimum** : une display (caractère fort) + une body (lisibilité)
- Tailles définies par une échelle claire : display / H1 / H2 / H3 / body / caption / label
- La typographie doit être mémorable — elle fait partie de l'identité
- Sentence case partout — jamais ALL CAPS dans le body, jamais Title Case abusif

### Transitions et animations
- **Une seule animation signature** par projet — mémorable, pas décorative
- Micro-interactions sur hover : subtiles, rapides (150-200ms)
- Scroll-triggered reveals : orchestrés, pas sur chaque élément
- Respecter `prefers-reduced-motion`
- Moins c'est plus — une animation bien choisie vaut mieux que dix effets

### Assets visuels
- Les **illustrations complexes et photos** sont discutées et créées avec Claude avant d'être intégrées
- Les **SVG simples et formes géométriques** sont générés par l'outil dans le code
- Chaque projet définit ses emplacements d'assets nommés (voir section 5)

### Couleurs
- **4 à 6 valeurs hex nommées** par projet — pas plus
- Primaire, secondaire/accent, fond, texte principal, texte muted, bordure
- Les couleurs d'état (success, warning, error) s'ajoutent si nécessaire
- Jamais de couleur par défaut — chaque couleur est choisie pour ce projet

---

## 4. Typographies recommandées par catégorie de projet

| Type de projet | Display | Body | Notes |
|---|---|---|---|
| Communautaire / africain | Playfair Display, DM Serif Display | Inter, Plus Jakarta Sans | Noblesse + modernité |
| SaaS B2B | Syne, Space Grotesk | Inter | Tech, confiant |
| Marketplace / plateforme | Fraunces, Cormorant | DM Sans | Élégance accessible |
| Produit grand public | Cabinet Grotesk, Clash Display | Satoshi | Audacieux, direct |
| Fintech / sérieux | Editorial New, Canela | GT Walsheim | Autorité + fluidité |

---

## 5. Emplacements d'assets nommés

Dans chaque prompt, l'outil doit prévoir ces emplacements avec des zones visuelles claires :

```
[HERO_IMAGE]         → Photo/illustration principale du hero (fournie par Rodrigue)
[BRAND_ILLUSTRATION] → Illustration de marque (ex: éléphant de Scale, fournie ou créée)
[HERO_BG_SHAPE]      → Formes SVG de fond du hero (générées par l'outil)
[SECTION_BG_SHAPE]   → Formes SVG de fond de section (générées par l'outil)
[TEAM_PHOTO_N]       → Photos de l'équipe si nécessaire
[FEATURE_VISUAL_N]   → Visuel de feature (screenshot, illustration)
```

Les zones `[HERO_IMAGE]` et `[BRAND_ILLUSTRATION]` ne sont **jamais** remplacées par des icônes ou des blocs de couleur unis. Elles attendent un vrai asset.

---

## 6. Architecture CSS / Tailwind

- Variables CSS pour toutes les couleurs du projet (pas de valeurs hardcodées dans les classes)
- Échelle de typographie définie dans `globals.css` ou `tailwind.config`
- Composants atomiques : Button, Badge, Card, Input — définis une fois, réutilisés
- Pas de CSS inline dans les composants sauf exception justifiée
- Dark mode préparé dès le départ même si pas utilisé immédiatement

---

## 7. Niveau de qualité cible

Avant de considérer une page terminée, se poser ces questions :

- [ ] Est-ce que le fond de chaque section principale est non-uni ?
- [ ] Est-ce que la typographie a du caractère propre à ce projet ?
- [ ] Est-ce qu'il y a une animation signature mémorable ?
- [ ] Est-ce que les emplacements d'assets visuels sont prévus ?
- [ ] Est-ce que la page ressemble à un autre site généré par IA ?
- [ ] Est-ce que quelqu'un peut identifier le projet en voyant juste la couleur et la typo ?

La dernière question est la plus importante. Si la réponse est non — recommencer.

---

## 8. Template de prompt pour outil de développement

Utiliser ce template pour chaque nouveau prompt Antigravity / Codex / Claude Code :

```
CONTEXTE : [Description du projet et de sa mission]

IDENTITÉ VISUELLE :
- Couleur primaire : #XXXXXX
- Accent : #XXXXXX  
- Fond : #XXXXXX
- Texte : #XXXXXX
- Police display : [Famille] — pour titres et hero
- Police body : [Famille] — pour contenu courant

PHILOSOPHIE DESIGN (obligatoire) :
1. Aucun fond de section uni — utiliser des formes SVG géométriques dans le code
2. Pas de grille d'icônes colorées génériques
3. Prévoir les emplacements [HERO_IMAGE] et [BRAND_ILLUSTRATION] comme zones visuelles délimitées
4. Une seule animation signature — [décrire laquelle]
5. Micro-interactions sur les éléments interactifs (hover, focus)
6. Les formes SVG de fond sont générées directement dans le code

RÈGLES DE COMMITS :
- Ne jamais commiter du code non fonctionnel
- Un commit = une feature complète et testable
- Format : feat(scope): description courte
- Vérifier avant chaque commit : TypeScript sans erreur, build qui passe, page sans erreur console

SCOPE DE CETTE SESSION : [Ce qu'on veut accomplir]
```

---

*Document Koudatek — Rodrigue Koudakpo, 2026*
*Mis à jour à chaque nouveau projet.*
