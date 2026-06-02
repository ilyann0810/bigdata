# 📊 Fiche 6 — SPARK SQL & DataFrames

> **Durée cible : 10 minutes** — ⭐ Sujet à TRÈS fort TP/projet (2 labs + 1 projet), priorité maximale
> Sources : `Spark DFs.pdf` · **TP : `lab 1 missing Data.docx`, `lab 2 DataFrames.docx`, projet `lab revenue.pptx`**

---

## 🎯 Plan minuté

| Temps | Section | Contenu |
|:---:|---------|---------|
| 0-1 min | Intro | Spark SQL et les DataFrames |
| 1-3 min | DataFrames vs RDD | Pourquoi les DataFrames |
| 3-4 min | Optimisations | Catalyst & Tungsten |
| 4-8 min | **TP / Projet** | Lab 1, Lab 2, projet Revenue |
| 8-9 min | Cas d'usage | Quand utiliser quoi |
| 9-10 min | Conclusion | Résumé + transition |

---

## 📝 Script oral

### ▶️ Intro (0-1 min)

« **Spark SQL** est le module de Spark qui permet de travailler avec des **données structurées et semi-structurées**. Il introduit le concept central de **DataFrame** : une table distribuée organisée en colonnes nommées, exactement comme une table SQL ou un DataFrame Pandas, mais **répartie sur un cluster**.

Son gros avantage : on peut interroger les données soit avec des **requêtes SQL**, soit avec une **API de programmation**, et lire/écrire facilement des formats comme **JSON, Parquet ou Hive**.

Je vais expliquer pourquoi les DataFrames sont supérieurs aux RDD, les optimisations Catalyst et Tungsten, puis vous montrer les deux labs et le projet qu'on a réalisés. »

### ▶️ DataFrames vs RDD (1-3 min)

« Au-dessus des RDD, Spark a introduit les **DataFrames**. La différence essentielle :
- Un **RDD** manipule des objets bruts — Spark ne connaît pas leur structure interne.
- Un **DataFrame** a un **schéma** : Spark sait qu'il y a une colonne "nom", une colonne "salaire" de type entier, etc.

Cette connaissance du schéma permet à Spark d'**optimiser automatiquement** les requêtes. En plus, l'API DataFrame est **plus simple et plus expressive** : on écrit `df.groupBy("sport").avg("salary")` au lieu d'un code RDD verbeux. Et un même DataFrame est **interopérable** avec Python, R, Scala. C'est pour ça qu'aujourd'hui on privilégie les DataFrames pour les données structurées. »

### ▶️ Optimisations Catalyst & Tungsten (3-4 min)

« Deux moteurs rendent Spark SQL performant :
- **Catalyst** : c'est l'**optimiseur de requêtes**. Quand on écrit une requête, il construit un plan logique, puis le **réécrit et l'optimise** automatiquement (réorganiser les filtres, éliminer des colonnes inutiles…).
- **Tungsten** : c'est le moteur d'**exécution physique**. Il optimise l'usage de la **mémoire et du CPU** (gestion mémoire hors-tas, génération de code).

Grâce à ces deux moteurs, même du code DataFrame "naïf" devient très efficace. »

### ▶️ TP / Projet (4-8 min)

« On a fait **deux labs et un projet** sur les DataFrames.

**Lab 1 — Gestion des données manquantes.** L'objectif était d'apprendre à nettoyer des données. On chargeait un CSV avec des valeurs nulles, on l'explorait avec `show()`, `printSchema()`, `describe()`. Puis on calculait des **agrégations** : le salaire moyen par sport, le min et le max par sport. Et surtout, on traitait les **valeurs manquantes** de plusieurs façons :
- supprimer les lignes avec des nulls (`drop()`),
- garder seulement les lignes avec au moins 2 valeurs non nulles,
- remplir les nulls (`fillna`) — les textes par "unknown", les nombres par 0,
- et même remplir le salaire manquant par le **salaire moyen** calculé.

