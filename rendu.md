### 1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?

Le fichier du modèle (`model.gguf`) est très volumineux (environ 1,9 Go). Git n'est pas adapté au stockage de fichiers aussi lourds, car cela augmente considérablement la taille du dépôt et ralentit les opérations.

À la place, le dépôt Git contient :

- Le code de l'application.
- Les fichiers de configuration.
- Le fichier `deploy/modele.env`, qui contient le nom du modèle, sa version, son chemin S3 et son empreinte SHA-256.

Le modèle lui-même est stocké dans un bucket Amazon S3.

### 2. À quoi sert l'empreinte SHA-256 ?

L'empreinte SHA-256 permet de vérifier l'intégrité du modèle téléchargé.

Elle garantit que le fichier récupéré depuis S3 correspond exactement au fichier attendu.

Si quelqu'un remplace le fichier dans S3 sans modifier `deploy/modele.env`, l'empreinte calculée ne correspondra plus à celle attendue. Le déploiement détectera cette différence et échouera, empêchant ainsi l'utilisation d'un fichier modifié ou corrompu.

### 3. Pourquoi utiliser une URL d'envoi plutôt que des identifiants AWS dans Colab ?

Pour des raisons de sécurité.

L'URL pré-signée générée dans CloudShell permet à Colab d'envoyer directement le fichier vers S3 sans avoir besoin de connaître les identifiants AWS (Access Key et Secret Key).

Cela permet :

- De ne pas exposer les identifiants AWS dans Google Colab.
- De limiter les permissions à une opération précise.
- De limiter la durée de validité de l'autorisation d'envoi.

C'est une méthode plus sécurisée pour transférer un modèle depuis un environnement externe.

### 4. À quoi sert le versionnage du bucket si le chemin S3 contient déjà `v1` et `v2` ?

Les dossiers `v1` et `v2` permettent de distinguer les versions des modèles dans l'organisation des fichiers.

Le versionnage du bucket S3 est différent : il conserve plusieurs versions d'un même objet lorsqu'il est modifié ou remplacé, même si son chemin reste identique.

Il permet donc de récupérer une ancienne version d'un fichier supprimé ou écrasé accidentellement.

### 5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir avec 20 versions ?

Le retour à v1 a été rapide parce que le modèle v1 était déjà présent dans Ollama sur l'instance EC2.

Il n'était donc pas nécessaire de télécharger à nouveau le fichier depuis S3. Le système a simplement réutilisé le modèle déjà disponible et modifié la configuration du déploiement.

Avec 20 versions successives, il faudrait prévoir :

- Une politique de conservation des modèles.
- Un espace disque suffisant sur l'instance EC2.
- Un nettoyage automatique des anciennes versions inutilisées.
- Une stratégie de sauvegarde et de restauration.
- Un système permettant de sélectionner facilement la version à déployer.

### 10.4 — Basculer en direct

Cela explique pourquoi il faut parfois attendre **plus d'une minute après un redémarrage ou un changement de version**.

Voici ce qui se passe :

1. Tu exécutes la commande de déploiement (`docker compose up -d`).
2. L'application redémarre.
3. Au démarrage, elle recalcule l'index RAG à partir des documents. Cela prend environ **40 secondes** sur une instance `t3.large`.
4. Pendant ce calcul, Ollama est occupé et ne peut pas répondre normalement.
5. Si tu demandes une nouvelle bascule pendant ce temps, elle peut être retardée.

**Que faire concrètement ?**

Après chaque bascule v1/v2 :

- Attends environ une minute.
- Actualise la page de l'application.
- Pose une question.
- Vérifie l'identifiant du modèle affiché dans l'en-tête et sous la réponse.

Ce délai est donc un temps de stabilisation, pas une étape supplémentaire à exécuter.
## Bonus B — Déploiement du modèle v2

### 1. Empreinte SHA-256

MODEL_SHA256=72e35a3f20d27f5bf500fc84bac8b3fa82b147933c215238aa55964a5cfb3f63
### 2. Date de dépôt du modèle dans S3

Capture d’écran de la commande `aws s3api list-object-versions` exécutée dans CloudShell.

### 3. Déploiement du modèle

Capture d’écran de l’étape « Déployer le modèle » du pipeline de la partie 7, montrant :
`/opt/llm/.modele-en-cours.gguf: OK`

### 4. Vérification de l’application

Capture d’écran de l’interface répondant à une question sur mon sujet, avec `NOM:v2` visible dans l’en-tête.
