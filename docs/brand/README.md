# Identité visuelle StarMétéo

Noir sur blanc, gros chiffres, trait épais. Cette page résume la charte ; les fichiers sont dans ce dossier.

![Bannière StarMétéo](banner.png)

## Fichiers

| Fichier | Taille | Usage |
|---|---|---|
| [`banner.png`](banner.png) | 1600 × 400 | Haut du README |
| [`cover.png`](cover.png) | 1280 × 640 | Aperçu social GitHub (Settings, Social preview) |
| [`device.png`](device.png) | 960 × 640 | Écran dans son boîtier, fond transparent |
| [`starmeteo-screen.png`](starmeteo-screen.png) | 800 × 480 | Rendu réel du serveur, 1 bit |
| [`icons.png`](icons.png) | 928 × 128 | Les 6 icônes météo |
| [`avatar.png`](avatar.png) | 500 × 500 | Avatar GitHub |
| [`logo.svg`](logo.svg) | vectoriel | Logo, pastille noire |
| [`logo-light.svg`](logo-light.svg) | vectoriel | Logo, pastille blanche cerclée, pour fonds sombres |

## Logo

Une pastille noire aux angles arrondis, avec le soleil à 8 rayons et le nuage vide de la grande icône de l'écran. Le nom s'écrit en un mot, avec accents : **Star** en Black, **Météo** en Medium.

- Taille minimale : 24 px pour le symbole, 96 px pour le logo complet.
- Pas de dégradé, d'ombre, de rotation ni de couleur sur le logo. Ne pas étirer la pastille.
- Dans le code et les chemins : `starmeteo`.

## Couleurs

| Nom | Hex | Usage |
|---|---|---|
| Encre | `#000000` | Écran et web. Texte, traits, pastille |
| Papier | `#FFFFFF` | Écran et web. Fond, réserves |
| Brume | `#F4F4F1` | Web seulement. Fond de cover et de cartes |
| Ciel | `#2F6FEB` | Web seulement. Un badge, jamais sur l'écran |

L'écran e-ink est en 1 bit : noir et blanc, aucun gris. Encre sur Papier fait 21:1.

## Typographie

- **Titres** : Inter Black, interlettrage serré (−0,04 em).
- **Libellés** : Inter Black, capitales, +2 px.
- **Texte** : Inter Medium, 16 à 20 px.
- **Gros chiffres de l'écran** : sept segments tracés à la main et penchés, façon station La Crosse. Aucune police.
- **Code** : JetBrains Mono.

## Icônes météo

`sun` · `sun-cloud` · `cloud` · `rain` · `snow` · `thunder`

![Icônes météo](icons.png)

Grille de 64 × 64, trait de 3,5 avec bouts arrondis. La grande icône du haut a un nuage vide, celles des prévisions un nuage plein.

## Grille de l'écran 800 × 480

| Zone | Hauteur |
|---|---|
| Températures du jour | 174 px, rayon 28 px |
| Heure, batterie, sonde | 98 px |
| Prévisions J+1 à J+3 | 152 px, rayon 24 px |

Marge de 20 px, espace de 8 px entre les blocs, trait de 4 px. Un badge noir posé sur le cadre du haut indique la période (MATIN, APRES-MIDI, SOIR, NUIT).

La batterie a 4 barres ; à 25 % ou moins, une seule barre reste et « LOW » s'affiche dessous.
