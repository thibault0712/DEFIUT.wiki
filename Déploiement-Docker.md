### Prérequis
Avant de pouvoir déployer le site, vous devez avoir docker et docker-compose d'installer sur votre serveur. Si vous êtes sur debian ou ubuntu, vous pouvez suivre ces explications

**Installation des dépendances**
```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
```

**Ajoute de la clef GPG Docker**
```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

**Ajout du repository Docker**
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**Installation de Docker Engine**
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

_**Note :** Fortement inspiré du tuto de [Stephane Robert](https://blog.stephane-robert.info/docs/conteneurs/moteurs-conteneurs/docker/installation/)_

### Télécharger le docker-compose.yml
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

### Mettre à jour le site
```bash
docker compose pull
docker compose down
docker compose up -d
```