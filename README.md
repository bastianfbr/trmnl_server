<div align="center">

<img src="docs/brand/banner.png" alt="StarMétéo — météo et prévisions pour écran e-ink TRMNL" width="100%">

<br>

**BYOS Next** est un serveur Next.js open-source pour piloter tes écrans e-ink [TRMNL](https://usetrmnl.com) : devices, playlists, rendu BMP à la demande et recettes personnalisées. **StarMétéo** en est la recette phare.

<br>

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-000000?style=flat&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-000000?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-000000?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Open-Meteo](https://img.shields.io/badge/Open--Meteo-AROME%20HD-2F6FEB?style=flat)](https://open-meteo.com/)
[![Licence](https://img.shields.io/badge/licence-MIT-000000?style=flat)](LICENSE)
[![PRs](https://img.shields.io/badge/PRs-bienvenues-000000?style=flat)](https://github.com/usetrmnl/byos_next/pulls)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fusetrmnl%2Fbyos_next&env=AUTH_ENABLED&envDefaults=%7B%22AUTH_ENABLED%22%3A%22false%22%7D&envDescription=User%20authentication%20is%20disabled.&envLink=https%3A%2F%2Fgithub.com%2Fusetrmnl%2Fbyos_next%3Ftab%3Dreadme-ov-file&project-name=byos-next&repository-name=byos_next&demo-title=BYOS%20NextJS&demo-description=BYOS%20(Build%20Your%20Own%20Server)%20Next.js%2C%20TRMNL%20server%20with%20local%20recipe%20rendering%20and%20cloud%20proxy%20support.&demo-url=https%3A%2F%2Fbyos-next-demo.vercel.app&demo-image=https%3A%2F%2Fusetrmnl.com%2Fimages%2Fbrand%2Ficons%2Ficon--brand.svg&products=%5B%7B%22type%22%3A%22integration%22%2C%22integrationSlug%22%3A%22neon%22%2C%22productSlug%22%3A%22neon%22%2C%22protocol%22%3A%22storage%22%2C%22group%22%3A%22postgres%22%7D%5D)

<br>

<img src="docs/brand/device.png" alt="L'écran StarMétéo sur un reTerminal E1001" width="720">

</div>

---

## Sommaire

- [C'est quoi BYOS ?](#cest-quoi-byos-)
- [Fonctionnalités](#fonctionnalités)
- [StarMétéo, la recette phare](#starmétéo-la-recette-phare)
- [Le matériel : reTerminal E1001](#le-matériel--reterminal-e1001)
- [Démarrage rapide](#démarrage-rapide)
- [Variables d'environnement](#variables-denvironnement)
- [Structure du projet](#structure-du-projet)
- [Playlists](#playlists)
- [Recettes](#recettes)
- [Identité visuelle](#identité-visuelle)
- [Documentation](#documentation)
- [Licence](#licence)

---

## C'est quoi BYOS ?

**BYOS** *(Build Your Own Server)* est une alternative open-source au cloud TRMNL. Tu héberges toi-même le serveur qui pilote tes écrans e-ink, sans dépendre de l'infrastructure officielle.

Ce dépôt est une implémentation **Next.js 16 / React 19** du protocole BYOS. Il gère :

- l'enregistrement et le suivi de tes devices TRMNL, par adresse MAC et clé API ;
- le rendu à la demande en **BMP 1 bit** pour l'affichage e-ink ;
- la rotation automatique des écrans par **playlists** ;
- une galerie de **recettes** pour prototyper et tester des écrans.

## Fonctionnalités

| | Fonctionnalité | Description |
|---|---|---|
| **BMP** | Rendu 1 bit | Bitmaps générés via Takumi ou Satori, avec cache et revalidation |
| **MAC** | Gestion des devices | Enregistrement MAC et clé API, statut, logs, fréquence de rafraîchissement |
| **LIST** | Playlists | Rotation d'écrans par heure, jour de semaine et durée, assignée par device |
| **LAB** | Galerie de recettes | Prototypage d'écrans, avec comparaison du rendu direct et du BMP |
| **DOCK** | Docker | Docker Compose pour l'app et Postgres, prêt pour Vercel |
| **AUTH** | Auth optionnelle | Mode mono-utilisateur ou multi-utilisateurs avec Better Auth |
| **NODB** | Mode sans base | Aperçu des écrans sans base de données |

---

## StarMétéo, la recette phare

<img src="docs/brand/starmeteo-screen.png" alt="Rendu réel de StarMétéo, 800 × 480 en 1 bit" width="800">

StarMétéo est une recette e-ink inspirée des stations météo **La Crosse Technology** des années 2000 : chiffres à segments, sonde de température extérieure, icônes 1 bit. Le but est de retrouver l'allure d'une vraie station, directement sur ton écran TRMNL.

### Ce que tu vois

| Zone | Contenu |
|---|---|
| Haut gauche | Température max du jour, en segments géants (`Ht`) |
| Haut droite | Température min du jour (`Bs`) |
| Centre | Icône météo du moment |
| Sur le cadre | Badge de période : MATIN, APRES-MIDI, SOIR ou NUIT |
| Milieu gauche | Heure locale, format 24 h |
| Milieu centre | Jauge de batterie à 4 barres. À 25 % ou moins, « LOW » s'affiche dessous |
| Milieu droite | Température actuelle à 1 décimale, façon sonde externe (`EXT PROBE`) |
| Bas | Prévisions de demain, jour 3 et jour 4, avec icône et min/max |

Les données sont **mises en cache 15 minutes** côté serveur pour éviter les appels répétés.

![Les 6 icônes météo](docs/brand/icons.png)

### Paramètres

```ts
type StarMeteoParams = {
  location?: string;   // Nom de ville (ex: "Paris")
  latitude?: number;   // Coordonnées GPS directes
  longitude?: number;
};
```

Sans paramètre, **Paris** est utilisé.

### Source des données

StarMétéo utilise **[Open-Meteo](https://open-meteo.com/)**, une API météo gratuite, open-source et sans clé. Deux requêtes partent **en parallèle** pour être précis tout en couvrant 4 jours :

```
┌─────────────────────────────────────────────────────┐
│  Promise.all([                                      │
│    fetch(Open-Meteo + models=meteofrance_arome_hd)  │  ← AROME HD (1,5 km)
│    fetch(Open-Meteo)                                │  ← Modèle auto
│  ])                                                 │
└─────────────────────────────────────────────────────┘
         │                         │
         ▼                         ▼
  Aujourd'hui + Demain        JOUR 3 + JOUR 4
  (AROME HD si dispo,         (modèle auto,
   sinon modèle auto)          couverture 7 j et plus)
```

| Modèle | Résolution | Couverture | Usage |
|---|---|---|---|
| `meteofrance_arome_france_hd` | **1,5 km** | environ 51 h | Aujourd'hui et demain |
| Auto Open-Meteo | environ 10 km | 7 jours et plus | Jour 3 et jour 4 |

> **Pourquoi AROME HD ?** C'est le modèle le plus précis pour la France, produit par Météo-France. Open-Meteo l'ingère et le rend gratuit.

**Géocodage :** si tu passes une ville (ex : `"Lyon"`), l'API de géocodage Open-Meteo résout les coordonnées avant la requête météo.

### Fichiers

```
app/(app)/recipes/screens/starmeteo/
├── getData.ts        # Requêtes météo, géocodage, cache
└── starmeteo.tsx     # Composant React, rendu 1 bit
```

---

## Le matériel : reTerminal E1001

Le [**Seeed Studio reTerminal E1001**](https://www.seeedstudio.com/reTerminal-E1001-p-6534.html) est un écran ePaper monochrome **7,5 pouces** open-source, propulsé par un **ESP32-S3**, avec jusqu'à **3 mois d'autonomie**. Ici, il sert de device TRMNL autonome :

```
┌────────────────────────────────────────┐
│        reTerminal E1001                │
│  ┌─────────────────────────────────┐   │
│  │  Écran ePaper 7,5" monochrome   │   │
│  │  Rafraîchi selon la playlist    │   │
│  └─────────────────────────────────┘   │
│  ESP32-S3 + WiFi + batterie 3 mois     │
└─────────────────┬──────────────────────┘
                  │ HTTP polling
                  ▼
┌────────────────────────────────────────┐
│       BYOS Next (ce serveur)           │
│  - Authentifie le device               │
│  - Calcule l'écran courant             │
│  - Renvoie le BMP 1 bit                │
└────────────────────────────────────────┘
```

**Pourquoi lui ?**

- jusqu'à **3 mois** sur batterie, idéal pour un affichage ambiant ;
- WiFi natif via l'ESP32-S3 ;
- écran **7,5"** monochrome sans rétroéclairage ;
- compatible TRMNL, Home Assistant, Arduino et ESP-IDF ;
- parfait pour la météo, l'agenda, un tableau de bord de bureau.

---

## Démarrage rapide

### Déployer sur Vercel

1. Clique sur le bouton Vercel en haut de la page.
2. Lie un projet Supabase ou Neon quand c'est demandé.
3. Déploie, ouvre l'app et initialise les tables.
4. Pointe ton device TRMNL sur l'URL déployée.
5. Synchronise les variables d'environnement en local avec `vercel link` puis `vercel env pull`.

### Docker Compose

1. Copie `.env.example` vers `.env` et remplis les valeurs :
   ```
   POSTGRES_PASSWORD=your_password
   BETTER_AUTH_SECRET=a_random_32_character_secret
   ```
   > Génère un secret avec `openssl rand -base64 32`.

2. Lance le stack :
   ```bash
   docker-compose up -d
   # → http://localhost:3000
   ```

3. *(Optionnel)* Renderer navigateur, pour une compatibilité pixel-perfect avec TRMNL Framework UI :
   ```bash
   docker-compose -f docker-compose.yml -f docker-compose.browser.yml up -d
   ```

### En local

```bash
git clone https://github.com/bastianfbr/trmnl_server
cd trmnl_server
pnpm install
pnpm dev
# → http://localhost:3000
```

Lint et format :

```bash
pnpm lint
```

---

## Variables d'environnement

Crée `.env.local` (pour `pnpm dev`) ou `.env` (pour Docker Compose). La liste complète est dans `.env.example`.

| Variable | Description |
|---|---|
| `DATABASE_URL` | Chaîne de connexion Postgres |
| `POSTGRES_PASSWORD` | Utilisé par Docker Compose pour créer Postgres |
| `BETTER_AUTH_SECRET` | Requis si `AUTH_ENABLED=true`. Génère avec `openssl rand -base64 32` |
| `BETTER_AUTH_URL` | URL publique du déploiement (défaut : `http://localhost:3000`) |
| `AUTH_ENABLED` | `false` pour désactiver l'auth (mode mono-utilisateur) |
| `ADMIN_EMAIL` | Email qui reçoit le rôle admin à la première inscription |
| `REACT_RENDERER` | `takumi` (défaut), `satori` ou `browser` |
| `ENABLE_EXTERNAL_CATALOG` | Autorise le chargement du catalogue communautaire TRMNL |

### Renderers

| Renderer | Description |
|---|---|
| `takumi` | Renderer Rust rapide, compatible Satori (défaut) |
| `satori` | Renderer Vercel Satori d'origine |
| `browser` | Chrome headless via `puppeteer-core`, pixel-perfect avec TRMNL Framework UI. Demande `docker-compose.browser.yml` ou un `BROWSER_URL` vers un endpoint Chrome DevTools |

### Base de données

- **Supabase / Neon** : lance les migrations de `migrations/` dans l'ordre, ou utilise le bouton Initialize de l'app.
  > ⚠️ La migration `0009_add_user_tenancy.sql` suppose un rôle superuser `postgres`. Sur les hébergeurs managés, lance d'abord `GRANT byos_app TO <ton_role>` (voir [#46](https://github.com/usetrmnl/byos_next/issues/46)).
- **Docker / Postgres** : définis `POSTGRES_PASSWORD` et `BETTER_AUTH_SECRET` dans `.env`, puis `docker-compose up -d`.
- **Sans base** : lance `pnpm dev` sans variables de base pour un simple aperçu (gestion des devices désactivée).

---

## Structure du projet

```
byos_next/
├── app/
│   └── (app)/
│       └── recipes/
│           └── screens/           # Recettes e-ink
│               ├── starmeteo/     # StarMétéo
│               │   ├── getData.ts
│               │   └── starmeteo.tsx
│               └── ...
├── components/                    # Composants UI partagés
├── lib/                           # Rendu, cache, logique des devices
├── migrations/                    # Migrations SQL Postgres
├── public/                        # Assets statiques
├── scripts/                       # Scripts utilitaires
├── docs/                          # Documentation, screenshots, identité visuelle
│   ├── api.md
│   ├── recipes.md
│   └── brand/
└── docker-compose.yml
```

---

## Playlists

Le système de playlists programme la rotation automatique des écrans par device :

- règles par **heure** et par **jour de la semaine** ;
- **durée** d'affichage réglable par écran ;
- **assignation** par device ;
- mode playlist activable ou non par device, depuis l'interface.

---

## Recettes

La galerie `/recipes` permet de parcourir et de tester des écrans avant de les envoyer sur un device.

**Créer une recette :**

```bash
# 1. Créer un dossier
mkdir "app/(app)/recipes/screens/ma-recette"

# 2. Ajouter le composant (il doit exporter `definition`) et la logique de requête
touch "app/(app)/recipes/screens/ma-recette/getData.ts"
touch "app/(app)/recipes/screens/ma-recette/ma-recette.tsx"

# 3. Régénérer l'index (scan automatique du dossier screens/)
pnpm generate:recipes
```

Le guide complet est dans [`docs/recipes.md`](docs/recipes.md).

---

## Identité visuelle

Noir sur blanc, gros chiffres, trait épais. Le logo, la bannière, la cover GitHub, les icônes et la charte (couleurs, typographie, grille de l'écran) sont dans [`docs/brand`](docs/brand/README.md).

<p>
  <img src="docs/brand/avatar.png" alt="Logo StarMétéo" width="96">
</p>

## Documentation

| Document | Contenu |
|---|---|
| [`docs/api.md`](docs/api.md) | Endpoints HTTP et payloads |
| [`docs/recipes.md`](docs/recipes.md) | Guide des recettes |
| [`docs/brand/README.md`](docs/brand/README.md) | Charte graphique et fichiers de marque |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Guide de contribution |

## Licence

MIT, voir [`LICENSE`](LICENSE).

---

<div align="center">
  <sub>Fait pour la communauté TRMNL · Propulsé par Next.js, Open-Meteo et Météo-France</sub>
</div>
