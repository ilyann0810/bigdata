# ⚡ Fiche 5 — SPARK : Fondamentaux & RDD

> **Durée cible : 10 minutes** — ⭐ Sujet à fort TP, à réviser en priorité
> Sources : `Spark fundamentals and RDD.pdf` · **TP : `Exercises_PySpark.docx`**

---

## 🎯 Plan minuté

| Temps | Section | Contenu |
|:---:|---------|---------|
| 0-1 min | Intro | Qu'est-ce que Spark, pourquoi il existe |
| 1-3 min | Spark vs MapReduce | Le "in-memory" |
| 3-5 min | Les RDD | Définition, transformations vs actions |
| 5-8 min | **TP PySpark** | Les exercices réalisés |
| 8-9 min | Écosystème Spark | SQL, Streaming, MLlib, GraphX |
| 9-10 min | Conclusion | Résumé + transition |

---

## 📝 Script oral

### ▶️ Intro (0-1 min)

« **Apache Spark** est un **moteur de traitement de données distribué et en mémoire** (*in-memory*), conçu pour le calcul rapide sur de gros volumes et les algorithmes itératifs. Il est apparu en 2014 et est devenu le standard du calcul Big Data.

Sa grande idée, c'est de **garder les données en mémoire** entre les étapes de calcul, au lieu d'écrire sur disque comme MapReduce. Résultat : il peut être **jusqu'à 100 fois plus rapide**.

Je vais d'abord le comparer à MapReduce, expliquer le concept central de **RDD**, puis vous montrer les exercices PySpark qu'on a faits. »

### ▶️ Spark vs MapReduce (1-3 min)

« MapReduce avait trois grosses limites :
1. il **écrit sur disque** entre chaque étape Map et Reduce → lent ;
2. il est **mal adapté aux algorithmes itératifs** (machine learning, graphes) qui relisent les mêmes données en boucle ;
3. il est **rigide** : tout doit s'exprimer en Map + Reduce.

Spark résout ça en travaillant **en mémoire** et en proposant une API riche dans plusieurs langages (Python, Scala, Java, R). Il ne remplace pas Hadoop : il peut tourner **sur HDFS et via YARN**, mais il remplace avantageusement MapReduce comme moteur de calcul. »

### ▶️ Les RDD (3-5 min)

« Le concept fondateur de Spark, c'est le **RDD** — *Resilient Distributed Dataset*. C'est une **collection d'objets distribuée et immuable**, répartie sur les nœuds du cluster.

