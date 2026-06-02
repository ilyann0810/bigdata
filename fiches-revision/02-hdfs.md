# 📁 Fiche 2 — HDFS (Hadoop Distributed File System)

> **Durée cible : 10 minutes** — ⭐ Sujet à fort TP, à réviser en priorité
> Sources : `Introduction_Hadoop_HDFS_YARN.pdf`, `2_Hadoop_HDFS_YARN_Questions.docx` · **TP : `tp hdfs.docx`**

---

## 🎯 Plan minuté

| Temps | Section | Contenu |
|:---:|---------|---------|
| 0-1 min | Intro | Qu'est-ce que HDFS, à quoi il sert |
| 1-3 min | Blocs & réplication | Le principe fondateur |
| 3-5 min | Architecture | NameNode, DataNode, Secondary NameNode |
| 5-8 min | **TP HDFS** | Cluster Docker + MovieLens |
| 8-9 min | HA, Federation, limites | Concepts avancés + faiblesses |
| 9-10 min | Conclusion | Résumé + transition |

---

## 📝 Script oral

### ▶️ Intro (0-1 min)

« **HDFS**, pour *Hadoop Distributed File System*, c'est le **système de fichiers distribué** de Hadoop : c'est le pilier "stockage". Son rôle est de stocker des fichiers énormes — qui ne tiendraient pas sur une seule machine — en les répartissant sur tout un cluster, tout en garantissant qu'on ne perd jamais de données même si une machine tombe en panne.

Je vais expliquer son principe de base — les blocs et la réplication —, son architecture NameNode/DataNode, puis vous montrer le TP où on l'a manipulé directement avec le dataset MovieLens. »

### ▶️ Blocs & réplication (1-3 min)

« Le principe fondateur de HDFS, c'est le **découpage en blocs**. Quand on charge un gros fichier, HDFS le **découpe en blocs de 128 Mo** par défaut. Chaque bloc est ensuite **distribué** sur différentes machines du cluster.

Pour la tolérance aux pannes, chaque bloc est **répliqué 3 fois** par défaut, sur 3 machines différentes. Comme ça, si une machine tombe, le bloc existe encore sur deux autres, et HDFS en recrée automatiquement une copie ailleurs.

HDFS est optimisé pour un modèle **"write once, read many"** — on écrit une fois, on lit beaucoup. C'est parfait pour de l'analytique : on ne modifie pas les données en place, on les lit en masse.

Un point important : HDFS est **mauvais pour les petits fichiers**. Pourquoi ? Parce que chaque fichier et chaque bloc consomme de la mémoire dans le NameNode (les métadonnées). Des millions de petits fichiers saturent le NameNode. »

### ▶️ Architecture (3-5 min)

« HDFS a une architecture **maître/esclave** :

- Le **NameNode** est le **maître**. Il ne stocke **pas** les données elles-mêmes, mais les **métadonnées** : l'arborescence des fichiers, et surtout **où se trouve chaque bloc**. C'est le cerveau du système — s'il tombe, on ne sait plus où sont les données. C'est donc un point critique.

- Les **DataNodes** sont les **esclaves** : ce sont eux qui **stockent physiquement les blocs**. Ils envoient régulièrement un "heartbeat" au NameNode pour dire qu'ils sont vivants.

- Le **Secondary NameNode** : son nom est **trompeur** ! Ce n'est **pas** un NameNode de secours. Son rôle est de faire des **points de sauvegarde** (checkpoints) des métadonnées pour aider le NameNode, mais il ne prend pas le relais en cas de panne. »

### ▶️ TP HDFS (5-8 min)

« Dans le TP, on a vraiment mis les mains dedans. On a d'abord monté un **cluster Hadoop avec Docker** : un NameNode et deux DataNodes.

Ensuite on a travaillé avec le dataset **MovieLens** — des millions de notes de films. La consigne clé était de **manipuler les données directement dans HDFS, sans jamais les rapatrier en local**.

Concrètement, j'ai :
1. créé un dossier de travail avec `hdfs dfs -mkdir -p /tp/hdfs/input` ;
2. chargé le fichier avec `hdfs dfs -put ratings.csv` ;
3. puis examiné les blocs avec `hdfs fsck ... -files -blocks -locations` — ça affiche le **nombre de blocs, leur taille, et sur quels DataNodes ils sont stockés**.

