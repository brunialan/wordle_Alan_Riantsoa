# wordle_solver_Alan_Riantsoa


## Installation locale
```bash
cd ~/Documents
git clone "https://github.com/brunialan/wordle_Alan_Riantsoa.git"
```
## Compilation
```bash
cd ~/Documents/wordle_Alan_Riantsoa
gcc -o bin/main -I include src/main.c src/filters.c   
```

## Lancer le programme

```bash
cd ~/Documents/wordle_Alan_Riantsoa
./bin/main
```
## Fonctionnement
Une fois lancé, le programme charge 2 309 mots cibles de Wordle.Vous pouvez ensuite choisir parmi plusieurs modes de filtrage :
| 1 | Inclure les mots contenant des lettres spécifiques.
| 2 | Exclure les mots contenant des lettres spécifiques.
| 3 | Rechercher une sous-chaîne précise (ex: "ing").
| 4 | Combiner inclusion et exclusion de lettres.

---

## Structure du projet

```text
wordle_Alan_Riantsoa/
├── bin/            # Contient l'exécutable après compilation
├── include/        # Fichiers d'en-tête (.h)
├── ressource/      # Base de données (bdd_wordle.txt)
└── src/            # Code source (.c)
```
