# Biopics 1915–2014 : quelles vies raconte-t-on, et que rapportent-elles ?

**Équipe :** Imran Charkaoui · Statistiques exploratoires · 16 et 17 décembre 2026

**Jeu de données :** `biopics`, films biographiques ([fiche](catalogue/biopics/FICHE.md))

## Question

Qui les films biographiques choisissent-ils de raconter, et ces choix sont-ils liés à ce que les films rapportent ? Trois questions de départ :

1. Les recettes en salles aux États-Unis d'un biopic varient-elles selon le type de personne racontée (sportif, musicien, criminel, écrivain…) ?
2. Quelle part des personnes racontées sont des femmes ? Cette part a-t-elle augmenté entre 1915 et 2014, et dépend-elle du type de personne ?
3. Les films britanniques et américains racontent-ils les mêmes types de personnes, et rapportent-ils autant au box-office américain ?

## Jeu de données

Données de FiveThirtyEight compilées à partir d'IMDb (licence CC BY 4.0) : une ligne est une personne réelle racontée dans un biopic, donc un film qui raconte plusieurs vies occupe plusieurs lignes. **Aucune ligne n'a été retirée** : les 761 lignes (761 sujets) sont toutes gardées, et on en tire une table de **672 films** (un film = un titre et un réalisateur, à cause de quatre remakes), dont **383 avec une recette connue**.

## Reproduire l'analyse

```bash
git clone https://github.com/Imranch4/stats-exploratoires-imran.git
cd stats-exploratoires-imran
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*. Le notebook n'utilise que des chemins relatifs, s'exécute en une trentaine de secondes, et ses tirages au hasard sont reproductibles (graine fixée à 2026). Les figures ci-dessous sont enregistrées par le notebook dans `figures/`.

## Résultats clés

1. **Les recettes varient selon le type de personne racontée, mais l'effet est limité et en partie dû à l'origine du film.** Parmi les 336 films à un seul sujet dont la recette est connue, la médiane des biopics de sportifs est de 17,9 M\$, contre 1,2 M\$ pour ceux d'écrivains. Une ANOVA sur le logarithme des recettes rejette l'égalité des types (p = 0,0044), mais le type n'explique que 6,5 % de la variance (η² = 0,065). Une partie de cet écart vient de l'origine du film, mais parmi les seuls films américains, les biopics d'écrivains restent loin derrière ceux de sportifs : 0,53 M\$ de médiane (8 films) contre 18,4 M\$ (37 films).
2. **Environ une femme pour trois hommes, sans progrès en un siècle, mais avec de grands écarts selon le type.** Les femmes représentent 23,3 % des sujets (177 sur 761), entre 19,5 % et 25,3 % selon la période (khi-deux, p = 0,86). Leur part va de 2,2 % chez les militaires à 35,3 % dans les arts et le spectacle (khi-deux, p = 3,6 × 10⁻⁸, V de Cramér = 0,26).
3. **Les films britanniques ne racontent pas les mêmes vies et rapportent beaucoup moins aux États-Unis.** Ils racontent trois fois plus d'écrivains que les films américains (14,4 % des sujets contre 4,9 %) et presque jamais de sportifs (1,4 % contre 13,1 %). Leur médiane de recettes est de 1,22 M\$, contre 9,59 M\$ pour les films américains. L'origine est donc une variable confondante du lien entre le type et les recettes.

![Nombre de biopics par décennie et part des femmes parmi les sujets, par période](figures/evolution_biopics_femmes.png)

*Lecture :* le nombre de biopics a presque triplé entre les années 1950 (65 films) et les années 2000 (182 films). Pendant ce temps, la part des femmes parmi les sujets est restée entre 19,5 % et 25,3 %, autour de sa valeur globale de 23,3 %, et un khi-deux ne montre aucun lien entre la période et le sexe (p = 0,86) : les biopics sont devenus plus nombreux, pas plus féminins.

## Limites

- **Un échantillon sélectionné, aux recettes souvent manquantes.** Les critères de sélection de FiveThirtyEight et le codage du type et du sexe ne sont pas documentés. Les recettes manquent pour 43 % des films, et pour 93 % des films sortis avant 1960 : les résultats sur les recettes décrivent surtout les films sortis depuis 1980.
- **Une mesure partielle des recettes.** On ne connaît que le box-office américain, en dollars courants non corrigés de l'inflation, ce qui désavantage les films britanniques et rend fragiles les comparaisons entre époques.
- **Des associations, pas des causes.** L'origine du film explique une partie du lien entre le type et les recettes, et d'autres variables absentes (budget, nombre de salles, vedettes, distributeur) peuvent jouer le même rôle. L'ANOVA ne dit pas quels types diffèrent deux à deux, et un test non significatif ne prouve pas l'absence de différence.

## Répartition du travail

Travail individuel : toutes les parties du notebook (0 à 6) et ce README. L'aide d'un assistant IA est déclarée dans la section suivante.

## Usage de l'IA

J'ai utilisé Claude, l'assistant IA d'Anthropic, pendant les deux jours du projet. Je lui ai demandé d'améliorer la qualité du code des graphiques et des visualisations, d'ajouter des commentaires pour faciliter leur compréhension, de corriger les fautes d'orthographe, ainsi que de m'aider à identifier et à résoudre certaines erreurs dans le code et les commandes GitHub.

## Sources

- Données : FiveThirtyEight. *'Straight Outta Compton' Is The Rare Biopic Not About White Dudes*, données `biopics/biopics.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0. Version du cours : [catalogue/biopics](catalogue/biopics/FICHE.md), extraction du 15/12/2026.
