# 🗄️ Fiche 4 — HBASE

> **Durée cible : 10 minutes** — ⭐ Sujet à fort TP, à réviser en priorité
> Sources : `Session 3 Course - HBase.pdf`, `HBase_Questions.docx`, `Questions Hbase + Spark.docx` · **TP : `tp2 HBASE - part 1(2).docx`**

---

## 🎯 Plan minuté

| Temps | Section | Contenu |
|:---:|---------|---------|
| 0-1 min | Intro | Qu'est-ce que HBase, NoSQL orienté colonnes |
| 1-3 min | Architecture | Master, RegionServer, Region, ZooKeeper |
| 3-4 min | Modèle de données | Column Family, Row Key, cellule |
| 4-5 min | Write/Read Path | WAL, MemStore, HFile, BlockCache |
| 5-8 min | **TP2 HBase** | Table IoT, put/get/scan, row key, write path |
| 8-9 min | Compaction + cas d'usage | Maintenance + quand l'utiliser |
| 9-10 min | Conclusion | Résumé + transition |

---

## 📝 Script oral

### ▶️ Intro (0-1 min)

« **HBase** est une **base de données NoSQL distribuée, orientée colonnes**, qui tourne **au-dessus de HDFS**. Elle est directement inspirée de **Google Bigtable**, et c'est devenu un projet Apache de premier plan en 2010.

Sa particularité : contrairement à HDFS qui est fait pour lire des fichiers entiers en batch, HBase permet un **accès aléatoire en temps réel** — lire ou écrire une ligne précise très rapidement, même sur des milliards de lignes. On l'utilise pour des profils utilisateurs, des données de capteurs IoT, des compteurs en temps réel…

Je vais présenter son architecture, son modèle de données, le chemin d'écriture et de lecture, puis le TP où on a créé une table de capteurs IoT. »

### ▶️ Architecture (1-3 min)

« HBase a une architecture **maître/esclave** avec **3 acteurs** :

**1. Le HBase Master (HMaster)** — le maître. Il ne gère pas directement les données, mais il s'occupe des **opérations d'administration** : créer/supprimer des tables (DDL), **assigner les régions** aux serveurs, équilibrer la charge.

**2. Les RegionServers** — les esclaves, qui font le vrai travail : ils gèrent les **lectures et écritures**. Chaque RegionServer héberge des **Régions**.

**3. Une Région** — c'est une **tranche de table** : une plage de lignes triées par clé. Quand une table grossit, ses régions se **divisent automatiquement** (split) et se répartissent sur plusieurs RegionServers. Un RegionServer peut héberger des régions de **plusieurs tables** en même temps.

**4. ZooKeeper** — c'est le service de **coordination**. Il sait quel RegionServer est vivant, où se trouve la région racine, et gère l'élection du Master. HBase s'appuie sur ZooKeeper **plutôt que de réinventer** un service de coordination, car c'est un outil mûr et fiable. »

### ▶️ Modèle de données (3-4 min)

« Le modèle de données est particulier :
- Les colonnes sont regroupées en **Column Families** (familles de colonnes). On doit **limiter leur nombre** car chaque famille est **stockée séparément** sur le disque (dans ses propres fichiers).
- Chaque cellule est identifiée de manière unique par : **Row Key + Column Family + Column Qualifier + Timestamp**. Le timestamp permet de garder **plusieurs versions** d'une même cellule.
- La **conception de la Row Key** est LE facteur le plus important pour les performances. »

### ▶️ Write/Read Path (4-5 min)

« Maintenant, voyons ce qui se passe **concrètement quand on écrit puis quand on lit** une donnée. C'est ce qu'on appelle le *write path* et le *read path*.

