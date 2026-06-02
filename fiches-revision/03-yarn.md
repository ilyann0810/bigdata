# ⚙️ Fiche 3 — YARN (Yet Another Resource Negotiator)

> **Durée cible : 10 minutes** — Sujet plutôt théorique (pas de TP dédié, mais présent dans le cluster du TP HDFS)
> Sources : `Introduction_Hadoop_HDFS_YARN.pdf`, `2_Hadoop_HDFS_YARN_Questions.docx`

---

## 🎯 Plan minuté

| Temps | Section | Contenu |
|:---:|---------|---------|
| 0-1 min | Intro | Qu'est-ce que YARN, pourquoi il existe |
| 1-3 min | Les 2 fonctions | Allocation + ordonnancement |
| 3-6 min | Architecture | RM, NM, ApplicationMaster, Containers |
| 6-8 min | Cycle de vie d'une application | Comment une appli s'exécute |
| 8-9 min | Lien avec le TP / écosystème | Où on l'a croisé |
| 9-10 min | Conclusion | Résumé + transition |

---

## 📝 Script oral

### ▶️ Intro (0-1 min)

« **YARN** — *Yet Another Resource Negotiator* — c'est le **gestionnaire de ressources** de Hadoop, le troisième pilier après HDFS et MapReduce. Son rôle, c'est d'être le **chef d'orchestre du cluster** : il décide **qui** exécute **quoi**, **où**, et avec **combien** de ressources (CPU, mémoire).

Avant YARN, dans Hadoop 1, MapReduce gérait lui-même les ressources, ce qui était rigide. YARN a été introduit dans Hadoop 2 pour **séparer la gestion des ressources du modèle de calcul**. Résultat : aujourd'hui plusieurs moteurs — MapReduce, **Spark**, Tez — peuvent tourner sur le même cluster grâce à YARN.

Je vais présenter ses deux fonctions, son architecture, et le cycle de vie d'une application. »

### ▶️ Les 2 fonctions (1-3 min)

« YARN a **deux fonctions principales** :

1. **L'allocation des ressources** : répartir le CPU et la mémoire disponibles du cluster entre les différentes applications qui tournent.

2. **L'ordonnancement des tâches** (*scheduling*) : décider dans quel ordre et sur quelles machines les tâches s'exécutent, selon des politiques (FIFO, Capacity Scheduler, Fair Scheduler).

En gros, YARN transforme le cluster en un grand pool de ressources partagé entre plusieurs applications. »

### ▶️ Architecture (3-6 min)

« L'architecture de YARN repose sur **3 composants** :

**1. Le ResourceManager (RM)** — c'est le **maître**, un seul par cluster. Il a la vue globale de toutes les ressources et décide de leur attribution. C'est l'autorité centrale.

**2. Le NodeManager (NM)** — il y en a **un par machine** (par nœud). Il gère les ressources de **sa** machine, lance les conteneurs et surveille leur consommation. Il rend compte au ResourceManager.

**3. L'ApplicationMaster (AM)** — il y en a **un par application**. Quand on lance un job, YARN crée un ApplicationMaster dédié qui **négocie les ressources** avec le ResourceManager et **coordonne l'exécution** des tâches de cette application précise.

Et tout s'exécute dans des **Containers** : un container, c'est une enveloppe de ressources (X Go de RAM, Y cœurs CPU) sur une machine, dans laquelle une tâche tourne. »

### ▶️ Cycle de vie d'une application (6-8 min)

« Concrètement, quand on soumet une application (par exemple un job Spark) :
1. Le client soumet l'appli au **ResourceManager**.
2. Le RM alloue un premier container et y lance l'**ApplicationMaster** de cette appli.
3. L'ApplicationMaster **demande des ressources** au RM pour exécuter les tâches.
4. Le RM lui accorde des containers sur différents **NodeManagers**.
5. Les NodeManagers **lancent les tâches** dans ces containers.
6. À la fin, l'ApplicationMaster rend les ressources et se termine.

C'est ce mécanisme qui permet à plusieurs applis de cohabiter efficacement sur le même cluster. »

### ▶️ Lien avec le TP / écosystème (8-9 min)

« On n'a pas eu de TP dédié uniquement à YARN, mais il était **présent en arrière-plan** : dans le cluster Hadoop Docker du TP HDFS, et surtout quand on lançait des jobs **Spark**. Quand on exécute Spark sur un cluster Hadoop, c'est **YARN qui alloue les ressources** aux exécuteurs Spark. On peut d'ailleurs suivre les applications via l'**interface web du ResourceManager** (port 8088). Donc même sans TP spécifique, on l'utilisait à chaque job distribué. »

### ▶️ Conclusion (9-10 min)

« Pour résumer : YARN est le **gestionnaire de ressources** de Hadoop. Trois composants — **ResourceManager** (central), **NodeManager** (par machine), **ApplicationMaster** (par appli) — et tout tourne dans des **containers**. C'est lui qui permet à MapReduce, Spark et d'autres moteurs de partager le même cluster. C'est la couche qui fait le lien entre le stockage HDFS et les moteurs de calcul. »

