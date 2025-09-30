# Group Aggregation (GA)
**Formule générale (GAGA original):**   
Pour un nœud cible 𝑣, un groupe 𝑔 ∈ {1..𝑃} et un hop 𝑘:  

$$hv,g​(k)=1∣Vv,g​(k)∣α ​u∈Vv,g​(k)∑​φ(xu​,eu,v​)$$

$$𝑉𝑣,𝑔(𝑘)$$ : ensemble des voisins de 𝑣 à distance 𝑘 appartenant au groupe 𝑔  
φ(⋅) : projection (MLP/linéaire) des features du nœud et de l’arête   
α∈[..] : facteur de normalisation (évite qu’un groupe avec beaucoup de voisins domine).  
Ainsi, au lieu d’un seul vecteur par nœud, on génère une séquence structurée :   
$$Hv​=[hv​∣∣hv,g1​(1)​,…,hv,gP​(1)​∣∣hv,g1​(2)​,…]$$   
C’est cette séquence que le Transformer va traiter.  

([Lien vers le paper](https://arxiv.org/abs/2302.10407)).

## Adaption de GAGA:
Comme on l'a mentionné au tout début du summary, notre approche ne se base pas sur les labels des transactions ou nœuds(isolé) car on traite des motif qui ont un label global. Mais cependant on définit des groupes transactionnels (par features des arêtes : montant, pays, fréquence, etc.).

* Chaque groupe est agrégé séparément.

* Le Transformer apprend quels groupes portent du signal (par ex. donner plus de poids aux transferts transfrontaliers qu’aux virements locaux).

→ GAGA devient un moyen naturel de traiter l’hétérophilie transactionnelle.

#### A. Groupe Transactionnels
Dans un motif, toutes les transactions ne se valent pas. Certaines sont rares mais très informatives (ex : gros virements transfrontaliers).

On crée des groupes ex: ***petit montant, gros montant, très gros montant, cross-border, transactions répétitives.***

Chaque transaction du motif est affectée à un groupe, ce qui permet de préserver le signal important et d’éviter qu’il se perde dans la masse des transactions normales.

**Intuition AML :** c’est comme si un Agent-X séparait les transactions par type avant de chercher un schéma de blanchiment.

#### B. Multi-hop Graph Aggregation
Les schémas de blanchiment se font souvent sur plusieurs étapes : ***dépôt → transit → retrait***.

On ne peut pas se limiter aux transactions directes. On regarde aussi les transactions intermédiaires et finales.

> Hop 1 : transactions directes

> Hop 2 : intermédiaires (layering)

> Hop 3 : intégration finale

Formellement le but est de construire une représentation complète d’un nœud en regardant toutes ses voisins (ou transactions) proches et lointains dans le motif, séparés par **groupes** $$g$$ et **hops** $$k$$  (saut).  
* Formule: $$Hv​(k)=[hv,g1​​(k), hv,g2​​(k), ...,hv,gP​​(k)]$$  
> $$hv,g1​​(k)$$: Agrégation des nœuds du groupe 1 à $$k$$ hop (du même niveau de saut)   

Tous ces vecteurs $$hv,gx(k)$$ rassemblés dans la séquence $$Hv​(k)$$ sont envoyés au nœud virtuel le réceptacle qui sera l'entrée de la prochaine étape.

**Intuition AML** : c’est comme si Agent-X suivait l’argent sur plusieurs comptes pour voir le schéma complet.

#### C. Encodages apprenables
Pour que le modèle comprenne quoi représente chaque transaction, on ajoute des **étiquettes intelligentes ex:**
> Hop ($$Xh$$): encodage du hop (distance transactionnelle).   

> Type ($$Xr$$): encodage du type de relation (carte, virement, crypto).   

> Groupe ($$Xg$$): encodage du groupe .

* Ces informations sont cruciales , sans elles la séquence serait ambigüe.Ceci orrespond à un système de coordonnées latentes dans lequel le ***Transformer*** peut apprendre les dépendances conditionnelles.

Formule entrée Transformer :

$$𝑋𝑖𝑛=𝑋𝑠+𝑋ℎ+𝑋𝑟+𝑋𝑔$$  

#### D. Transformer – attention adaptative

Le Transformer regarde toutes les transactions et apprend quelles sont les plus importantes.

*Exemple :* il peut décider que, dans un motif, le gros virement ***cross-border*** à **hop 2** est beaucoup plus important qu’un petit virement local.

**Intuition AML :** Ici Agent-X met plus d’attention sur les transactions suspectes porteur d'informations et ignore le bruit.
	​
* Mécanique:
 $$Attention(Q,K,V)=softmax(d
​QK⊤​)V$$

#### E. Readout (nœud → graphe)
Dans le cadre du blanchiment, la cible est rarement un nœud isolé → c’est un sous-graphe ou motif.

* Deux options :

> Target-aware : garder la représentation centrée sur la transaction cible.

> Pooling global : agrégation (attention/somme) sur l’ensemble du motif