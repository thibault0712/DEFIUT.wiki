## 1. Créer une nouvelle branche

Depuis github cliquer sur votre issues ensuite dans le menu de droite il
y a un lien pas très visible pour créer une nouvelle branche

[Vidéo (sans son oops) sur comment créer une nouvelle branche et travailler dessus si explication pas claire](https://drive.google.com/file/d/1oRYu1ejJJ7WFBtRTtCwkCIRziHS2C2Fr/view?usp=sharing)

```bash
# Partir de la branche principale à jour
git checkout nom de la branche
```

## 2. Développer et commiter

```bash
# Ajouter vos modifications
git add .

# Commiter avec un message clair
git commit -m "feature: description de la fonctionnalité"

# Pousser la branche sur le repository distant
git push origin feature/nom-de-la-fonctionnalite
```

## 3. Créer la Merge Request

1. Rendez-vous sur Github
2. Cliquez sur "Pull Request"
3. Sélectionnez votre branche
4. Remplissez les informations :
   - **Titre** : Résumé clair de la modification
   - **Description** : Détails sur ce qui a été fait et pourquoi
   - **Assignee** : Personne qui doit reviewer
5. Cliquez sur "Create Merge Request"

## 4. Convention de nommage des branches

- `feature/nom-fonctionnalite` : Nouvelle fonctionnalité
- `fix/nom-bug` : Correction de bug
- `refactor/nom-refactoring` : Refactoring de code
- `docs/nom-documentation` : Modification de documentation

## 5. Convention de commits

```
feat: ajout d'une nouvelle fonctionnalité
fix: correction d'un bug
refactor: refactoring du code
docs: modification de documentation
style: formatage, point-virgule manquant, etc.
test: ajout de tests
chore: mise à jour des dépendances, configuration
```