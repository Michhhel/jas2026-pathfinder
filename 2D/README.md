# Sans robinet, le seau d'eau pèse près d'une fois et demie plus lourd dans le budget des ménages

Version interactive de la visualisation proposée par l'équipe **The_Dev_Way** pour la Journée africaine de la statistique 2026 (ANStat, Côte d'Ivoire).

Page en ligne : https://michhhel.github.io/jas2026-pathfinder/2D/

## Ce que montre la page

Selon l'EHCVM 2021, près de 3,5 millions de personnes (11,6 % de la population) vivent dans un ménage non raccordé au réseau qui achète son eau. Ces ménages consacrent en moyenne 1,84 % de leur budget à l'eau, contre 1,27 % pour les ménages raccordés : une charge 1,45 fois plus lourde (IC à 95 % : 1,32 à 1,58), pour une dépense en valeur comparable et un budget inférieur d'un tiers. Le rapport était de 1,49 dans l'EHCVM 2018.

La page permet de croiser trois filtres (année, milieu, région), de cliquer sur une carte des 33 régions, de trier un tableau régional, de comparer une région à l'ensemble du pays, de suivre l'évolution entre les deux enquêtes et de calculer la part de son propre budget consacrée à l'eau. Chaque vue a sa propre adresse (bouton « Partager cette vue »).

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | page publiée, autonome (données intégrées) |
| `template.html` | gabarit de la page ; les données remplacent `__DATA__` |
| `donnees.json` | estimations par année, milieu et région (avec IC à 95 %, effectifs, indicateurs de qualité), limites des régions, tableau de sensibilité |
| `Projet2_D_cout_cache_eau.pdf` | planche A3 |
| `apercu.jpg` | vignette de partage |

## Données et méthode

- **Source** : ANStat, EHCVM 2018 et EHCVM 2021 (enquêtes harmonisées sur les conditions de vie des ménages) ; calculs de l'auteur. Champ : ménages ordinaires.
- **Dépense en eau** : facture d'eau courante annualisée selon sa périodicité et achats d'eau auprès de vendeurs ou d'autres ménages (30 derniers jours × 365/30) ; eau en bouteille exclue pour comparer les deux enquêtes.
- **Budget** : consommation annuelle totale du ménage.
- **Factures sans périodicité (EHCVM 2021)** : 804 factures, comptées à zéro dans l'agrégat officiel, dont la périodicité est imputée par imputation multiple (100 tirages ; logit multinomial retenu par validation croisée ; règles de Rubin).
- **Précision** : estimations pondérées, IC à 95 % par linéarisation selon le plan de sondage (66 strates, tirage par grappes) ; écarts testés au seuil de 5 %.
- **Règles de diffusion** : valeur non diffusée sous 10 ménages enquêtés ; valeur publiée en italique, comme estimation imprécise, entre 10 et 29 ménages ou au-delà de 30 % de coefficient de variation.
- **Seuil de 3 %** : PNUD, Rapport sur le développement humain 2006 ; les institutions internationales retiennent de 3 à 5 % (UNICEF et OMS, 2021).
- **Fond de carte** : geoBoundaries, Côte d'Ivoire ADM2 (Runfola et al., 2020, *PLoS ONE* 15(4) : e0231866), licence CC BY 4.0 ; codes des régions de l'ANStat.

Les estimations proviennent des microdonnées de l'EHCVM ; le détail des calculs figure dans le classeur de données sources joint à la contribution.
