[Infoterre Scraper](https://apify.com/saswave/infoterre-scraper?fpr=data)

Permet d'automatiser la recherche d'informations géologiques officielles à partir d'une simple adresse postale.

En interrogeant les bases de données du BRGM (Bureau de Recherches Géologiques et Minières), cet extracteur identifie instantanément la référence et le nom de la carte géologique imprimée au 1/50 000 correspondante.

Plus besoin de naviguer manuellement dans le visualiseur standard d'InfoTerre pour situer votre terrain sur la grille nationale des cartes géologiques.

Depuis une adresse physique, trouvé le numéro et le nom de la carte geologiques imprimée 1/50 000 (BRGM) depuis le visualiseur standard

## ✨ Features

Géocodage Précis : Conversion automatique de votre adresse physique en coordonnées spatiales pour interroger la base InfoTerre.

Identification de la Carte 1/50 000 : Extraction directe du numéro de la coupure (ex: 183) et de son nom officiel (ex: PARIS).

Maillage National : Couverture complète du territoire français (Hexagone et Outre-mer) selon le découpage du BRGM.

Extraction Rapide : Conçu pour traiter des listes d'adresses en masse sans les délais de chargement de l'interface graphique.

## Output

```
{
  "numéro": "183",
  "nom": "PARIS",
  "addr": "12 rue de paris, 92110 Clichy"
}
```

## 🚀 Use Cases

Études Géotechniques (G1/G2) : Obtenez rapidement les références des cartes nécessaires avant une étude de sol pour la construction.

Expertise Immobilière : Enrichissez vos rapports d'expertise avec le contexte géologique local.

Génie Civil & Travaux Publics : Identifiez les documents cartographiques de référence pour les projets d'infrastructures.

Recherche Académique : Automatisez la collecte de métadonnées géographiques pour des bases de données régionales ou nationales.

## 🛟 SUPPORT

Share your runs with the developer team and create issues on error to help us improve actor quality.

You might discover edge case we didn't test yet

We stay available anytime