# 🧩 Fiche 7 — ÉCOSYSTÈME HADOOP

> **Durée cible : 10 minutes** — Sujet transversal et théorique (pas de TP dédié)
> Sources : `Question Environnement Hadoop.docx`, `Reponses questions Hadoop.docx`

---

## 🎯 Plan minuté

| Temps | Section | Contenu |
|:---:|---------|---------|
| 0-1 min | Intro | Hadoop = un écosystème, pas un seul outil |
| 1-3 min | Couche calcul | MapReduce, Spark, Tez |
| 3-5 min | Couche SQL/script | Hive, Pig |
| 5-7 min | Ingestion & transfert | Sqoop, Flume, Kafka |
| 7-8 min | Coordination & orchestration | ZooKeeper, Oozie, Ambari |
| 8-9 min | Stream & notebooks | Storm, Zeppelin |
| 9-10 min | Conclusion | Vision d'ensemble |

---

## 📝 Script oral

### ▶️ Intro (0-1 min)

« Hadoop n'est pas un outil unique, c'est tout un **écosystème** d'outils qui s'empilent autour des trois piliers — HDFS, YARN, MapReduce. Chaque outil résout un besoin précis : interroger en SQL, ingérer des flux, orchestrer des tâches, coordonner le cluster… Je vais les présenter par **couche fonctionnelle**. »

### ▶️ Couche calcul (1-3 min)

« Pour le **calcul** :
- **MapReduce** : le moteur historique, qui découpe le traitement en Map (parallèle) et Reduce (agrégation). Robuste mais **lent** car il écrit sur disque.
- **Spark** : le successeur, **en mémoire**, beaucoup plus rapide, qui gère batch, streaming, ML et SQL.
- **Tez** : un moteur intermédiaire basé sur des **DAG** (graphes acycliques dirigés). Il améliore MapReduce en réduisant les écritures disque intermédiaires, souvent utilisé sous Hive. »

### ▶️ Couche SQL / script (3-5 min)

« Pour **interroger les données sans coder du MapReduce à la main** :
- **Hive** : un **entrepôt de données** (data warehouse) sur Hadoop. Il permet d'écrire des requêtes en **HiveQL**, un langage proche du SQL, qui sont ensuite traduites en jobs MapReduce, Tez ou Spark. Idéal pour les analystes qui connaissent le SQL.
- **Pig** : un outil de traitement de données qui utilise un langage de script appelé **Pig Latin**. On décrit les transformations (filtres, jointures, agrégations) de façon plus procédurale. C'est une alternative à Hive, plus orientée "pipeline de transformation". »

### ▶️ Ingestion & transfert (5-7 min)

« Pour **faire entrer les données** dans Hadoop :
- **Sqoop** : transfère efficacement des données entre Hadoop et les **bases relationnelles** (MySQL, PostgreSQL, Oracle). C'est le pont RDBMS ↔ HDFS/Hive/HBase.
- **Flume** : collecte et ingère des **logs** et flux de données vers HDFS ou HBase, via des agents configurables. Conçu pour les logs.
- **Kafka** : une **plateforme de messagerie distribuée** orientée streaming. On publie, stocke et consomme des flux de données en temps réel, de façon très scalable et résiliente. Kafka est au cœur des architectures temps réel modernes.

Distinction clé : **Flume** est spécialisé pour les logs vers Hadoop, tandis que **Kafka** est généraliste, plus scalable, et fait du vrai streaming durable. »

### ▶️ Coordination & orchestration (7-8 min)

« Pour **faire fonctionner le cluster ensemble** :
- **ZooKeeper** : le service de **coordination** des systèmes distribués. Il gère la synchronisation, la configuration partagée et l'**élection de leader**. HBase, Kafka et d'autres s'appuient dessus.
- **Oozie** : l'**orchestrateur de workflows**. Il planifie et enchaîne des tâches Hadoop (MapReduce, Hive, Pig…) selon des dépendances temporelles ou logiques.
- **Ambari** : l'outil d'**administration et de supervision** du cluster, avec une interface web pour installer, configurer et monitorer les services.

À retenir : **Oozie orchestre les tâches**, **Ambari administre le cluster** — deux rôles différents. »

### ▶️ Stream & notebooks (8-9 min)

« Enfin :
- **Storm** : un moteur de **traitement de flux en temps réel** à très faible latence (logs, tweets, capteurs IoT).
- **Zeppelin** : un **notebook interactif** pour l'analyse et la visualisation. On y écrit du Spark, du SQL, du Python… et on voit les résultats sous forme de graphiques dans le navigateur. »

### ▶️ Conclusion (9-10 min)

« Pour résumer : l'écosystème Hadoop, c'est une **boîte à outils en couches** : HDFS/YARN à la base, des moteurs de calcul (MapReduce, Spark, Tez), des couches de requête (Hive, Pig), de l'ingestion (Sqoop, Flume, Kafka), de la coordination (ZooKeeper, Oozie, Ambari), et du temps réel (Storm, Zeppelin). Chaque outil répond à un besoin précis, et c'est leur combinaison qui fait la puissance de la plateforme. »

---

## 🔧 Pas de TP dédié — exemples concrets à citer

- **ZooKeeper** : on l'a rencontré dans le **TP HBase** (c'est lui qui coordonne les RegionServers).
- **Spark** : pratiqué dans les exercices PySpark et les labs DataFrames.
- **Hive/Parquet** : évoqués comme formats/cibles de Spark SQL.
- Possibilité de dire : « Dans nos TP, on a surtout utilisé HDFS, HBase et Spark, mais ils s'insèrent dans cet écosystème plus large. »

---

