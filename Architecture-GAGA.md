# GAGA (Group-AGgregation-enhanced-TrAnsformer)
**GAGA** a été proposée dans un article de recherche intitulé **Label Information Enhanced Fraud Detection against Low Homophily in Graphs** ([paper](https://arxiv.org/abs/2302.10407)).
C'est une architecture de réseau neuronal à graphe (GNN) avancée, conçue pour surmonter les limitations des modèles classiques dans la détection de schémas de fraude complexes et dissimulés, notamment le blanchiment d'argent (AML) dans les réseaux de transactions.

#### Objectif:
Son but principal est de résoudre deux problèmes majeurs des GNN classiques dans ce contexte :
   1. **L'Hétérophilie :** Dans la fraude, les nœuds suspects (fraudeurs) sont souvent connectés à des nœuds non suspects (innocents). Les GNN classiques, qui supposent que les nœuds similaires se connectent (homophilie), diluent le signal de fraude.