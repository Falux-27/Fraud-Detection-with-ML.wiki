# Pré-traitement et Feature Engineering ⚙️

Cette section détaille la méthodologie employée pour transformer les données brutes de transactions en un jeu de données de graphes structuré, enrichi en caractéristiques, et optimisé pour l'architecture GAGA.Les données utilisées sont ceux du dataset [IBM Transactions for Anti Money Laundering (AML)](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml)

---

## 1. Extraction et Construction des Motifs de Graphe

L’objectif est d’isoler des sous-graphes représentant des comportements normaux ou des tentatives de blanchiment.

### a) Construction du Graphe Global
- **Source** : 6 fichiers CSV IBM Transactions (HI/LI, Large à Small)  
- **Représentation** : `networkx.MultiDiGraph`  
  - Nœuds → comptes  
  - Arêtes → transactions

### b) Extraction des Motifs Anormaux
- **Source** : fichiers `*_Patterns.txt`  
- **Méthode** : chaque bloc délimité par `"BEGIN LAUNDERING ATTEMPT"` et `"END LAUNDERING ATTEMPT"` → sous-graphe unique  
- **Label** : 1 (fraude)  

### c) Extraction des Motifs Normaux
- **Point de départ** : récepteur d’une transaction non frauduleuse  
- **Profondeur BFS** : `depth_limit = 3` → multi-hop, comparable aux motifs de blanchiment  
- **Filtre** : exclusion des sous-graphes contenant des transactions frauduleuses

---

## 2. Augmentation et Cohérence des Données

Objectif : générer un dataset normal volumineux (~22 000 graphes) et réaliste.

| Paramètre      | Méthode                                   | Justification |
|----------------|------------------------------------------|---------------|
| Identifiants    | Nouveaux IDs aléatoires mais cohérents  | Éviter overfitting sur IDs spécifiques |
| Temporalité     | ±30 jours aléatoires                     | Simuler cycles réels de transactions |
| Montants        | Variation gaussienne ±15%, clipping 0.5–2 | Maintenir réalisme financier, éviter outliers |

---

## 3. Ingénierie des Caractéristiques Avancées

### a) Nœuds (x – 20 features)
- **Structure** : In/Out Degree, PageRank, Betweenness, Clustering → détecter comptes pivots  
- **Financier** : Log Net Balance, Var Ratio → détecter stratégies de Layering  
- **Temporel** : Burstiness Score → détection de transactions en salves  
- **Hétérogénéité** : nombre de devises, ratio format paiement → activité inhabituelle  

### b) Arêtes (edge_attr – 4 features)
- **Temporel** : heure, jour, flag weekend (normalisés)  
- **Monétaire** : log_amount = ln(1 + montant)  

### c) Objet PyTorch Geometric (PyG)
- Fonction : `create_pyg_data_object_enriched`  
- Contenu : `x`, `edge_index`, `edge_attr`, `y`  

---

## 4. Préparation Finale du Dataset

- **Fusion** : objets Data normaux + frauduleux  
- **Sauvegarde** : `dataset_final_enriched.pt`  
- **Shuffling** : `random.shuffle(dataset)` → garantit un mélange aléatoire pour train/val/test  

---

## 💡 Intuition AML et lien avec GAGA

1. **Multi-hop BFS** → capture des chaînes de transactions (placement → layering → integration)  
2. **Features de nœuds et d’arêtes** → correspondent aux canaux utilisés par GAGA  
3. **Augmentation réaliste** → augmente la robustesse du Transformer et évite les biais sur IDs ou montants  
4. **Dataset structuré PyG** → prêt pour attention adaptative sur groupes et hops  

---