J'ai aussi utilisé l'**interface web du NameNode sur le port 9870** pour visualiser graphiquement l'état du cluster, les DataNodes, et la répartition des blocs.

Enfin, on a **changé le facteur de réplication** d'un fichier pour observer comment HDFS crée ou supprime des copies. Ce TP m'a vraiment fait comprendre la différence entre les métadonnées du NameNode et les données réelles des DataNodes. »

### ▶️ HA, Federation, limites (8-9 min)

« Deux concepts avancés répondent aux limites du NameNode unique :
- La **Haute Disponibilité (HA)** : on met **deux NameNodes**, un actif et un en standby. Si l'actif tombe, le standby prend le relais automatiquement — ça règle le point unique de défaillance.
- La **Federation** : on utilise **plusieurs NameNodes** qui gèrent chacun une partie de l'espace de noms, pour scaler les métadonnées.

Limites : point critique du NameNode, mauvais pour les petits fichiers, latence élevée (pas fait pour du temps réel). »

### ▶️ Conclusion (9-10 min)

« Pour résumer : HDFS stocke de gros fichiers en les **découpant en blocs de 128 Mo répliqués ×3**, avec un **NameNode** pour les métadonnées et des **DataNodes** pour les données. C'est la fondation sur laquelle reposent HBase, Spark et tout l'écosystème. D'ailleurs, les services cloud modernes comme **Amazon S3** s'inspirent des mêmes principes. »

---

## 🔧 Le TP en détail (`tp hdfs.docx`)

**Objectif :** manipuler HDFS, comprendre le stockage par blocs et la réplication.

**Environnement :** cluster Docker **1 NameNode + 2 DataNodes** · binôme · deadline 16/10/2025.

**Dataset :** MovieLens — `ratings.csv` (25M+ notes).

**Commandes exactes :**
```bash
# 1. Créer l'espace de travail
hdfs dfs -mkdir -p /tp/hdfs/input

# 2. Charger sans rapatrier en local
hdfs dfs -put ratings.csv /tp/hdfs/input

# 3. Vérifier
hdfs dfs -ls /tp/hdfs/input
hdfs dfs -cat /tp/hdfs/input/ratings.csv | head   # lire un extrait

# 4. Examiner blocs / réplication / localisation
hdfs fsck /tp/hdfs/input/ratings.csv -files -blocks -locations

# 5. Changer le facteur de réplication d'un fichier
hdfs dfs -setrep -w 2 /tp/hdfs/input/ratings.csv
```

**Interface web :** `http://localhost:9870` → onglet *Datanodes* et *Utilities > Browse the file system*.

**Questions du TP auxquelles on répondait :** taille du fichier, nombre de blocs, sur quels DataNodes, facteur de réplication, effet d'un changement de réplication.

**Ce qu'on a appris :** découpage physique en blocs, répartition et réplication, lecture des métadonnées via `fsck`, distinction NameNode (métadonnées) / DataNode (données).

---

## 🧠 Points clés à ne pas oublier

- Bloc HDFS = **128 Mo** par défaut · réplication = **×3**.
- **NameNode** = métadonnées (où sont les blocs) · **DataNode** = données réelles.
- **Secondary NameNode** ≠ backup ! Il fait juste des checkpoints.
- Modèle **write-once-read-many**.
- **Mauvais pour les petits fichiers** (sature le NameNode).
- **HA** = 2 NameNodes (actif/standby) · **Federation** = plusieurs NameNodes.
- UI NameNode = port **9870** (Hadoop 3.x).
- Heartbeat = DataNode → NameNode pour signaler qu'il est vivant.

---

## 🔍 Pour aller plus loin (anticiper le jury)

> Cette section creuse les « pourquoi » que le jury aime poser quand tu maîtrises les bases.

### ① Pourquoi le modèle « Write Once, Read Many » ?
Un fichier, une fois écrit, n'est plus modifié (on peut seulement **ajouter à la fin** ou **relire**). Ce n'est pas une limite arbitraire, c'est un choix de conception pour **4 raisons** :
1. **Ça correspond à l'usage réel** (analytique) : logs, clics, capteurs, MovieLens → on écrit une fois, on relit des milliers de fois. On ne modifie jamais une ligne au milieu d'un fichier de 25M de lignes.
2. **Ça simplifie énormément la cohérence des 3 répliques** ⭐ (la vraie raison) : si on autorisait la modification en place, il faudrait re-synchroniser les 3 copies à chaque changement sur des centaines de machines → cauchemar de cohérence. Avec write-once, le bloc est **immuable**, donc ses 3 copies sont **garanties identiques pour toujours**.
3. **Performance** : blocs écrits de façon contiguë → **lecture séquentielle à haut débit** (HDFS privilégie le *throughput*, pas la latence).
4. **NameNode simplifié** : le mapping fichier→blocs reste stable.
- **Contrepartie** : HDFS n'est PAS une base de données (pas d'`UPDATE`). Pour modifier en temps réel → **HBase** (qui simule la mutabilité par-dessus HDFS).

