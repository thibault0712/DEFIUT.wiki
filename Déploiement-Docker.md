Le projet inclut un `Dockerfile` et un `docker-compose.yml` prêts à l'emploi.

### Lancer le site
```bash
docker compose up -d --build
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