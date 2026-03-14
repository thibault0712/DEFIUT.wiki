### Avant de commencer
Le projet utilise **GitHub Actions** pour builder automatiquement l'image Docker et la publier sur **GitHub Container Registry (GHCR)**.

Pour pouvoir déployer le site internet vous devez uniquement télécharger le `docker-compose.yml` du projet
```bash
wget https://raw.githubusercontent.com/thibault0712/DEFIUT/main/docker-compose.yml
```

### Lancer le site
```bash
docker compose up -d
```

> Le flag `-d` exécute les conteneurs en arrière-plan, `--build` reconstruit l'image si nécessaire.

### Consulter les logs
```bash
docker logs -f DEFIUT
```

### Redémarrer le serveur
```bash
docker compose down
docker compose up -d
```