### ② Comment les métadonnées du NameNode sont stockées : FsImage + EditLog
Le NameNode garde les métadonnées **en RAM** (rapidité) mais les **persiste sur disque** dans 2 fichiers :
- **FsImage** : un **snapshot complet** du namespace (arborescence + blocs) à un instant T.
- **EditLog** (*edits*) : un **journal** de toutes les modifications depuis le dernier snapshot.
- Au démarrage : le NameNode charge le FsImage puis « rejoue » l'EditLog par-dessus.
- Le **Secondary NameNode** sert justement à **fusionner périodiquement** FsImage + EditLog (= *checkpoint*), pour que le journal ne grossisse pas à l'infini.

### ③ La localisation des blocs n'est PAS sauvegardée sur disque
Subtil et souvent demandé : la **block map** (quel bloc est sur quel DataNode) est **reconstruite à chaque démarrage**. Comment ? Chaque DataNode envoie un **block report** au NameNode (« voici les blocs que je possède »). Le NameNode reconstruit la carte **en mémoire**.
→ Sur disque : namespace (FsImage + EditLog). En mémoire seulement : localisation des blocs.

### ④ Rack awareness : pourquoi « 3 machines différentes » et où exactement
La réplication ×3 n'a de valeur que si les copies sont sur des **machines indépendantes** (sinon une panne unique perd tout). HDFS va plus loin avec le **rack awareness** (un *rack* = armoire partageant alim + switch réseau) :
- **Copie 1** : nœud local (ou même rack que le client).
- **Copie 2** : un nœud d'un **rack différent**.
- **Copie 3** : un autre nœud du **même rack que la copie 2**.
→ Objectif : survivre à la panne d'une **machine** ET d'un **rack entier**, tout en limitant le trafic réseau inter-rack.

### ⑤ Pourquoi un bloc de 128 Mo (si gros) ?
Pour **minimiser le coût des "seek" disque** et réduire le nombre de métadonnées dans le NameNode. Un gros bloc = lecture surtout séquentielle (rapide) + moins d'entrées à gérer. Des blocs trop petits = trop de métadonnées + trop de seeks.

---

## ❓ Questions probables du jury + réponses

**Q : Qu'est-ce qu'un bloc HDFS et sa taille par défaut ?**
R : L'unité de stockage de HDFS, **128 Mo** par défaut. Les gros fichiers sont découpés en blocs répartis sur le cluster.

**Q : Rôle du NameNode ?**
R : Le maître : il gère les **métadonnées** (arborescence + localisation des blocs). Il ne stocke pas les données.

**Q : Rôle des DataNodes ?**
R : Les esclaves : ils **stockent physiquement les blocs** et envoient des heartbeats au NameNode.

**Q : Pourquoi le nom "Secondary NameNode" est-il trompeur ?**
R : Ce n'est **pas** un NameNode de secours. Il fait des **checkpoints** des métadonnées, mais ne prend pas le relais en cas de panne.

**Q : Pourquoi HDFS est-il mauvais pour les petits fichiers ?**
R : Chaque fichier/bloc consomme de la mémoire dans le NameNode. Des millions de petits fichiers saturent ses métadonnées.

**Q : Pourquoi optimisé "write once, read many" ?**
R : Pensé pour l'analytique : on écrit les données une fois puis on les lit massivement, on ne les modifie pas en place.

**Q : Comment fonctionne la Haute Disponibilité (HA) ?**
R : Deux NameNodes (actif + standby). Si l'actif tombe, le standby prend automatiquement le relais.

**Q : Qu'apporte la Federation ?**
R : Plusieurs NameNodes gérant chacun une partie de l'espace de noms → scalabilité des métadonnées.

**Q : Quels services cloud s'inspirent de HDFS ?**
R : Le stockage objet comme **Amazon S3**, Google Cloud Storage, Azure Blob Storage.