**Lab 2 — DataFrames financiers et dates.** Là on travaillait sur des données boursières. On chargeait le CSV avec **inférence de schéma**, on supprimait des colonnes inutiles, on calculait le **prix d'ouverture moyen par action**, on triait. La partie clé, c'était les **fonctions de date/temps** : `year`, `month`, `dayofmonth`, `weekofyear`, `format_number`… On a créé une **UDF** (fonction définie par l'utilisateur) pour ajouter une colonne, et on calculait des moyennes/max/min **par année et par semaine**.

**Projet — Analyse des revenus de magasins.** C'était le plus complet. On avait les **revenus mensuels d'une chaîne de magasins de souvenirs dans 13 villes françaises** (Paris, Lyon, Marseille, Nice…), chaque magasin identifié comme "Paris_1", "Paris_2", etc. On devait calculer **5 statistiques** :
1. le revenu mensuel moyen toutes branches confondues,
2. le revenu mensuel moyen **par ville**,
3. le revenu total **par ville** sur l'année,
4. le revenu total **par magasin** sur l'année,
5. et le **magasin le plus performant chaque mois**.

C'est typiquement un travail de `groupBy` + agrégations sur des DataFrames. »

### ▶️ Cas d'usage (8-9 min)

« Quand utiliser quoi : on prend les **RDD** quand on a des données non structurées ou un contrôle fin du bas niveau ; on prend les **DataFrames / Spark SQL** dès que les données sont structurées — c'est plus simple, plus lisible et **plus rapide** grâce à Catalyst et Tungsten. En pratique, 90% du travail analytique se fait en DataFrames. »

### ▶️ Conclusion (9-10 min)

« Pour résumer : Spark SQL apporte les **DataFrames** — des tables distribuées avec schéma — interrogeables en SQL ou via une API, optimisées par **Catalyst** et **Tungsten**. On l'a beaucoup pratiqué : nettoyage de données manquantes, analyse temporelle financière, et un projet complet d'analyse de revenus de magasins. C'est l'outil que j'utiliserais en priorité pour toute analyse de données structurées. »

---

## 🔧 Les TP / projet en détail

### Lab 1 — Missing Data (`lab 1 missing Data.docx`)
**Objectif :** gérer les valeurs manquantes dans un DataFrame.
```python
df = spark.read.csv("missing-data.csv", header=True, inferSchema=True)
df.show(); df.printSchema(); df.describe().show()

df.groupBy("sport").avg("salary").show()                 # salaire moyen / sport
df.groupBy("sport").agg(min("salary"), max("salary")).show()

df.na.drop().show()                                       # supprimer lignes avec null
df.na.drop(thresh=2).show()                               # ≥ 2 valeurs non nulles
df.na.drop(subset=["Salary"]).show()                      # null seulement sur Salary
df.na.fill("unknown").na.fill(0).show()                   # remplir textes/nombres
# remplir Salary manquant par la moyenne
mean_salary = df.select(mean("Salary")).collect()[0][0]
df.na.fill({"Salary": mean_salary}).show()
```

### Lab 2 — DataFrames financiers (`lab 2 DataFrames.docx`)
**Objectif :** analyse temporelle de données boursières + UDF.
```python
df = spark.read.csv("finance.csv", header=True, inferSchema=True)
df = df.drop("adj_close", "_c0")
df.filter("exchange = 'NASDAQ'").groupBy("stock").avg("open").orderBy(desc("avg(open)")).show()

from pyspark.sql.functions import year, month, dayofmonth, weekofyear, format_number, date_format
df.groupBy(year("date")).agg(avg("open"), max("high"), min("low")).show()
df.groupBy(weekofyear("date")).agg(format_number(avg("volume"), 2)).show()
# + UDF pour ajouter une colonne dérivée
```

### Projet — Shop Revenue (`lab revenue.pptx`)
**Données :** `shopsRevenueInputData.zip` — 14 fichiers texte, 13 villes FR, revenus mensuels sur 1 an. Identifiant = `ville_i` (ex. `Paris_1`, `Paris_2`, `Lyon`).
**5 statistiques à calculer :**
1. revenu mensuel moyen (toutes branches),
2. revenu mensuel moyen **par ville**,
3. revenu total **par ville** / an,
4. revenu total **par magasin** / an,
5. **meilleur magasin par mois**.
**Bonus :** certification AWS Cloud Practitioner (deadline 14/01/2026).
→ Techniques : lecture multi-fichiers, parsing, `groupBy` + `agg`, tri, `max` par groupe.

**Ce qu'on a appris :** chargement CSV/texte avec schéma, exploration, agrégations `groupBy`, gestion des nulls, fonctions de date, UDF, analyse statistique réelle.

---

## 🧠 Points clés à ne pas oublier

- **Spark SQL** = module pour données **structurées/semi-structurées**.
- **DataFrame** = table distribuée avec **schéma** (colonnes nommées + types).
- DataFrame > RDD pour le structuré : plus simple, optimisé, interopérable Python/R/Scala.
- Lecture/écriture : **JSON, Parquet, Hive, CSV**.
- **Catalyst** = optimiseur de requêtes (plan logique).
- **Tungsten** = moteur d'exécution (mémoire/CPU).
- Opérations clés : `show()`, `printSchema()`, `describe()`, `groupBy().agg()`, `na.drop()`, `na.fill()`, `orderBy()`.
- Fonctions date : `year`, `month`, `weekofyear`, `format_number`.
- **UDF** = fonction définie par l'utilisateur.

---

## 🔍 Pour aller plus loin (anticiper le jury)

### ① Comment Catalyst optimise réellement une requête (les 4 étapes)
Quand tu écris une requête DataFrame/SQL, Catalyst passe par :
1. **Plan logique non résolu** → il vérifie les noms de colonnes, types (analyse).
2. **Optimisation logique** : ex. **predicate pushdown** (pousser les filtres au plus tôt pour lire moins de données), élimination de colonnes inutiles.
3. **Plans physiques** : il génère plusieurs façons d'exécuter et choisit la moins coûteuse (cost-based).
4. **Génération de code** (via Tungsten) : du bytecode Java optimisé.
→ Résultat : même un code « naïf » devient efficace. C'est pourquoi DataFrame > RDD en perf.

### ② Pourquoi Parquet plutôt que CSV ?
Parquet est un format **colonnaire** (les valeurs d'une colonne sont stockées ensemble). Avantages :
- **Lecture sélective** : si tu ne lis que 2 colonnes sur 50, Parquet ne lit que ces 2 colonnes → énorme gain.
- **Compression** bien meilleure (valeurs similaires regroupées).
- **Schéma intégré** dans le fichier.
→ CSV = lisible mais lent et volumineux ; Parquet = standard pour le Big Data. Bon réflexe à citer.

### ③ DataFrame vs Dataset vs RDD (les 3 API)
- **RDD** : objets bruts, pas de schéma, pas d'optimisation Catalyst.
- **DataFrame** : table avec schéma, optimisée, mais pas de vérification de type à la compilation (Python).
- **Dataset** (Scala/Java) : DataFrame **typé** → erreurs détectées à la compilation. En PySpark, on utilise surtout les **DataFrames**.

### ④ Le piège des UDF (à savoir nuancer)
Une **UDF** (qu'on a écrite au Lab 2) est puissante MAIS **Catalyst ne peut pas l'optimiser** (c'est une boîte noire pour lui), et en Python elle ajoute un coût de sérialisation. **Bonne pratique** : préférer les **fonctions intégrées** (`year()`, `when()`, etc.) quand elles existent, et ne recourir aux UDF que si nécessaire.

### ⑤ Lazy evaluation aussi sur les DataFrames
Comme les RDD, les opérations DataFrame sont **lazy** : `select`, `filter`, `groupBy` ne s'exécutent qu'au moment d'une **action** (`show()`, `collect()`, `count()`, écriture). C'est ce qui laisse Catalyst optimiser tout le plan d'un coup.

### ⑥ Lien avec le projet Shop Revenue
Les 5 statistiques du projet sont des cas d'école de DataFrames :
- moyennes par ville/magasin → `groupBy().avg()`
- totaux annuels → `groupBy().sum()`
- meilleur magasin par mois → `groupBy(mois)` + **window function** (`row_number().over(Window.partitionBy("mois").orderBy(desc("revenu")))`) ou jointure sur le max.
→ Savoir dire « window function » impressionne le jury.

---

## ❓ Questions probables du jury + réponses

**Q : Qu'est-ce que Spark SQL ?**
R : Le module de Spark pour les données structurées : DataFrames + requêtes SQL + lecture/écriture JSON/Parquet/Hive.

**Q : Qu'est-ce qu'un DataFrame ?**
R : Une collection distribuée organisée en **colonnes nommées avec un schéma**, comme une table SQL répartie sur le cluster.

**Q : Différence entre RDD et DataFrame ?**
R : Le RDD manipule des objets bruts sans structure connue ; le DataFrame a un **schéma**, ce qui permet à Spark d'**optimiser** et offre une API plus simple.

**Q : Qu'est-ce que Catalyst ?**
R : L'**optimiseur de requêtes** de Spark SQL : il construit et réécrit le plan logique pour le rendre efficace.

**Q : Qu'est-ce que Tungsten ?**
R : Le moteur d'**exécution physique** qui optimise l'usage mémoire et CPU (gestion mémoire, génération de code).

**Q : Comment gérer les valeurs manquantes dans un DataFrame ?**
R : `na.drop()` pour supprimer les lignes, `na.fill()` pour remplir (par 0, "unknown" ou la moyenne), avec options `thresh`/`subset`.

**Q : Qu'est-ce qu'une UDF ?**
R : *User Defined Function* — une fonction personnalisée appliquée à une colonne quand les fonctions intégrées ne suffisent pas.

**Q : Comment calculer une moyenne par groupe ?**
R : `df.groupBy("colonne").avg("valeur")` ou `df.groupBy(...).agg(avg(...), max(...), min(...))`.

**Q : Quels formats Spark SQL peut-il lire ?**
R : CSV, JSON, **Parquet** (colonnaire, optimisé), tables Hive, etc.

**Q : (Projet) Comment trouver le meilleur magasin par mois ?**
R : Grouper par mois, puis prendre le `max` du revenu (window function ou jointure sur le max), pour identifier le magasin gagnant de chaque mois.