---

## 🔧 Lien pratique (pas de TP dédié)

YARN n'a pas de TP isolé, mais à citer concrètement :
- **Présent dans le cluster Docker** du TP HDFS (services YARN lancés avec Hadoop).
- **Utilisé implicitement par Spark** : `spark-submit --master yarn` → YARN alloue les exécuteurs.
- **Interface web ResourceManager** : `http://localhost:8088` → suivi des applications, ressources allouées, état des jobs.

**Exemple concret à dire :** « Quand j'ai lancé mes jobs Spark sur le cluster, c'est YARN qui décidait sur quels nœuds tournaient les exécuteurs et combien de mémoire chacun recevait. »

---

## 🧠 Points clés à ne pas oublier

- YARN = **Yet Another Resource Negotiator**, introduit dans **Hadoop 2**.
- **2 fonctions** : allocation des ressources + ordonnancement.
- **3 composants** :
  - **ResourceManager** = maître, 1 par cluster.
  - **NodeManager** = 1 par machine, gère les ressources locales.
  - **ApplicationMaster** = 1 par application, négocie et coordonne.
- **Container** = enveloppe de ressources (RAM + CPU) où tourne une tâche.
- Permet à **plusieurs moteurs** (MapReduce, Spark, Tez) de partager un cluster.
- UI ResourceManager = port **8088**.

---

## 🔍 Pour aller plus loin (anticiper le jury)

### ① Les Schedulers : comment YARN décide de l'ordre
YARN propose plusieurs **politiques d'ordonnancement** :
- **FIFO** : premier arrivé, premier servi. Simple, mais un gros job bloque les petits.
- **Capacity Scheduler** (par défaut) : le cluster est divisé en **files (queues)** avec des capacités garanties → plusieurs équipes/projets partagent le cluster sans se bloquer.
- **Fair Scheduler** : répartit les ressources **équitablement** entre tous les jobs actifs.

### ② ApplicationMaster : pourquoi un par application ?
Avant YARN (Hadoop 1), un **JobTracker unique** gérait tous les jobs → goulot d'étranglement et point unique de défaillance. YARN distribue cette responsabilité : **chaque application a son propre ApplicationMaster**, donc la coordination est décentralisée → bien plus **scalable** et résilient.

### ③ YARN et Spark : les modes de déploiement
Quand on lance Spark sur YARN (`--master yarn`), 2 modes :
- **client mode** : le *driver* Spark tourne sur la machine qui a soumis le job (pratique pour le debug/notebook).
- **cluster mode** : le *driver* tourne **dans un container YARN** sur le cluster (pour la production).
Dans les deux cas, **YARN alloue les containers** pour les exécuteurs Spark. C'est concret à citer : « Mes exécuteurs Spark tournaient dans des containers gérés par YARN. »

### ④ Le ResourceManager est-il un point unique de défaillance ?
Oui par défaut → mais YARN propose une **HA du ResourceManager** (un actif + un standby, coordonnés par **ZooKeeper**), exactement comme la HA du NameNode pour HDFS. Bon réflexe à mentionner : « ZooKeeper sert aussi à la HA du ResourceManager. »

### ⑤ Container = isolation des ressources
Un container n'est pas qu'une « part » abstraite : c'est une **enveloppe isolée** (mémoire + CPU plafonnés) sur un nœud. Si une tâche dépasse sa mémoire allouée, le **NodeManager la tue** (`OutOfMemory`/container killed) → ça protège les autres applications du cluster.

---

## ❓ Questions probables du jury + réponses

**Q : Que signifie YARN et à quoi sert-il ?**
R : *Yet Another Resource Negotiator*. C'est le **gestionnaire de ressources** du cluster Hadoop : il alloue CPU/mémoire et ordonnance les tâches.

**Q : Quelles sont les deux fonctions principales de YARN ?**
R : **Allouer les ressources** du cluster aux applications et **ordonnancer** l'exécution des tâches.

**Q : Rôle du ResourceManager ?**
R : Le maître, **un par cluster** : il a la vue globale et attribue les ressources.

**Q : Rôle du NodeManager ?**
R : **Un par machine** : il gère les ressources locales, lance et surveille les containers, rend compte au ResourceManager.

**Q : Qu'est-ce qu'un ApplicationMaster ?**
R : **Un par application** : il négocie les ressources avec le RM et coordonne l'exécution des tâches de son appli.

**Q : Pourquoi les utilisateurs interagissent-ils rarement directement avec YARN ?**
R : Parce qu'il travaille **en coulisses** : on soumet un job Spark ou MapReduce, et c'est le moteur qui dialogue avec YARN. L'utilisateur ne voit pas la négociation des ressources.

**Q : Qu'est-ce qu'un container dans YARN ?**
R : Une allocation de ressources (mémoire + CPU) sur un nœud, dans laquelle une tâche s'exécute.

**Q : Quel apport principal de YARN vs Hadoop 1 ?**
R : Il **sépare la gestion des ressources du modèle de calcul**, permettant à plusieurs moteurs (Spark, Tez…) de partager le cluster, au lieu de MapReduce uniquement.