**Quand j'écris une donnée**, elle suit deux étapes en parallèle :
- D'abord, HBase l'inscrit dans le **WAL**, le *Write-Ahead Log*. C'est un **journal sur disque** : on note l'opération avant de la faire, comme une sécurité. Si le serveur **crashe**, on pourra **rejouer ce journal** et ne rien perdre.
- Ensuite, la donnée est gardée dans le **MemStore**, qui est une **mémoire tampon en RAM**. C'est rapide, mais c'est volatil — d'où le WAL juste avant, pour la sécurité.

Et quand le MemStore est **plein**, HBase le **vide sur le disque** : c'est l'opération de **flush**, qui crée un fichier appelé **HFile**. Donc, pour résumer l'écriture : *WAL pour la sécurité, MemStore en mémoire, puis flush vers un HFile sur disque*.

**Quand je lis une donnée**, HBase la cherche du plus rapide au plus lent, et s'arrête dès qu'il l'a trouvée :
- 1. d'abord dans le **BlockCache**, un **cache de lecture en mémoire** — le plus rapide ;
- 2. sinon dans le **MemStore**, là où sont les écritures récentes pas encore flushées ;
- 3. et en dernier recours dans les **HFiles**, sur le disque.

Un point important à retenir : les **HFiles sont immuables**. Une fois écrits, on ne les modifie jamais. C'est pour ça que les données récentes vivent d'abord en mémoire dans le MemStore, et qu'on les écrit sur disque seulement par blocs entiers lors du flush. »

### ▶️ TP2 HBase (5-8 min)

« Le TP était très concret : on a simulé un système de **capteurs IoT** qui envoient des températures.

D'abord on a lancé le **shell HBase** et créé une table :
```
create 'iot', 'data'
```
"iot" est la table, "data" la column family.

Ensuite on a inséré des relevés avec `put`, en utilisant une **row key bien pensée** combinant l'identifiant du capteur et un timestamp :
```
put 'iot', 'sensor1#20251017T0900', 'data:temperature', '22.5'
```
Puis on a lu les données avec `get` (une ligne précise) et `scan` (toute la table).

La **partie la plus intéressante**, c'était le **Row Key Design** : on a testé des **timestamps inversés** pour éviter les *hotspots*. Le hotspot, c'est quand toutes les écritures récentes tombent sur le même RegionServer parce que les clés se suivent. En inversant le timestamp, on **répartit la charge**.

Enfin, on a exploré le **Write Path** physiquement : on est allés voir dans HDFS, sous `/hbase/data/default/iot/`, et on a observé les **HFiles**. On a même **forcé un flush** du MemStore pour voir un nouveau HFile apparaître sur le disque. Ça m'a fait comprendre concrètement le lien entre HBase et HDFS. »

### ▶️ Compaction + cas d'usage (8-9 min)

« Comme les écritures créent plein de petits HFiles, HBase fait de la **compaction** :
- **Minor compaction** : fusionne quelques petits HFiles en un plus gros.
- **Major compaction** : fusionne **tous** les HFiles d'une région et **supprime définitivement** les données effacées (les *tombstones*).

C'est aussi comme ça que HBase crée l'**illusion de la mutabilité** alors que les fichiers HDFS sont immuables : on n'efface jamais en place, on écrit des marqueurs, et la compaction nettoie.

**Cas d'usage typiques :** stockage de profils utilisateurs, séries temporelles IoT, flux de clics, compteurs et métriques, feature stores pour le ML. »

### ▶️ Conclusion (9-10 min)

« Pour résumer : HBase est une base **NoSQL orientée colonnes sur HDFS**, faite pour l'**accès aléatoire temps réel**. Architecture **Master / RegionServer / ZooKeeper**, et la clé des performances c'est le **design de la Row Key**. Dans le TP on l'a vraiment manipulée avec des capteurs IoT. C'est le complément temps réel de Hadoop, là où HDFS et MapReduce sont en batch. »

---

## 🔧 Le TP en détail (`tp2 HBASE - part 1(2).docx`)

**Objectif :** comprendre HBase en créant une table de capteurs IoT et en explorant le chemin d'écriture.

