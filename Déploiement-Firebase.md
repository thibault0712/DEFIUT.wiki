## Déploiement Firebase avec GitHub

Firebase propose un service d’hébergement utilisé ici comme environnement de préproduction. Il permet de tester le site dans des conditions proches de la production avant sa mise en ligne.

### Déploiement automatique branche main

- À chaque mise à jour de la branche `main`, une GitHub Action déploie automatiquement le site sur Firebase.

### Déploiement des Pull Requests

- Lors de l’ouverture d’une Pull Request, une autre GitHub Action génère un déploiement temporaire.
- Ce déploiement est accessible via un lien dédié.
- Il permet de vérifier que le projet compile correctement et que les modifications sont bien prises en compte, sans avoir à tester en local.