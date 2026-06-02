# 🎓 Fiches de révision — Soutenance Big Data (Efrei)

> Objectif : être capable de parler **10 minutes** sur n'importe quelle partie, **en intégrant le TP/projet** réalisé dessus.

---

## 📑 Sommaire des fiches

| # | Fiche | Thème | TP/Projet associé | Probabilité* |
|---|-------|-------|-------------------|:---:|
| 1 | [01-hadoop.md](01-hadoop.md) | Hadoop (vue d'ensemble) | TP HDFS (cluster Docker) | ⭐⭐⭐ |
| 2 | [02-hdfs.md](02-hdfs.md) | **HDFS** (stockage) | **TP HDFS** (MovieLens) | ⭐⭐⭐ |
| 3 | [03-yarn.md](03-yarn.md) | YARN (gestion ressources) | TP HDFS (cluster) | ⭐⭐ |
| 4 | [04-hbase.md](04-hbase.md) | **HBase** (NoSQL) | **TP2 HBase** (capteurs IoT) | ⭐⭐⭐ |
| 5 | [05-spark-rdd.md](05-spark-rdd.md) | **Spark RDD** | **Exercices PySpark** | ⭐⭐⭐ |
| 6 | [06-spark-sql-dataframes.md](06-spark-sql-dataframes.md) | **Spark SQL & DataFrames** | **Lab 1, Lab 2, Projet Shop Revenue** | ⭐⭐⭐ |
| 7 | [07-ecosysteme-hadoop.md](07-ecosysteme-hadoop.md) | Écosystème (Hive, Pig, Kafka…) | — théorique | ⭐ |
| 8 | [08-big-data-general.md](08-big-data-general.md) | Big Data général (5V, NoSQL, Cloud) | — théorique | ⭐⭐ |

\* *Probabilité estimée d'être interrogé = liée à l'existence d'un TP/projet pratique. Les ⭐⭐⭐ sont à réviser en priorité.*

---

## 🎯 Stratégie générale des 10 minutes

Quel que soit le sujet, garde **toujours la même structure** dans ta tête :

| Temps | Section | Quoi faire |
|:---:|---------|------------|
| **0-1 min** | **Intro** | Définir la techno en 1 phrase + la situer dans l'écosystème Hadoop. Annoncer le plan. |
| **1-4 min** | **Théorie / Architecture** | Composants, fonctionnement, schéma. Le cœur technique. |
| **4-8 min** | **TP / Projet** ⭐ | « Voici ce qu'on a fait concrètement… » → commandes, données, résultats. **C'est ce qui fait la différence.** |
| **8-9 min** | **Avantages / Limites** | Forces, faiblesses, quand l'utiliser. |
| **9-10 min** | **Conclusion** | Résumer en 2 phrases + transition vers une autre techno. |

### 💡 Conseils d'oral

- **Commence toujours par situer la techno** dans la « big picture » Hadoop (ça montre que tu as une vision globale).
- **Le TP est ton atout** : le jury veut voir que tu as *manipulé*, pas juste lu. Cite des commandes précises, le dataset, ce que tu as observé.
- Si tu bloques, **reviens au plan** : « J'ai présenté l'architecture, je vais maintenant parler du TP ».
- Prépare une **phrase de transition** entre chaque techno (elles forment un écosystème cohérent).

---

## 🗺️ La « big picture » à connaître par cœur

```
          ┌─────────────────────────────────────────────┐
          │              ÉCOSYSTÈME HADOOP              │
          ├─────────────────────────────────────────────┤
          │  Traitement : MapReduce · Spark · Hive · Pig│
          ├─────────────────────────────────────────────┤
          │  Gestion des ressources :     YARN          │
          ├─────────────────────────────────────────────┤
          │  Stockage distribué :         HDFS          │
          └─────────────────────────────────────────────┘
   NoSQL au-dessus de HDFS : HBase
   Coordination : ZooKeeper | Ingestion : Kafka/Flume | ETL : Sqoop
```

**Les 3 piliers de Hadoop :**
1. **HDFS** → le **stockage** (où sont les données)
2. **MapReduce / Spark** → le **calcul** (comment on traite)
3. **YARN** → la **gestion des ressources** (qui exécute quoi, où)

---

## 📚 Tableau récap ultra-condensé (à relire 5 min avant)

| Techno | En 1 phrase | À retenir absolument |
|--------|-------------|----------------------|
| **Hadoop** | Framework de traitement distribué de gros volumes | 3 piliers : HDFS + MapReduce + YARN |
| **HDFS** | Système de fichiers distribué | Blocs de 128 Mo, réplication ×3, NameNode/DataNode |
| **YARN** | Gestionnaire de ressources du cluster | ResourceManager + NodeManager + ApplicationMaster |
| **HBase** | Base NoSQL orientée colonnes sur HDFS | Master/RegionServer/ZooKeeper, Row Key design |
| **Spark** | Moteur de calcul **en mémoire** (in-memory) | Plus rapide que MapReduce, RDD + DataFrames |
| **RDD** | Collection distribuée immuable | Transformations (lazy) vs Actions |
| **Spark SQL** | Requêtes SQL sur données distribuées | DataFrames + Catalyst optimizer |
| **5V** | Caractéristiques du Big Data | Volume, Vélocité, Variété, Véracité, Valeur |

---

## ✅ Datasets utilisés dans les TP (à pouvoir citer)

- **MovieLens** (`ml-latest.zip`, ~269 Mo) : 25M+ notes de films, 162K utilisateurs, 62K films → utilisé en **TP HDFS** et labs Spark.
- **Données capteurs IoT** : températures de capteurs → utilisé en **TP2 HBase**.
- **Shop Revenue** (`shopsRevenueInputData.zip`) : revenus mensuels de magasins de souvenirs dans 13 villes françaises → utilisé dans le **projet Spark**.

Bonne révision ! 🚀