- **Resilient** (résilient) : si une partition est perdue, Spark sait la **recalculer** grâce au *lineage* (l'historique des transformations).
- **Distributed** : réparti sur le cluster.
- **Dataset** : une collection de données.

Sur un RDD, il y a **deux types d'opérations** :
- Les **transformations** (map, filter, flatMap, distinct, union…) : elles créent un nouveau RDD mais sont **lazy** — elles ne s'exécutent pas tout de suite, Spark construit juste un plan (un DAG).
- Les **actions** (reduce, collect, count, aggregate…) : elles **déclenchent réellement** le calcul et renvoient un résultat.

Cette **évaluation paresseuse** (lazy evaluation) permet à Spark d'**optimiser** tout l'enchaînement avant de l'exécuter. »

### ▶️ TP PySpark (5-8 min)

« Dans le TP, on a programmé en **PySpark**. On lançait Spark soit via le **cluster Docker**, soit via **Google Colab**, en créant d'abord une **SparkSession**.

On a fait une série d'exercices de niveau basique sur les RDD :
1. **Créer un RDD** et lui appliquer un `map` pour transformer chaque élément.
2. **Filtrer** des éléments avec `filter`.
3. Combiner des RDD avec `union` et dédupliquer avec `distinct`.
4. Calculer une **somme avec `reduce`**.
5. Comprendre la différence entre **`map` et `flatMap`** — flatMap "aplatit" les résultats, très utile pour découper des phrases en mots par exemple.
6. Utiliser **`aggregate`** pour calculer en un seul passage la somme, la somme des carrés et le compte.

Concrètement, ça m'a fait manipuler la **programmation fonctionnelle distribuée** : on enchaîne des transformations (lazy), et c'est l'action finale (comme `collect` ou `reduce`) qui déclenche tout le calcul sur le cluster. Au niveau avancé, on a aussi travaillé sur les **pair RDD** (paires clé-valeur), base des agrégations type `reduceByKey`. »

### ▶️ Écosystème Spark (8-9 min)

« Spark, ce n'est pas que les RDD, c'est tout un écosystème unifié :
- **Spark SQL** : requêtes SQL et DataFrames sur données structurées.
- **Spark Streaming** : traitement de flux temps réel.
- **MLlib** : bibliothèque de machine learning.
- **GraphX** : traitement de graphes.

Tout repose sur le même moteur, ce qui permet de combiner batch, streaming et ML dans une seule application. »

### ▶️ Conclusion (9-10 min)

« Pour résumer : Spark est un moteur **in-memory** bien plus rapide que MapReduce, bâti sur le **RDD** — une collection distribuée immuable avec transformations *lazy* et actions. Dans le TP on a manipulé ces RDD en PySpark. Et au-dessus des RDD, Spark offre SQL, Streaming, ML et GraphX — j'ai d'ailleurs une fiche dédiée à Spark SQL et aux DataFrames qu'on a utilisés dans d'autres labs. »

---

## 🔧 Le TP en détail (`Exercises_PySpark.docx`)

**Objectif :** maîtriser les opérations de base sur les RDD en PySpark.

**Environnement :** PySpark via cluster Docker **ou** Google Colab.

**Mise en route :**
```python
from pyspark.sql import SparkSession
spark = SparkSession.builder.appName("TP").getOrCreate()
sc = spark.sparkContext
```

**Exercices Level -1 (basiques) :**
```python
# 1. Créer un RDD + map
rdd = sc.parallelize([1, 2, 3, 4, 5])
rdd.map(lambda x: x * 2).collect()              # [2, 4, 6, 8, 10]

# 2. Filter
rdd.filter(lambda x: x % 2 == 0).collect()      # [2, 4]

# 3. Union + distinct
a = sc.parallelize([1, 2, 3]); b = sc.parallelize([3, 4])
a.union(b).distinct().collect()                 # [1, 2, 3, 4]

# 4. Reduce (somme)
rdd.reduce(lambda x, y: x + y)                  # 15

# 5. map vs flatMap
phrases = sc.parallelize(["hello world", "spark rdd"])
phrases.flatMap(lambda s: s.split(" ")).collect()   # ['hello','world','spark','rdd']

# 6. Aggregate (somme, somme des carrés, count en un passage)
rdd.aggregate((0, 0, 0),
    lambda acc, x: (acc[0]+x, acc[1]+x*x, acc[2]+1),
    lambda a, b: (a[0]+b[0], a[1]+b[1], a[2]+b[2]))
```

**Level 2 (avancé) :** scripts plus complexes et **pair RDD** (clé-valeur) → `reduceByKey`, `groupByKey`.

**Ce qu'on a appris :** créer des RDD, enchaîner transformations (lazy) et actions, comprendre map vs flatMap, l'agrégation distribuée, la programmation fonctionnelle sur cluster.

---

## 🧠 Points clés à ne pas oublier

- Spark = moteur **in-memory**, ~**100× plus rapide** que MapReduce sur l'itératif.
- Tourne **sur HDFS + YARN** (remplace MapReduce, pas Hadoop).
- **RDD** = *Resilient Distributed Dataset* : distribué, **immuable**, recalculable (*lineage*).
- **Transformations** (map, filter, flatMap, union, distinct) = **lazy**.
- **Actions** (reduce, collect, count, aggregate) = déclenchent le calcul.
- **Lazy evaluation** → Spark optimise le DAG avant d'exécuter.
- `map` (1→1) vs `flatMap` (1→N, aplati).
- Écosystème : **Spark SQL, Streaming, MLlib, GraphX**.
- Point d'entrée : **SparkSession** / **SparkContext (sc)**.

---

## 🔍 Pour aller plus loin (anticiper le jury)

### ① Le Lineage (lignage) : comment Spark recalcule après une panne
Chaque RDD **mémorise comment il a été construit** à partir du RDD précédent (la suite des transformations) = le **lineage**, représenté par un **DAG** (graphe acyclique dirigé). Si une partition est perdue (machine en panne), Spark **rejoue uniquement les transformations** nécessaires pour la reconstruire, **sans tout recalculer**. C'est ça le « **Resilient** » de RDD — pas de réplication des données comme HDFS, mais une **recette de reconstruction**.

### ② Transformations Narrow vs Wide (LE concept clé)
- **Narrow** (étroite) : chaque partition d'entrée alimente **une seule** partition de sortie (`map`, `filter`). Pas de déplacement de données entre machines → **rapide**.
- **Wide** (large) : une partition de sortie dépend de **plusieurs** partitions d'entrée (`groupByKey`, `reduceByKey`, `join`). Ça déclenche un **shuffle** : redistribution des données sur le réseau → **coûteux**.
- Spark découpe le DAG en **stages** aux frontières des shuffles. Savoir ça = comprendre pourquoi certains jobs sont lents.

### ③ Pourquoi la lazy evaluation est-elle utile concrètement ?
Comme rien ne s'exécute avant une **action**, Spark voit **tout l'enchaînement** d'un coup et peut l'**optimiser** : fusionner des opérations, éliminer des calculs inutiles, regrouper les narrow transformations dans un même stage. Sans lazy eval, il exécuterait chaque étape bêtement l'une après l'autre.

### ④ reduceByKey vs groupByKey (question piège classique)
Les deux regroupent par clé, mais :
- **`reduceByKey`** agrège **localement sur chaque nœud avant** le shuffle → moins de données transférées → **efficace**.
- **`groupByKey`** envoie **tout** sur le réseau puis agrège → **gaspilleur**.
→ Toujours préférer `reduceByKey` quand c'est possible. Excellent à placer à l'oral.

### ⑤ persist() / cache() : pourquoi et quand
Par défaut, un RDD est **recalculé à chaque action** (à cause de la lazy eval). Si on réutilise le même RDD plusieurs fois (ex : algo itératif, ML), on le **met en cache en mémoire** avec `.cache()` ou `.persist()` → on évite de tout recalculer. C'est un des grands intérêts du *in-memory* de Spark.

### ⑥ RDD vs DataFrame : quand utiliser quoi
RDD = bas niveau, contrôle fin, données **non structurées**. DataFrame = haut niveau, **optimisé par Catalyst**, données structurées. En pratique on privilégie les DataFrames (voir [fiche 6](06-spark-sql-dataframes.md)) sauf besoin spécifique bas niveau.

---

## ❓ Questions probables du jury + réponses

**Q : Qu'est-ce qu'Apache Spark ?**
R : Un moteur de traitement distribué **en mémoire**, pour le batch, le streaming, le ML et les graphes. Évolution de MapReduce, beaucoup plus rapide et flexible.

**Q : Pourquoi Spark est plus rapide que MapReduce ?**
R : Il garde les données **en mémoire** entre les étapes au lieu d'écrire sur disque, idéal pour les algorithmes itératifs.

**Q : Qu'est-ce qu'un RDD ?**
R : *Resilient Distributed Dataset* — une collection d'objets **distribuée et immuable**, recalculable en cas de perte grâce au *lineage*.

**Q : Différence entre transformation et action ?**
R : Une **transformation** (map, filter…) crée un nouveau RDD et est **lazy**. Une **action** (collect, reduce, count…) déclenche réellement le calcul et renvoie un résultat.

**Q : Qu'est-ce que la lazy evaluation et son intérêt ?**
R : Spark n'exécute pas les transformations immédiatement, il construit un plan (DAG). Ça lui permet d'**optimiser** l'ensemble avant exécution.

**Q : map vs flatMap ?**
R : `map` renvoie un élément par entrée (1→1) ; `flatMap` peut en renvoyer plusieurs et **aplatit** le résultat (1→N), ex. découper des phrases en mots.

**Q : Spark remplace-t-il Hadoop ?**
R : Non. Il remplace **MapReduce** comme moteur de calcul, mais utilise toujours **HDFS** pour le stockage et **YARN** pour les ressources.

**Q : Que veut dire "Resilient" dans RDD ?**
R : En cas de perte d'une partition, Spark la **recalcule** à partir de l'historique des transformations (*lineage*), sans tout refaire.

**Q : Composants de l'écosystème Spark ?**
R : Spark SQL (données structurées), Spark Streaming (flux), MLlib (machine learning), GraphX (graphes).
