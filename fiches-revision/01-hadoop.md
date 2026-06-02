# 🐘 Fiche 1 — HADOOP

> **Durée cible : 10 minutes**
> Sources : `Introduction_Hadoop_HDFS_YARN.pdf`, `2_Hadoop_HDFS_YARN_Questions.docx`, `Reponses Big Data Framework2.docx` · TP : `tp hdfs.docx`

---

## 🎯 Plan minuté

| Temps | Section | Contenu |
|:---:|---------|---------|
| 0-1 min | Intro | C'est quoi Hadoop + le problème qu'il résout |
| 1-2 min | Les 5V du Big Data | Pourquoi on a besoin de Hadoop |
| 2-5 min | Architecture (3 piliers) | HDFS, MapReduce, YARN |
| 5-8 min | TP HDFS | Ce qu'on a fait concrètement |
| 8-9 min | Avantages / Limites | Forces et faiblesses |
| 9-10 min | Conclusion | Résumé + transition |

---

## 📝 Script oral (à dire à voix haute)

### ▶️ Intro (0-1 min)

« Hadoop est un **framework open-source** qui permet de **stocker et traiter de très gros volumes de données** de manière **distribuée**, c'est-à-dire répartie sur plusieurs machines bon marché plutôt que sur un seul serveur puissant.

Il a été créé pour résoudre un problème simple : quand les données deviennent trop grosses pour tenir ou être traitées sur une seule machine, il faut les répartir sur un **cluster** de machines. Le nom "Hadoop" vient d'ailleurs du nom de l'**éléphant en peluche** du fils de son créateur, Doug Cutting.

Je vais d'abord expliquer pourquoi on en a besoin avec les 5V, puis présenter son architecture en 3 piliers, et enfin vous montrer ce qu'on a fait dans le TP. »

### ▶️ Les 5V (1-2 min)

« Le Big Data se caractérise par **5V** :
- **Volume** : des quantités énormes de données, en téraoctets, pétaoctets…
- **Vélocité** : les données arrivent très vite, parfois en temps réel.
- **Variété** : des formats divers — texte, images, vidéos, données de capteurs.
- **Véracité** : la qualité et la fiabilité des données.
- **Valeur** : la capacité à en tirer une information utile.

Les bases de données relationnelles classiques ne suffisent plus, car elles ont un **schéma rigide**, gèrent mal les données non structurées et ne **scalent que verticalement** — on ne peut pas grossir une machine à l'infini. Hadoop, lui, **scale horizontalement** : on ajoute simplement des machines. »

### ▶️ Architecture — les 3 piliers (2-5 min)

« Hadoop repose sur **3 piliers** :

**1. HDFS — le stockage.** C'est le système de fichiers distribué. Il découpe les fichiers en **blocs** (128 Mo par défaut) et les répartit sur les machines du cluster, avec une **réplication ×3** pour la tolérance aux pannes. Il y a un **NameNode** qui gère les métadonnées et des **DataNodes** qui stockent les données.

**2. MapReduce — le calcul.** C'est le modèle de programmation historique. Il découpe un traitement en deux phases : une phase **Map** qui traite les données en parallèle, et une phase **Reduce** qui agrège les résultats. Aujourd'hui il est souvent remplacé par **Spark**, beaucoup plus rapide car il travaille en mémoire.

**3. YARN — la gestion des ressources.** C'est le "chef d'orchestre" du cluster. Il alloue les ressources (CPU, mémoire) aux applications et ordonnance leur exécution. Il a un **ResourceManager** central et des **NodeManagers** sur chaque machine.

Le grand principe derrière tout ça, c'est la **localité des données** (*data locality*) : au lieu de déplacer les données vers le calcul, on déplace le calcul vers les données — c'est beaucoup plus efficace sur le réseau. »

### ▶️ TP HDFS (5-8 min)

*(voir section TP détaillée plus bas — résumé oral)*

« Dans le TP, on a justement mis en pratique le pilier stockage. On a monté un **cluster Hadoop avec Docker** : un NameNode et deux DataNodes. Ensuite on a chargé le dataset **MovieLens** — plusieurs millions de notes de films — dans HDFS, **sans jamais le rapatrier en local**.

On a pu observer concrètement comment HDFS **découpe le fichier en blocs**, où ces blocs sont **répartis** sur les DataNodes, et comment ils sont **répliqués**. On a utilisé la commande `hdfs fsck` pour voir les blocs et leur localisation, et l'**interface web du NameNode** sur le port 9870 pour visualiser tout ça. On a même **modifié le facteur de réplication** d'un fichier pour voir l'effet. »

### ▶️ Avantages / Limites (8-9 min)

« Les **forces** de Hadoop : il est **scalable** (on ajoute des machines), **tolérant aux pannes** (grâce à la réplication), **économique** (machines standard) et **open-source**.

Ses **limites** : MapReduce est **lent** car il écrit sur disque entre chaque étape, il est **mauvais pour les petits fichiers** (le NameNode sature de métadonnées), et la configuration d'un cluster reste **complexe**. C'est pour ça que l'écosystème a évolué vers Spark et le cloud. »

### ▶️ Conclusion (9-10 min)

« Pour résumer : Hadoop, c'est **3 piliers — HDFS pour stocker, MapReduce/Spark pour calculer, YARN pour gérer les ressources**. C'est la fondation de tout l'écosystème Big Data. Au-dessus viennent se greffer d'autres outils comme HBase pour le NoSQL, Hive pour le SQL, ou Spark pour le calcul rapide — que je peux détailler si vous voulez. »

---

## 🔧 Le TP en détail (TP HDFS — `tp hdfs.docx`)

