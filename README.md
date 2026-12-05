# DATAImmo : analyse du marché immobilier (projet de groupe)

Projet de groupe réalisé en Master Data Analytics (Université de Toulon), sous forme de mise en situation : le réseau d'agences Laplace Immo veut exploiter des données publiques pour mieux comprendre le marché immobilier français. Le cahier des charges complet est dans `sujet.pdf`.

Projet de groupe : j'ai réalisé le rapport Power BI.

Données fournies par le sujet : Demandes de valeurs foncières (DVF), recensements de population de l'INSEE et référentiel géographique de data.gouv.

## Contenu du dépôt

- `DATAimmo_dashboard.pbit` : modèle du rapport Power BI (sans les données). Il contient 5 tables (Bien, Ventes, Commune, Département, Région), chargées depuis un fichier Excel, et 4 mesures : nombre de ventes, chiffre d'affaires total, prix moyen au m² pondéré, prix au m² France entière.
- `images/` : captures des 4 pages du rapport.
- `sujet.pdf` : cahier des charges.

## Pages du rapport

![Vue d'ensemble](images/vue_d_ensemble.png)

- **Vue d'ensemble** : prix moyen au m² pondéré (4 028 €), chiffre d'affaires total (7,81 Md€), nombre de ventes par mois (janvier à juin), répartition par type de bien (appartements : 92,5 % du chiffre d'affaires), carte par région.
- **Facteurs et corrélations** : 10 départements les plus chers, prix au m² selon le nombre de pièces, nuage de points population / prix au m².
- **Tendances** : prix au m² par mois, arbre de décomposition (pièces, région, type de bien), classement des régions par mois, distribution des ventes par surface.
- **Stratégie et recommandations** : tableau par région (population, prix au m², nombre de ventes ; 29 003 ventes au total), position par rapport à la moyenne nationale, fiche par commune, filtres par mois et par région.

## Limites

- Certaines valeurs n'ont pas été investiguées : par exemple un prix moyen au m² de 1 347 € en Île-de-France, inférieur à la moyenne nationale, et la Lozère en tête des départements les plus chers. Elles peuvent venir de la préparation des données ou de la mesure pondérée.
- Le dépôt ne contient que le rapport Power BI : les autres livrables demandés par le sujet (dictionnaire des données, schéma relationnel, requêtes SQL, pipeline KNIME, application Streamlit) n'y figurent pas.

## Auteur

Pierre-Olivier Binet, Master Data Analytics (Ingémédia, Université de Toulon).
[LinkedIn](https://www.linkedin.com/in/pierre-olivier-binet/) · [Portfolio](https://portfolio-pierreolivier-binet.netlify.app)
