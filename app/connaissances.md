# Connaissances de l'assistant

> Fichier produit par le notebook d'entraînement. Un titre « ## » par thème, un paragraphe par information.

## Bases

L'intelligence artificielle regroupe les techniques qui permettent à une machine d'accomplir des tâches demandant habituellement l'intelligence humaine.

La data science consiste à tirer des connaissances utiles à partir de données, en combinant statistiques, programmation et connaissance du métier.

Le machine learning est une branche de l'IA où le modèle apprend des règles à partir d'exemples au lieu d'être programmé explicitement.

Le deep learning est une partie du machine learning qui utilise des réseaux de neurones à plusieurs couches.

## Apprentissage

L'apprentissage supervisé entraîne un modèle sur des données étiquetées, où la bonne réponse est connue.

L'apprentissage non supervisé cherche des structures, comme des groupes, dans des données sans étiquettes.

L'apprentissage par renforcement entraîne un agent qui agit dans un environnement et apprend à maximiser ses récompenses.

## Tâches

La classification prédit une catégorie, par exemple spam ou non spam.

La régression prédit une valeur numérique continue, par exemple le prix d'un logement.

Le clustering regroupe des observations similaires sans étiquettes, par exemple avec l'algorithme k-means.

## Données

On sépare les données en entraînement, validation et test : pour apprendre, pour choisir les réglages, puis pour évaluer une seule fois à la fin.

La validation croisée découpe les données en k parties et entraîne k fois, en gardant à chaque fois une partie différente pour l'évaluation.

La normalisation met les variables sur des échelles comparables, ce qui aide les algorithmes sensibles aux distances ou aux gradients.

Une fuite de données se produit quand une information indisponible en situation réelle se glisse dans l'entraînement et gonfle artificiellement les scores.

## Modèles

Le surapprentissage arrive quand un modèle mémorise les données d'entraînement et généralise mal à de nouvelles données.

Le sous-apprentissage arrive quand un modèle est trop simple : il a de mauvais résultats sur l'entraînement comme sur le test.

La régularisation pénalise la complexité du modèle pour limiter le surapprentissage, par exemple avec les pénalités L1 ou L2.

La descente de gradient ajuste les paramètres pas à pas dans la direction qui diminue la fonction de perte.

Une forêt aléatoire combine de nombreux arbres de décision entraînés sur des échantillons différents, puis agrège leurs prédictions.

## Métriques

La précision est la part des prédictions positives qui sont réellement positives.

Le rappel est la part des cas réellement positifs que le modèle a bien détectés.

Le score F1 est la moyenne harmonique de la précision et du rappel.

Avec des classes déséquilibrées, l'exactitude peut tromper : un modèle qui prédit toujours la classe majoritaire obtient un score élevé sans rien détecter.

## LLM

Un grand modèle de langage est un réseau de neurones entraîné sur beaucoup de texte à prédire le token suivant.

Une hallucination est une réponse inventée ou fausse qu'un modèle présente avec assurance.

Le fine-tuning poursuit l'entraînement d'un modèle existant sur des exemples spécialisés pour adapter son comportement.

LoRA adapte un modèle en gelant ses poids et en entraînant seulement de petites matrices ajoutées, ce qui demande beaucoup moins de mémoire.

Le RAG recherche des documents pertinents et les ajoute au prompt pour que le modèle réponde en s'appuyant sur eux.

## Outils

Pandas est une bibliothèque Python qui sert à manipuler des tableaux de données, appelés DataFrames.

Scikit-learn est une bibliothèque Python de machine learning classique : classification, régression, clustering et évaluation.