**Objectif pédagogique :** manipuler HDFS directement et comprendre le stockage distribué par blocs.

**Environnement :** cluster Docker = **1 NameNode + 2 DataNodes** · travail en binôme · deadline 16/10/2025.

**Dataset :** MovieLens (`ratings.csv`).

**Étapes / commandes clés :**
```bash
# Créer un espace de travail dans HDFS
hdfs dfs -mkdir -p /tp/hdfs/input

# Charger le fichier dans HDFS (sans le garder en local)
hdfs dfs -put ratings.csv /tp/hdfs/input

# Lister et explorer
hdfs dfs -ls /tp/hdfs/input

# Voir les blocs, leur taille et leur localisation
hdfs fsck /tp/hdfs/input/ratings.csv -files -blocks -locations
```
- **Interface web du NameNode** : `http://localhost:9870` (Hadoop 3.x) → visualiser blocs, réplication, état des DataNodes.
- **Changer le facteur de réplication** d'un fichier pour observer l'impact.

**Ce qu'on a appris :** comment un fichier est physiquement découpé en blocs, répliqué et réparti ; comment lire les métadonnées ; le rôle distinct du NameNode (métadonnées) et des DataNodes (données réelles).

---

## 🧠 Points clés à ne pas oublier

- **3 piliers** : HDFS (stockage) · MapReduce/Spark (calcul) · YARN (ressources).
- **5V** : Volume, Vélocité, Variété, Véracité, Valeur.
- Bloc HDFS = **128 Mo** par défaut · réplication = **×3**.
- Nom "Hadoop" = éléphant en peluche du fils de **Doug Cutting**.
- **Scalabilité horizontale** (ajouter des machines), pas verticale.
- **Data locality** : déplacer le calcul vers les données.
- Tolérance aux pannes = **réplication** + recalcul automatique.

---

## 🔍 Pour aller plus loin (anticiper le jury)

### ① Hadoop 1 vs Hadoop 2 : l'arrivée de YARN
- **Hadoop 1** : MapReduce gérait **à la fois** le calcul ET les ressources (via JobTracker/TaskTracker) → rigide, un seul moteur possible.
- **Hadoop 2** : introduction de **YARN** qui **sépare** la gestion des ressources du calcul → plusieurs moteurs (MapReduce, **Spark**, Tez) cohabitent sur le même cluster. C'est ce qui a permis l'essor de Spark.

### ② Le principe de Data Locality, en détail
Déplacer le **calcul vers les données** plutôt que l'inverse. Pourquoi ? Sur un cluster, le **réseau est le goulot d'étranglement**. Déplacer un téraoctet sur le réseau est très lent ; envoyer un petit programme là où sont les données est quasi instantané. YARN essaie donc de lancer les tâches **sur les nœuds qui hébergent déjà les blocs** à traiter.

### ③ Pourquoi des machines « standard » (commodity hardware) ?
Hadoop est pensé pour tourner sur du **matériel bon marché** plutôt que des serveurs haut de gamme. La logique : au lieu de payer très cher pour qu'une machine ne tombe **jamais** en panne, on **assume que les pannes sont normales** et on les gère par **logiciel** (réplication + recalcul). 100 machines à 1000€ > 1 machine à 100 000€, et c'est plus tolérant aux pannes.

### ④ Batch vs temps réel : ce que Hadoop ne fait PAS bien
Hadoop (HDFS + MapReduce) est conçu pour le **batch** (gros volumes, traitement différé, fort débit). Il est **mauvais pour** : le temps réel/faible latence, les petits fichiers, les modifications en place. Pour ces besoins → HBase (NoSQL temps réel), Kafka/Storm (streaming), Spark (rapide).

### ⑤ Hadoop est-il « mort » avec le cloud ?
Question piège possible. Réponse nuancée : l'**écosystème** Hadoop reste très présent (Spark, Hive…), mais le **stockage HDFS** est de plus en plus remplacé par du **stockage objet cloud** (S3, GCS) — moins cher, scalabilité illimitée, séparation stockage/calcul. On parle de migration vers le cloud, pas de disparition.

---

## ❓ Questions probables du jury + réponses

**Q : Qu'est-ce que Hadoop ?**
R : Un framework open-source de stockage et traitement distribués de très gros volumes de données, réparti sur un cluster de machines standard.

**Q : Quels sont les 3 piliers de Hadoop ?**
R : HDFS (stockage), MapReduce (calcul), YARN (gestion des ressources).

**Q : Quelle différence entre le MapReduce de Google et celui de Hadoop ?**
R : Google a publié le concept dans un papier de recherche ; Hadoop en est l'**implémentation open-source**.

**Q : Comment Hadoop assure-t-il la tolérance aux pannes ?**
R : Par la **réplication des blocs** (×3 par défaut) : si une machine tombe, les données existent ailleurs et sont recopiées automatiquement.

**Q : Pourquoi MapReduce est-il remplacé par Spark ?**
R : MapReduce écrit sur disque entre chaque étape → lent. Spark travaille **en mémoire**, supporte le streaming, le ML, le SQL → beaucoup plus rapide et flexible.

**Q : Scalabilité verticale vs horizontale ?**
R : Verticale = ajouter de la puissance à **une** machine (limité, cher). Horizontale = ajouter **plusieurs** machines (le modèle Hadoop, scalable et tolérant aux pannes).

**Q : Quels problèmes techniques Hadoop résout-il ?**
R : Les pannes matérielles (réplication), la limite de stockage/calcul d'une seule machine (distribution), et le coût (machines standard au lieu de serveurs haut de gamme).
