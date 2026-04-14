# Pokedex Vue (Portfolio)

Mini projet Pokedex construit avec Vue 3 + Vite et la PokeAPI.

## Fonctionnalites

- Chargement des 151 premiers Pokemon (generation 1)
- Recherche par nom ou numero
- Filtre par type
- Tri par numero, nom ou poids
- Fiche detaillee avec image officielle, taille, poids et stats
- Interface responsive (desktop et mobile)

## Stack

- Vue 3 (Composition API)
- Vite
- API: https://pokeapi.co/

## Installation

```bash
npm install
npm run dev
```

## Build Production

```bash
npm run build
```

## Structure simple

- src/App.vue: logique principale (fetch + recherche + filtres + tri)
- src/style.css: style global et design portfolio
