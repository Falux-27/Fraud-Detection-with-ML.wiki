# GAGA (Group-AGgregation-enhanced-TrAnsformer)
**GAGA** a été proposée dans un article de recherche intitulé **Label Information Enhanced Fraud Detection against Low Homophily in Graphs** ([paper](https://arxiv.org/abs/2302.10407)).
C'est une architecture de réseau neuronal à graphe (GNN) avancée, conçue pour surmonter les limitations des modèles classiques dans la détection de schémas de fraude complexes et dissimulés, notamment le blanchiment d'argent (AML) dans les réseaux de transactions.

#### 1. Problématique:
La faible **homophilie** (ou hétérophilie) dans les graphes de fraude,  où un nœud fraudeur se relie exprès à beaucoup de nœuds « propres ». Les GNN classiques **(GCN, GraphSAGE, etc.)** moyennent les voisins sans distinguer leur étiquette → la moyenne uniformise et détruit les signaux rares mais cruciaux. 
Formellement, pour un nœud 𝑣 avec voisins N(𝑣):  
                 $$hˉv​=∣N(v)∣1​u∈N(v)∑​xu​$$   
Résultat : ça marche mal quand les voisins n’ont pas la même classe
#### 2. Idée clé de GAGA :
Au lieu de tout mélanger, GAGA segmente les voisins en plusieurs groupes (par label, par type de relation, etc.), calcule une agrégation locale par groupe, puis laisse un mécanisme d’attention décider de la combinaison finale.

### 3. Application de GAGA dans ce projet:
Dans notre cas, l’hétérophilie ne signifie pas ***les voisins ont des labels différents***, mais plutôt :

* Une transaction isolée peut paraître normale.

* C’est sa catégorie/groupe (montant, pays, fréquence, type d’instrument, heure) et sa position dans la chaîne transactionnelle qui portent l’information.   

Donc les groupes ne seront pas basés sur les labels voisins (puisque tout le motif a le même label global), mais sur des catégories transactionnelles dérivées des features d’arêtes et de nœuds enrichis et des position transactionnelles.

### 4. Pourquoi GAGA fonctionne bien?
* Si on fait une moyenne globale sur toutes les transactions d’un compte, deux virements suspects (ex. gros montants offshore) peuvent être “noyés” par 50 petites transactions de salaire.

* En séparant les signaux transactionnels par catégorie, on évite cette dilution.

* Le Transformer, ensuite, apprend automatiquement que dans les motifs de blanchiment, les canaux gros montants + cross-border par ex sont beaucoup plus discriminants que le reste.