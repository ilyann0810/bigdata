# 🌐 Fiche 8 — BIG DATA (Concepts généraux)

> **Durée cible : 10 minutes** — Sujet de cadrage théorique (souvent en question d'ouverture)
> Sources : `Reponses Big Data Framework.docx`, `Reponses Big Data Framework2.docx`

---

## 🎯 Plan minuté

| Temps | Section | Contenu |
|:---:|---------|---------|
| 0-1 min | Intro | Définition du Big Data |
| 1-3 min | Les 5V | Les caractéristiques |
| 3-5 min | RDBMS vs NoSQL | Pourquoi le relationnel ne suffit plus |
| 5-6 min | OLTP vs OLAP | Transactionnel vs analytique |
| 6-8 min | Data Warehouse vs Data Lake | Stockage analytique |
| 8-9 min | Cloud | Pourquoi le cloud est central |
| 9-10 min | Conclusion | Synthèse |

---

## 📝 Script oral

### ▶️ Intro (0-1 min)

« Le **Big Data** désigne l'ensemble des technologies, méthodes et outils permettant de **collecter, stocker, traiter et analyser de très gros volumes de données** — souvent variées et générées à grande vitesse : réseaux sociaux, objets connectés, logs, vidéos…

L'idée centrale, c'est que les données ont atteint une échelle où les outils classiques (une base relationnelle sur un seul serveur) ne suffisent plus. Je vais présenter les caractéristiques du Big Data, pourquoi le relationnel atteint ses limites, et les architectures de stockage modernes. »

### ▶️ Les 5V (1-3 min)

« On caractérise le Big Data par les **5V** :
- **Volume** : des quantités massives — téraoctets, pétaoctets, exaoctets.
- **Vélocité** : la vitesse de génération et de traitement, parfois en temps réel.
- **Variété** : la diversité des formats — structuré, texte, image, vidéo, capteurs.
- **Véracité** : la qualité et la fiabilité des données.
- **Valeur** : la capacité à en extraire une information utile et exploitable — c'est le but final.

Pour donner un ordre de grandeur : 1 To = 1000 Go, 1 Po = 1000 To, 1 Eo = 1000 Po. Et on produit aujourd'hui des centaines d'exaoctets par jour, avec une croissance exponentielle. »

### ▶️ RDBMS vs NoSQL (3-5 min)

« Pourquoi les bases relationnelles ne suffisent plus ?
- Elles imposent un **schéma fixe**, donc rigide.
- Elles gèrent mal les **données non structurées**.
- Elles ne **scalent que verticalement** — on augmente la puissance d'un seul serveur, ce qui est limité et coûteux.

Les bases **NoSQL** répondent à ça :

| Critère | RDBMS (SQL) | NoSQL |
|---------|-------------|-------|
| Modèle | Tables | Clé-valeur, document, colonnes, graphe |
| Schéma | Fixe | Flexible |
| Scalabilité | Verticale | **Horizontale** |
| Données | Structurées | Multi-formats |
| Exemples | MySQL, PostgreSQL | MongoDB, Cassandra, **HBase**, Redis |

La **scalabilité horizontale** — ajouter des machines plutôt que grossir une seule — est la clé du Big Data : meilleure scalabilité, tolérance aux pannes, traitement distribué. »

### ▶️ OLTP vs OLAP (5-6 min)

« Deux mondes à distinguer :
- **OLTP** (*Online Transaction Processing*) : les bases **transactionnelles**, pour les opérations quotidiennes. Transactions courtes et fréquentes, données temps réel. Ex : une commande sur un site e-commerce.
- **OLAP** (*Online Analytical Processing*) : les systèmes **analytiques**, pour la décision. Transactions longues et complexes, données agrégées et historiques. Ex : analyser les ventes de l'année.

Un **Data Warehouse** est typiquement un système OLAP. »

### ▶️ Data Warehouse vs Data Lake (6-8 min)

« Deux façons de stocker pour l'analyse :
- Un **Data Warehouse** stocke des données **structurées et nettoyées**, prêtes pour le reporting et la BI. Schéma défini à l'écriture (*schema-on-write*).
- Un **Data Lake** stocke **tout** — brut, semi-structuré, non structuré — de façon flexible. Le schéma est appliqué à la lecture (*schema-on-read*). Idéal pour l'exploration, l'IA et le ML.

Les Data Lakes s'organisent souvent en **3 couches** :
- **Bronze** : données brutes, non transformées.
- **Silver** : données nettoyées et enrichies.
- **Gold** : données prêtes pour l'analyse ou le machine learning.

Un autre principe important du Big Data : la **localité des données** (*data locality*) — il est plus efficace de déplacer le calcul vers les données que l'inverse. C'est ce que font Hadoop et Spark. »

### ▶️ Cloud (8-9 min)

« Le **cloud computing** est devenu central pour le Big Data car il offre :
- une **scalabilité élastique** — des ressources à la demande,
- du **stockage et du calcul distribués**,
- un **coût réduit** et une maintenance simplifiée.

Côté AWS par exemple : **S3** (stockage objet), **EMR** (clusters Hadoop/Spark managés), **Glue** (ETL), **Athena** (SQL sur S3), **Lake Formation** (Data Lake). Côté Azure : Blob Storage, Data Lake Storage, Synapse, Databricks. D'ailleurs le stockage objet cloud comme S3 s'inspire des principes de HDFS, mais avec un coût plus bas et une scalabilité quasi illimitée. »

### ▶️ Conclusion (9-10 min)

« Pour résumer : le Big Data, ce sont les **5V**, une réponse aux limites du relationnel via le **NoSQL** et la **scalabilité horizontale**, des architectures de stockage analytique (**Data Warehouse** et **Data Lake**), le tout porté aujourd'hui par le **cloud**. C'est le cadre dans lequel s'inscrivent toutes les technologies qu'on a étudiées — Hadoop, HDFS, HBase, Spark. »

---

## 🔧 Pas de TP — exemples concrets à relier

- Les **5V** se vérifient sur le dataset **MovieLens** (volume : 25M+ notes) du TP HDFS.
- **HBase** est l'exemple concret d'une base **NoSQL orientée colonnes**.
- **Spark** illustre la **localité des données** et le traitement distribué.
- Le **projet Shop Revenue** = de l'analytique (OLAP) sur données de magasins.

---

## 🧠 Points clés à ne pas oublier

- **5V** : Volume, Vélocité, Variété, Véracité, Valeur.
- Unités : 1 To = 1000 Go · 1 Po = 1000 To · 1 Eo = 1000 Po.
- RDBMS = schéma fixe, scalabilité **verticale** · NoSQL = flexible, scalabilité **horizontale**.
- NoSQL : clé-valeur, document, **colonnes (HBase)**, graphe.
- **OLTP** = transactionnel temps réel · **OLAP** = analytique historique.
- **Data Warehouse** = structuré, schema-on-write · **Data Lake** = tout, schema-on-read.
- Couches Data Lake : **Bronze → Silver → Gold**.
- **Data locality** : déplacer le calcul vers les données.
- Cloud : élasticité, S3/EMR/Glue/Athena (AWS).

---

## 🔍 Pour aller plus loin (anticiper le jury)

### ① Schema-on-write vs Schema-on-read (le cœur Warehouse vs Lake)
- **Schema-on-write** (Data Warehouse) : on **définit le schéma AVANT** d'écrire. Données propres et structurées, mais **rigide** — il faut transformer en amont (ETL).
- **Schema-on-read** (Data Lake) : on **stocke brut** et on applique le schéma **au moment de lire**. Très **flexible** (on garde tout, on décide après), idéal pour l'exploration et le ML, mais risque de « data swamp » si mal gouverné.
- HDFS et le stockage objet fonctionnent en schema-on-read ; Hive pose un schéma à la lecture.

### ② ETL vs ELT (la bascule moderne)
- **ETL** (Extract-Transform-Load) : on transforme **avant** de charger → modèle Data Warehouse classique.
- **ELT** (Extract-Load-Transform) : on charge brut **puis** on transforme dans le système → modèle Data Lake / cloud, rendu possible par la puissance de calcul distribuée (Spark, Athena).

### ③ Théorème CAP (souvent demandé sur le NoSQL)
Sur un système distribué, on ne peut garantir que **2 propriétés sur 3** simultanément :
- **C**onsistency (cohérence), **A**vailability (disponibilité), **P**artition tolerance (tolérance au partitionnement réseau).
- Comme le réseau peut toujours tomber, **P est obligatoire** → on choisit entre **CP** et **AP**.
- **HBase = CP** (cohérence forte). **Cassandra = AP** (haute disponibilité). C'est pour ça qu'ils ne servent pas aux mêmes usages.

### ④ Les 5V… et au-delà
Parfois on ajoute la **Variabilité** (le sens des données change dans le temps) et la **Visualisation**. Mais l'essentiel reste les **5V**, avec la **Valeur** comme finalité : accumuler des données ne sert à rien si on n'en tire pas de décision.

### ⑤ Pourquoi « séparer stockage et calcul » dans le cloud ?
Avec Hadoop classique, stockage (HDFS) et calcul (YARN) sont **couplés** sur les mêmes machines (data locality). Dans le cloud (S3 + EMR/Databricks), on **sépare** les deux : le stockage S3 est permanent et bon marché, et on **allume/éteint** des clusters de calcul à la demande. → on ne paie le calcul que quand on l'utilise, et chacun scale indépendamment. C'est le grand changement de paradigme actuel.

---

## ❓ Questions probables du jury + réponses

**Q : Qu'est-ce que le Big Data ?**
R : L'ensemble des technologies pour collecter, stocker, traiter et analyser de très gros volumes de données variées générées à grande vitesse.

**Q : Quels sont les 5V ?**
R : Volume, Vélocité, Variété, Véracité, Valeur.

**Q : Pourquoi les bases relationnelles ne suffisent pas pour le Big Data ?**
R : Schéma fixe, mauvaise gestion du non structuré, scalabilité seulement verticale (limitée et coûteuse).

**Q : Différence RDBMS vs NoSQL ?**
R : RDBMS = tables, schéma fixe, scalabilité verticale. NoSQL = modèles variés, schéma flexible, scalabilité horizontale.

**Q : OLTP vs OLAP ?**
R : OLTP = transactions courtes/fréquentes temps réel (opérations). OLAP = transactions longues sur données historiques/agrégées (analyse/BI).

**Q : Data Warehouse vs Data Lake ?**
R : Warehouse = données structurées nettoyées (schema-on-write, BI). Lake = toutes données brutes (schema-on-read, exploration/ML).

**Q : Quelles sont les couches d'un Data Lake ?**
R : Bronze (brut), Silver (nettoyé/enrichi), Gold (prêt pour analyse/ML).

**Q : Scalabilité verticale vs horizontale ?**
R : Verticale = renforcer une seule machine (limité). Horizontale = ajouter des machines (scalable, tolérant aux pannes) — le modèle Big Data.

**Q : Qu'est-ce que la localité des données ?**
R : Déplacer le **calcul vers les données** plutôt que l'inverse, pour réduire les transferts réseau. Utilisé par Hadoop et Spark.

**Q : Pourquoi le cloud est-il central pour le Big Data ?**
R : Scalabilité élastique, stockage/calcul distribués à la demande, coût réduit, intégration native avec les outils d'analytique et de ML.

**Q : Le stockage cloud (S3) vs HDFS ?**
R : S3 = coût plus bas, scalabilité quasi illimitée, maintenance automatique, accès global. HDFS = local, maintenance manuelle, mais data locality forte.