## 🧠 Points clés à ne pas oublier (tableau récap)

| Outil | Catégorie | Rôle en 1 phrase |
|-------|-----------|------------------|
| **MapReduce** | Calcul | Modèle Map + Reduce, sur disque, lent |
| **Spark** | Calcul | Moteur in-memory, rapide, polyvalent |
| **Tez** | Calcul | Moteur DAG améliorant MapReduce |
| **Hive** | Requête | Data warehouse, langage **HiveQL** (≈ SQL) |
| **Pig** | Requête | Scripts **Pig Latin** pour transformations |
| **Sqoop** | Ingestion | Pont **RDBMS ↔ Hadoop** |
| **Flume** | Ingestion | Collecte de **logs** vers HDFS/HBase |
| **Kafka** | Ingestion | Plateforme de **streaming** distribuée |
| **ZooKeeper** | Coordination | Synchronisation, élection de leader |
| **Oozie** | Orchestration | Planification de **workflows** |
| **Ambari** | Administration | Installer/monitorer le cluster |
| **Storm** | Stream | Traitement temps réel faible latence |
| **Zeppelin** | Analyse | **Notebook** interactif |

**Comparaisons à connaître :**
- **Hive vs HBase** : Hive = analytique/batch (SQL) · HBase = transactionnel/temps réel (NoSQL).
- **MapReduce vs Spark** : disque/lent · mémoire/rapide.
- **Flume vs Kafka** : logs spécialisés · streaming généraliste plus scalable.
- **Oozie vs Ambari** : orchestration des tâches · administration du cluster.
- **Batch vs Stream** : gros volumes historiques (différé) · flux continu (instantané).

---

## 🔍 Pour aller plus loin (anticiper le jury)

### ① La grande logique : à quoi sert chaque couche
Si le jury demande « comment ces outils s'articulent », réponds par le **cycle de vie d'une donnée** :
1. **Ingestion** : les données entrent → Kafka/Flume (flux, logs), Sqoop (bases SQL).
2. **Stockage** : HDFS (fichiers), HBase (NoSQL temps réel).
3. **Traitement** : MapReduce/Spark/Tez (calcul), Hive/Pig (requêtes).
4. **Coordination/Orchestration** : ZooKeeper (coordination), Oozie (workflows), Ambari (admin).
5. **Restitution** : Zeppelin (notebooks/visu).
→ Montrer ce **pipeline** prouve une vision d'ensemble.

### ② Hive : comment une requête SQL devient un job distribué
HiveQL n'exécute pas du SQL « directement » : Hive **traduit** la requête en jobs MapReduce, Tez ou Spark. Hive maintient aussi un **metastore** (catalogue des tables, schémas, emplacements HDFS). Point clé : Hive = **schema-on-read** → on pose un schéma sur des fichiers déjà dans HDFS.

### ③ Kafka : pourquoi c'est devenu incontournable
Kafka n'est pas qu'un « transporteur de logs ». C'est un **journal distribué durable** : les messages sont **persistés** et **rejouables**, organisés en **topics** partitionnés. Plusieurs consommateurs peuvent lire le même flux indépendamment. C'est la colonne vertébrale des architectures temps réel (souvent couplé à Spark Streaming).

### ④ ZooKeeper : le « système nerveux » du cluster
Beaucoup d'outils en dépendent (HBase, Kafka, HA du NameNode et du ResourceManager). Il résout des problèmes durs des systèmes distribués : **élection de leader**, **détection de panne**, **configuration partagée cohérente**. Sans lui, chaque outil devrait réinventer ça.

### ⑤ Batch vs Stream vs Micro-batch (nuance qui fait la différence)
- **Batch** (MapReduce, Spark batch) : gros volumes, différé, fort débit.
- **Stream pur** (Storm, Flink) : événement par événement, latence très faible.
- **Micro-batch** (Spark Streaming) : traite par mini-lots de quelques secondes → compromis entre les deux.

---

## ❓ Questions probables du jury + réponses

**Q : Qu'est-ce que Hive et HiveQL ?**
R : Hive est un data warehouse sur Hadoop ; **HiveQL** est son langage type SQL, traduit en jobs MapReduce/Tez/Spark.

**Q : Qu'est-ce que Pig et Pig Latin ?**
R : Pig simplifie l'écriture de traitements ; **Pig Latin** est son langage de script déclaratif pour décrire des transformations.

**Q : À quoi sert Sqoop ?**
R : À transférer des données entre Hadoop et les **bases relationnelles** (import/export RDBMS ↔ HDFS).

**Q : Différence entre Flume et Kafka ?**
R : Flume est spécialisé dans la **collecte de logs** vers Hadoop ; Kafka est une **plateforme de streaming généraliste**, plus scalable et durable.

**Q : Rôle de ZooKeeper ?**
R : Coordination des systèmes distribués : synchronisation, configuration partagée, **élection de leader**. Utilisé par HBase, Kafka…

**Q : Différence entre Oozie et Ambari ?**
R : Oozie **orchestre des workflows** de tâches ; Ambari **administre et supervise** le cluster.

**Q : Qu'est-ce que Storm ?**
R : Un moteur de **traitement de flux temps réel** à très faible latence.

**Q : Qu'est-ce que Zeppelin ?**
R : Un **notebook interactif** multi-langage (Spark, SQL, Python…) pour l'analyse et la visualisation.

**Q : MapReduce vs Spark ?**
R : MapReduce écrit sur disque (lent) ; Spark travaille en mémoire (rapide) et gère batch + streaming + ML + SQL.

**Q : Hive vs HBase ?**
R : Hive = **analytique batch** en SQL ; HBase = base **NoSQL transactionnelle temps réel**.
