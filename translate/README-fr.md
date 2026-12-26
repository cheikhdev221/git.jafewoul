# Git Jafewoul ⚙️

Une collection de commandes Git très utiles et peu connues.

![Made-In-Senegal](https://github.com/GalsenDev221/made.in.senegal/blob/master/assets/badge.svg)

## Contribuer 🤝🏽

Vous souhaitez également ajouter une commande que vous trouvez utile ?

N'hésitez pas à **[forker](https://github.com/daoodaba975/git.jafewoul/fork)** le projet pour proposer votre contribution ✨

### Configurer votre nom et votre adresse e-mail

```properties
git config --global user.name "votre_nom_utilisateur"
git config --global user.email votre_adresse_email
```

### Créer et basculer vers une branche (en une seule ligne)

```properties
git checkout -b nouvelle_branche
# ou
git switch -c nouvelle_branche
```

### Supprimer une branche présente sur le dépôt distant

```properties
git push origin --delete nom_de_ma_branche_distante
```

### Renommer une branche existante

```properties
git branch -m ancienne_branche nouvelle_branche
```

### Mettre à jour le dépôt local depuis une branche spécifique

```properties
git pull origin ma_branche
```

### Cloner une branche spécifique

```properties
git clone -b nom_de_ma_branche_distante url_du_projet_git
```

### Modifier le message du dernier commit

```properties
git commit --amend
```

### Ajouter des fichiers oubliés au dernier commit

```properties
git add mon_fichier
# ensuite
git commit --amend
```

### Afficher toutes les informations des commits (hash, messages, dates et auteurs)

```properties
git log
```

### Afficher un nombre précis de commits

```properties
# remplacer N par le nombre de commits à afficher
git log -N
```

### Afficher les commits selon une période donnée

```properties
# dates au format AAAA-MM-JJ
git log --since=date --until=date
```

### Afficher les commits regroupés par auteur (utile pour les projets collaboratifs)

```properties
git shortlog
```

### Afficher un navigateur graphique du dépôt

```properties
# peut être considéré comme une interface graphique pour la commande git log
gitk
```

### Annuler le dernier commit (soft)

```properties
# supprime le dernier commit tout en conservant les modifications dans la zone de staging
git reset --soft HEAD^
```

### Annuler les deux derniers commits (soft)

```properties
# supprime les deux derniers commits tout en conservant les modifications dans la zone de staging
git reset --soft HEAD~2
```

### Annuler un commit et supprimer toutes les modifications (hard)

```properties
# supprime les modifications et déplace HEAD vers le commit précédent
git reset --hard HEAD^
```

### Rechercher un mot ou une expression dans les fichiers d'un dépôt Git

```properties
# rechercher toutes les occurrences de "hello"
git grep "hello"
```

### Vérifier l'intégrité d'un dépôt Git avec fsck (File System Check)

```properties
# détecte et signale les objets corrompus ou les liens cassés dans le dépôt
git fsck
```

### Sauvegarder temporairement vos modifications avec un message

```properties
git stash push -m "travail en cours"
```

Sauvegarde temporairement les modifications des fichiers suivis avec un message descriptif. Les fichiers non suivis ne sont pas inclus par défaut.

### Lister toutes les sauvegardes temporaires

```properties
git stash list
```

Affiche la liste des sauvegardes temporaires enregistrées.

### Restaurer et supprimer la dernière sauvegarde temporaire

```properties
git stash pop
```

Restaure la dernière sauvegarde temporaire et la retire de la liste si la restauration réussit.

### Afficher les modifications préparées pour le commit

```properties
git diff --staged
```

Affiche les modifications ajoutées à la zone de staging et prêtes à être validées.

### Afficher les détails du dernier commit

```properties
git show HEAD
```

Affiche les détails du dernier commit, y compris les modifications apportées.

### Identifier l'auteur de chaque ligne d'un fichier

```properties
git blame mon_fichier
```

Affiche l'auteur et le commit associés à chaque ligne du fichier.

### Afficher l'historique des références Git

```properties
git reflog
```

Affiche l'historique des déplacements de HEAD dans le dépôt local.

### Appliquer un commit spécifique à la branche actuelle

```properties
git cherry-pick hash_du_commit
```

Applique les modifications introduites par un commit spécifique à la branche actuelle.

### Annuler les modifications d'un commit spécifique

```properties
git revert hash_du_commit
```

Crée un nouveau commit qui annule les modifications introduites par un autre commit.

### Travailler simultanément sur plusieurs branches

```properties
git worktree add ../autre-dossier autre-branche
```

Crée un autre répertoire de travail lié au même dépôt, permettant de travailler simultanément sur plusieurs branches.