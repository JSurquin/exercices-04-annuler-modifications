# TP 1.4 – Annuler des modifications

Ce dépôt contient les fichiers de départ pour pratiquer les annulations Git.

## Tâches

1. Modifier `index.html` (ajouter une ligne) **sans** `git add` → annuler avec `git restore`
2. Modifier `style.css` et faire `git add` → retirer du staging avec `git restore --staged`
3. Faire un commit "test" → l'annuler avec `git reset --soft HEAD~1`
4. Recommiter → annuler avec `git reset --hard HEAD~1`
5. Créer un fichier `temp.txt`, utiliser `git clean -n` puis `git clean -f`
