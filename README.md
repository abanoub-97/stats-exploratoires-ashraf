# Le test de Bechdel au cinéma : recettes et évolution par décennie

Équipe : Abanoub Ashraf · Statistiques exploratoires · 17 décembre 2026

Jeu de données : bechdel ([fiche](catalogue/bechdel/FICHE.md))

## Question

Je veux savoir si les films qui réussissent le test de Bechdel rapportent autant d'argent que les autres. Je veux aussi voir comment la part de films qui réussissent le test change selon les décennies.

Questions de départ :
1. Les recettes mondiales sont-elles différentes entre les films qui réussissent le test et ceux qui échouent ?
2. Comment la part de films qui réussissent le test change-t-elle par décennie ?

## Jeu de données

Les données viennent de FiveThirtyEight (licence CC BY 4.0). Une ligne est un film sorti entre 1970 et 2013. Le fichier a 1 794 films. J'en garde 1 783 après avoir enlevé les lignes avec des valeurs manquantes.

## Reproduire l'analyse

```bash
git clone https://github.com/abanoub-97/stats-exploratoires-ashraf.git
cd stats-exploratoires-ashraf
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. Les films qui réussissent le test rapportent un peu moins. La médiane des recettes mondiales est de 80,9 M USD contre 109,9 M USD (en dollars de 2013). La différence est petite (test de Mann-Whitney, p < 0,001).
2. La part de films qui réussissent le test augmente avec le temps : 26,4 % dans les années 1970, 48,6 % dans les années 2000 et 44,8 % dans les années 2010.
3. Le budget compte aussi. Les films avec un gros budget réussissent moins le test (33,2 % contre 51,7 % pour les petits budgets). Le budget et les recettes sont liés (corrélation de Spearman : 0,699).

![Recettes mondiales selon la réussite au test](figures/recettes_selon_test.png)

*Lecture : la boîte des films qui réussissent le test est plus basse, mais les deux boîtes se chevauchent beaucoup.*

![Part de films qui réussissent le test par décennie](figures/reussite_par_decennie.png)

*Lecture : la part de films qui réussissent le test monte surtout entre les années 1980 et 1990, puis reste proche de la moitié.*

## Limites

- Les données viennent de notes d'internautes sur BechdelTest.com, avec beaucoup plus de films récents. Les résultats ne valent donc pas pour tous les films de 1970 à 2013.
- On ne peut pas parler de cause. Je n'ai pas regardé d'autres variables, comme le genre du film. Le test de Bechdel est aussi très simple : il ne mesure pas la qualité des rôles des femmes.

## Répartition du travail

J'ai fait ce projet seul.

## Usage de l'IA

J'ai utilisé l'IA Claude pour m'aider à écrire et à comprendre le code.

## Sources

- Données : FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : je me suis aidé des exemples des slides du cours du professeur.
