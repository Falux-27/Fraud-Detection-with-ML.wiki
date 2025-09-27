# GAGA (Group-AGgregation-enhanced-TrAnsformer)
**GAGA** a été proposée dans un article de recherche intitulé **Label Information Enhanced Fraud Detection against Low Homophily in Graphs** ([paper](https://arxiv.org/abs/2302.10407)).
C'est une architecture de réseau neuronal à graphe (GNN) avancée, conçue pour surmonter les limitations des modèles classiques dans la détection de schémas de fraude complexes et dissimulés, notamment le blanchiment d'argent (AML) dans les réseaux de transactions.

#### 1. Problématique:
La faible **homophilie** (ou hétérophilie) dans les graphes de fraude, où un nœud fraudeur se relie exprès à beaucoup de nœuds « propres ». Les GNN classiques **(GCN, GraphSAGE, etc.)** moyennent les voisins sans distinguer leur étiquette → la représentation de la cible est « diluée ». Résultat : ça marche mal quand les voisins n’ont pas la même classe
#### 2. Idée clé de GAGA :
 au lieu d’un seul agrégat de voisinage, on décompose le voisinage en groupes par label (fraude +, bénin −, inconnu ∗), par hop (1-saut, 2-sauts, …) et par relation (si multirelationnel). On obtient donc une séquence de vecteurs (un canal par groupe×hop×relation), puis un Transformer apprend à pondérer ces canaux via l’attention.

