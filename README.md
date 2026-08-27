# Segmentation Clients sur la base des features RFM pour un E-commerce de Cadeaux

## Table des Matières
1.  [Introduction](#introduction)
2.  [Contexte et Problématique](#contexte-et-problématique)
3.  [Objectifs du Projet](#objectifs-du-projet)
4.  [Méthodologie](#méthodologie)
    *   [Nettoyage des Données](#nettoyage-des-données)
    *   [Construction des Features RFM](#construction-des-features-rfm)
    *   [Transformation des Features](#transformation-des-features)
    *   [Clustering K-Means](#clustering-k-means)
5.  [Résultats : Interprétation des Segments Clients](#résultats--interprétation-des-segments-clients)
6.  [Recommandations Marketing par Segment](#recommandations-marketing-par-segment)
7.  [Conclusion](#conclusion)

## Introduction
Ce projet a pour but de segmenter les clients d'un e-commerce de cadeaux en utilisant la méthode RFM (Récence, Fréquence, Montant) et l'algorithme de clustering K-Means. L'objectif est de fournir une typologie client actionnable pour personnaliser les campagnes marketing et optimiser la relation clientèle.

## Contexte et Problématique
Un e-commerce de cadeaux opérant principalement en gros au Royaume-Uni, gère plus d'un million de transactions sur deux ans. L'entreprise souhaite personnaliser ses actions marketing (e-mails, promotions, relances) et réduire l'attrition mais manque de visibilité sur les profils de ses clients. La segmentation est cruciale pour cibler efficacement les campagnes et maximiser la valeur client.

## Objectifs du Projet
*   Nettoyer un jeu de transactions réelles et bruitées (annulations, retours, identifiants manquants, valeurs aberrantes).
*   Construire les features RFM par client et les transformer correctement (gestion des distributions asymétriques).
*   Justifier le choix du nombre optimal de clusters (k) via des méthodes comme le coude et le score de silhouette.
*   Interpréter et nommer les segments clients identifiés en caractérisant leur taille, leur contribution au chiffre d'affaires et leur profil d'achat.
*   Formuler des recommandations marketing spécifiques et actionnables pour chaque segment.

## Méthodologie

### Nettoyage des Données
Le jeu de données initial composé de transactions sur deux ans a été soumis à plusieurs étapes de nettoyage :
*   Fusion des deux jeux de données de transaction `Year 2009-2010` et `Year 2010-2011`.
*   Suppression des `Customer ID` manquants.
*   Suppression des doublons.
*   Filtrage des quantités (`Quantity`) et des prix (`Price`) non positifs pour exclure les retours et les transactions invalides.
*   Conversion du `Customer ID` en type entier.
*   Calcul de la colonne `TotalPrice` (`Quantity` * `Price`).

### Construction des Features RFM
Les trois métriques RFM ont été calculées pour chaque client :
*   **Récence (Recency_Mean) :** Nombre de jours depuis la dernière transaction du client, calculé par rapport à une `snapshot_date` (un jour après la dernière transaction globale).
*   **Fréquence (Frequence) :** Nombre de jours uniques où le client a effectué un achat (nombre d'`InvoiceDate` uniques).
*   **Montant (Montant) :** Somme totale dépensée par le client (`TotalPrice`).

### Transformation des Features
Les distributions des variables RFM étant fortement asymétriques, des transformations ont été appliquées pour améliorer la performance du clustering K-Means :
*   **Transformation logarithmique (log1p) :** Appliquée sur la Fréquence et le Montant pour réduire l'asymétrie.
*   **Standardisation (StandardScaler) :** Toutes les features RFM transformées (Recency_Mean, Frequence log-transformée, Montant log-transformé) ont été standardisées pour avoir une moyenne de 0 et un écart-type de 1, afin d'éviter que les variables avec de plus grandes échelles dominent l'algorithme de clustering.

### Clustering K-Means
L'algorithme K-Means a été utilisé pour regrouper les clients en segments homogènes. Le nombre optimal de clusters (`k`) a été déterminé en utilisant :
*   **La méthode du coude (Elbow Method) :** Analyse de l'inertie pour identifier le point d'inflexion.
*   **Le score de Silhouette :** Évaluation de la cohésion et de la séparation des clusters pour différentes valeurs de k.

Après analyse, **k = 4** a été choisi comme nombre optimal de clusters, offrant un bon équilibre entre la qualité du clustering et l'interprétabilité métier.

## Résultats : Interprétation des Segments Clients
L'analyse des moyennes RFM pour chaque cluster a permis d'identifier et de nommer les segments suivants :

*   **Cluster 0 : Clients à risque**
    *   **Profil :** Récence moyenne (103 jours), très faible Fréquence (1.8 achats) et Montant faible (461 EUR). Ces clients n'ont pas acheté très récemment, achètent rarement et dépensent peu.

*   **Cluster 1 : Clients perdus**
    *   **Profil :** Récence très élevée (492 jours, plus d'un an et demi), très faible Fréquence (1.7 achats) et Montant faible (522 EUR). Ces clients n'ont pas acheté depuis longtemps et ont une valeur très faible.

*   **Cluster 2 : Champions**
    *   **Profil :** Récence très faible (38 jours, achats très récents), Fréquence très élevée (23.3 achats) et Montant très élevé (13 644 EUR). Ce sont nos meilleurs clients : ils achètent récemment, fréquemment et dépensent beaucoup.

*   **Cluster 3 : Clients fidèles / prometteurs**
    *   **Profil :** Récence moyenne (100 jours), Fréquence modérée (5.8 achats) et Montant modéré (2077 EUR). Ce sont des clients réguliers qui contribuent de manière significative, mais qui ne sont pas encore au niveau des champions.

## Recommandations Marketing par Segment

### Pour le Cluster 2 : "Champions"
*   **Recommandations :** Mettre en place un programme de fidélité VIP, offrir des avant-premières sur les nouveaux produits, solliciter des avis et témoignages, inviter à des événements exclusifs et proposer des offres personnalisées de produits complémentaires à forte valeur ajoutée.

### Pour le Cluster 3 : "Clients fidèles / prometteurs"
*   **Recommandations :** Envoyer des recommandations personnalisées basées sur leurs achats précédents, proposer des promotions sur des produits complémentaires, mener des enquêtes de satisfaction régulières, offrir des bons de réduction pour leur prochain achat et inciter au parrainage.

### Pour le Cluster 0 : "Clients à risque"
*   **Recommandations :** Proposer des offres de réactivation avec des réductions attractives, envoyer des e-mails de rappel pour des paniers abandonnés, lancer des campagnes de relance personnalisées et tenter d'identifier les raisons de leur baisse d'activité via des enquêtes ciblées.

### Pour le Cluster 1 : "Clients perdus"
*   **Recommandations :** Envoyer des offres "dernière chance" avec des incitations très fortes pour les faire revenir, lancer des enquêtes sur les clients perdus pour comprendre les motifs de leur départ et éventuellement envisager de les exclure des communications marketing régulières si les coûts de relance sont trop élevés par rapport au potentiel de retour.

## Conclusion
Cette segmentation RFM offre une vue claire de la base clients, permettant à l'e-commerce de cadeaux d'adopter des stratégies marketing plus ciblées et efficaces. En comprenant les besoins et le comportement de chaque segment, l'entreprise peut maximiser la rétention, la valeur à vie du client et la rentabilité globale.
