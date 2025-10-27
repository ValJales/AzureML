# Application de Machine Learning : Prédiction AQI & Analyse d'Image

Ce projet déploie une application web conteneurisée avec Docker. L'application expose deux endpoints de Machine Learning distincts :

1.  Un modèle pour prédire l'Indice de Qualité de l'Air (AQI) à partir de données de polluants.
2.  Un modèle pour analyser une image (type d'analyse non spécifié).

## Prérequis

  * [Docker](https://www.docker.com/get-started) doit être installé et en cours d'exécution sur votre machine.

### 1\. Nettoyage (Optionnel)

Si des versions précédentes du conteneur sont en cours d'exécution, vous pouvez les arrêter et les supprimer en utilisant les commandes suivantes pour éviter les conflits de noms ou de ports.

```bash
# Arrête le conteneur nommé 'aqi-app' s'il existe
docker stop aqi-app 2>/dev/null || true

# Supprime le conteneur nommé 'aqi-app' s'il existe
docker rm aqi-app 2>/dev/null || true

# Alternative : Arrête tous les conteneurs basés sur l'image 'my-ml-app-dual'
docker stop $(docker ps -q --filter ancestor=my-ml-app-dual) 2>/dev/null || true
```

### 2\. Construire l'image Docker

Cette commande construit l'image Docker à partir du `Dockerfile` présent à la racine du projet et la nomme `my-ml-app-dual`.

```bash
docker build -t my-ml-app-dual .
```

### 3\. Lancer le conteneur

Cette commande démarre un conteneur à partir de l'image que vous venez de construire.

```bash
docker run -d -p 8080:80 --name aqi-app my-ml-app-dual
```

## Utilisation : Tester les Endpoints

Une fois le conteneur lancé, l'application est accessible via `http://localhost:8080`.

### Endpoint 1 : Prédiction d'AQI

Cet endpoint (`/predict-aqi`) accepte une charge utile JSON contenant des données de polluants et retourne une prédiction.

**Exemple de requête `curl` :**

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "co": 520.71,
    "no": 2.38,
    "no2": 16.28,
    "o3": 130.18,
    "so2": 47.68,
    "pm2_5": 65.96,
    "pm10": 72.13,
    "nh3": 8.36
  }' \
  http://localhost:8080/predict-aqi
```

### Endpoint 2 : Analyse d'Image

Cet endpoint (`/image`) accepte un fichier image (`multipart/form-data`) pour analyse.

**Exemple de requête `curl` :**

*Note : Cet exemple suppose que vous avez un dossier `image` contenant un fichier `image.jpg` à l'endroit où vous exécutez la commande.*

```bash
curl -X POST \
  -F "imageData=@image/image.jpg" \
  http://localhost:8080/image
```

## Gestion du Conteneur

### Consulter les logs

Pour voir les sorties et les logs de votre application en cours d'exécution :

```bash
docker logs aqi-app
```

Pour suivre les logs en temps réel :

```bash
docker logs -f aqi-app
```

### Arrêter le conteneur

Pour arrêter proprement le conteneur `aqi-app` :

```bash
docker stop aqi-app
```

Si vous souhaitez arrêter tous les conteneurs en cours d'exécution :

```bash
docker stop $(docker ps -q)
```