**Environnement :** cluster Docker avec HBase · binôme · deadline 30/10/2025.

**Partie 1 — Tutoriel officiel** : suivre le quick-start Apache HBase, démarrer le shell.

**Partie 2 — Créer une table et insérer/lire :**
```bash
hbase shell
create 'iot', 'data'                                          # table 'iot', family 'data'
put 'iot', 'sensor1#20251017T0900', 'data:temperature', '22.5'
put 'iot', 'sensor1#20251017T0901', 'data:temperature', '22.7'
get 'iot', 'sensor1#20251017T0900'                            # lire une ligne
scan 'iot'                                                     # lire toute la table
```

**Partie 3 — Row Key Design :** tester des **timestamps inversés** pour éviter les hotspots (répartir l'écriture sur plusieurs RegionServers).

**Partie 4 — Write Path Exploration :**
```bash
# Explorer le stockage physique dans HDFS
hdfs dfs -ls /hbase/data/default/iot/
hdfs dfs -ls /hbase/data/default/iot/<region-id>/data/   # voir les HFiles

# Forcer le flush du MemStore vers un HFile
flush 'iot'
```
→ observer un **nouveau HFile apparaître** après le flush.

**Ce qu'on a appris :** commandes shell (create/put/get/scan), importance du Row Key design, lien physique HBase ↔ HDFS, mécanique MemStore → flush → HFile.

---

## 🧠 Points clés à ne pas oublier

- HBase = **NoSQL distribué orienté colonnes**, sur HDFS, inspiré de **Google Bigtable**.
- Architecture : **HMaster** (admin/DDL) · **RegionServer** (lectures/écritures) · **Region** (plage de lignes) · **ZooKeeper** (coordination).
- **Column Family** = stockée séparément → en limiter le nombre.
- Cellule = **Row Key + Column Family + Qualifier + Timestamp** (versions multiples).
- **Row Key design = facteur #1 de performance** (éviter les *hotspots* → timestamps inversés / hash).
- Write Path : **WAL → MemStore → (flush) → HFile**.
- Read Path : **BlockCache → MemStore → HFiles**.
- **HFiles immuables** · compaction **minor** (fusion partielle) / **major** (fusion totale + suppression définitive).
- Accès **aléatoire temps réel** (≠ HDFS batch).

---

## 🔍 Pour aller plus loin (anticiper le jury)

### ① Pourquoi l'architecture LSM-Tree (et pas un B-Tree comme les bases SQL) ?
HBase utilise un **LSM-Tree** (*Log-Structured Merge-Tree*). L'idée : au lieu d'écrire directement sur disque à chaque insertion (lent, écritures aléatoires), HBase **accumule les écritures en mémoire** (MemStore) puis les **vide en bloc** (flush) sous forme de HFile trié.
- **Avantage** : les écritures deviennent **séquentielles** (rapides), parfait pour de gros débits d'écriture (IoT, logs).
- **Conséquence** : ça crée plein de petits HFiles → d'où la nécessité de la **compaction** pour les fusionner.
- C'est l'inverse d'un B-Tree (utilisé par MySQL) optimisé pour les lectures ponctuelles mais plus lent en écriture massive.

### ② Le problème du hotspot, expliqué en profondeur
Un **hotspot**, c'est quand **un seul RegionServer reçoit toutes les écritures** pendant que les autres sont inactifs → le cluster ne scale plus.
- **Cause** : des Row Keys **séquentielles** (ex : timestamp croissant, ID auto-incrémenté). Comme les régions sont des plages triées, les nouvelles clés tombent toujours dans la **même région**, donc le même serveur.
- **Solutions** :
  - **Reversed timestamp** : inverser le timestamp pour casser l'ordre.
  - **Salting** : préfixer la clé par un petit hash → répartit sur plusieurs régions.
  - **Hashing** de la clé.
- C'est exactement ce qu'on a testé en **Partie 3 du TP** avec les capteurs IoT.

### ③ Comment une suppression fonctionne (tombstones)
Comme les HFiles sont **immuables**, on ne peut pas vraiment effacer une donnée. HBase écrit un **marqueur de suppression** (*tombstone*). La donnée est alors **masquée** aux lectures, et **physiquement supprimée** seulement lors de la **major compaction**. C'est ce qui crée « l'illusion de mutabilité » sur des fichiers immuables.

### ④ Pourquoi HBase et pas une base SQL ? (CAP theorem)
HBase privilégie la **Cohérence + Tolérance au partitionnement** (CP dans le théorème CAP) avec une **cohérence forte** : une donnée écrite est immédiatement lisible avec la bonne valeur (une seule région gère une plage de clés, pas de conflit). On choisit HBase quand on a : **énorme volume + accès aléatoire temps réel + écritures massives**, là où une base SQL ne scalerait pas.

### ⑤ HBase vs HDFS : la complémentarité
HDFS = write-once, batch, pas de modification. HBase tourne **au-dessus de HDFS** et lui ajoute justement ce qui lui manque : **lecture/écriture aléatoire, mises à jour, accès temps réel**. Les HFiles de HBase sont stockés *dans* HDFS (`/hbase/data/...` — ce qu'on a exploré au TP).

---

## ❓ Questions probables du jury + réponses

**Q : Qu'est-ce que HBase ?**
R : Une base NoSQL distribuée orientée colonnes, sur HDFS, inspirée de Google Bigtable, pour l'accès aléatoire temps réel à de très grandes tables.

**Q : Rôle du HBase Master ?**
R : Opérations d'administration (DDL : créer/supprimer des tables), **assignation des régions** aux RegionServers, équilibrage de charge. Il ne traite pas les données.

**Q : Qu'est-ce qu'un RegionServer ?**
R : Le serveur qui gère les **lectures/écritures**. Il héberge des régions et contient WAL, MemStore, BlockCache, HFiles.

**Q : Qu'est-ce qu'une Région ?**
R : Une **plage de lignes triées par clé** d'une table. Quand la table grossit, les régions se **divisent** (split) et se répartissent sur les RegionServers.

**Q : Rôle de ZooKeeper dans HBase ?**
R : La **coordination** : suivre les RegionServers vivants, localiser la région méta, gérer l'élection du Master. HBase s'appuie dessus pour ne pas réinventer un service mûr et fiable.

**Q : Pourquoi limiter le nombre de Column Families ?**
R : Chaque famille est **stockée séparément** (ses propres fichiers). Trop de familles = trop de fichiers et de flushs → mauvaises performances.

**Q : Pourquoi la Row Key est-elle si importante ?**
R : C'est l'**index principal**. Une mauvaise clé crée des **hotspots** (toutes les écritures sur un seul serveur). Bonne pratique : timestamps inversés, hashing, pour répartir la charge.

**Q : Différence entre WAL et MemStore ?**
R : Le **WAL** est un journal **sur disque** (durabilité en cas de crash) ; le **MemStore** est un buffer **en mémoire** qui sera flushé en HFile. On écrit dans les deux.

**Q : Étapes du chemin de lecture ?**
R : BlockCache (cache mémoire) → MemStore → HFiles sur disque.

**Q : Qu'est-ce qu'un HFile et pourquoi est-il immuable ?**
R : Le fichier de stockage des données sur HDFS. Immuable car HDFS l'est : on ne modifie pas en place, on réécrit lors des compactions.

**Q : Compaction minor vs major ?**
R : **Minor** = fusionner quelques petits HFiles. **Major** = fusionner tous les HFiles d'une région + supprimer définitivement les données marquées effacées (tombstones).

**Q : Comment HBase simule-t-il la mutabilité sur des fichiers immuables ?**
R : Les mises à jour/suppressions sont écrites comme **nouvelles versions / marqueurs**, et la **major compaction** consolide et nettoie.
