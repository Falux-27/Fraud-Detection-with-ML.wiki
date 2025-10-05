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

#### C. Transformer – attention adaptative
Notre adaptation du Transformer est conçu pour apprendre des patterns complexes de fraude dans des graphes transactionnels. Son architecture combine l’attention classique avec des encodages hiérarchiques et contextuels, inspirés des LLM, et l’agrégation via un nœud virtuel pour capturer l’information globale du motif.
*Exemple :* il peut décider que, dans un motif, le gros virement ***cross-border*** à **hop 2** est beaucoup plus important qu’un petit virement local.

**Intuition AML :** Ici Agent-X met plus d’attention sur les transactions suspectes porteur d'informations et ignore le bruit.

 ##### 1. Prétraitement et Learnable encoding
Chaque nœud 𝑖 reçoit un embedding initial ℎ***0***𝑖 enrichi :

ℎ***0***𝑖 = ***f*** (feature 𝑖, encodage_positionnel 𝑖, encodage_structurel  𝑖,encodage_contextuel 𝑖, encodage_de_groupe 𝑖)

* **Features transactionnelles** : montant, timestamp, pays, type de transaction…

* **Encodage positionnel** : hop relatif au nœud de référence (inspiré des embeddings positionnels classiques et learnable).

* **Encodage structurel** : degré, centralité, densité, cycle interne du groupe.

* **Encodage contextuel** : type de compte, risque métier, variation géographique, motifs connus.

* **Encodage de groupe** : catégorisation métier selon les règles AML (flux entrant, anomalie temporelle…).

Ces encodages donnent au Transformer un contexte riche pour chaque nœud avant l’attention.

##### 2. Bloc Transformer et attention adaptative:
L’attention entre nœuds est calculée via :

![formule](https://miro.medium.com/v2/resize:fit:640/format:webp/1*eS5YOO7oXHqscm4zIwEvlA.png)

au quelle on a introduit un biais $$B𝑖j$$ d’attention qui peut intégrer les techniques inspirées des LLM:

 * **Rotary Positional Embedding (RoPE):**

      - Chaque vecteur **Query/Key** est rotatif en fonction de la position (hop).Cela encode la relation relative et la direction des flux entre hops, utile pour détecter les cycles ou schémas de propagation :

         **Q**$j$ , **K**$j$ = **RoPE**( ***Q𝑖*** , ***K***$j$ , **hop𝑖** , **hop**$j$)
  * **Biais relatif / Relative Position Bias (inspiré de T5)**
      - le model apprend un vecteur de biais $Brel​$ ($i$ , $j$) selon les differences de hop. Cela lui permet de favoriser ou pénaliser l’attention entre nœuds proches ou éloignés dans le motif:

           $Bij$ = $Brel​$( **hop𝑖** , **hop**$j$ )

* **ALiBi (Attention with Linear Bias)**

    - Un biais linéaire sur l’attention selon la distance inter-hop:

       $Bij$ = $−α$ ⋅ |**hop𝑖** − **hop**$j$|

Après application de l’attention, chaque nœud obtient un embedding enrichi.

##### 3. Virtual Node – agrégation globale
Pour résumer le motif entier, on introduit un nœud virtuel 𝑣:

* $v′$ = $Aggregate$ $({hi′​}i=1..N​)$
$v′$ contiendra l’information globale du sous-graphe, y compris les patterns de flux et les dépendances multi-hop.

##### 4. Rétropropagation contextuelle
Le vecteur global 𝑣′ st redistribué aux nœuds pour enrichir leurs embeddings : 

* $hi′′​$ = $hi′​+g(v′)$

* $g$ peut être un MLP ou une projection linéaire.

Chaque nœud reçoit ainsi la conscience globale du motif, tout en conservant ses informations locales.

##### 5. Classification
Pour le résultat de sortie une classification multi-tâche, détectant à la fois les transactions suspectes et les patterns globaux:

* **Score par nœud (transaction)**:

   $score$ $i$ = $σ(Whi′′+b)$

* **Score par motif (sous-graphe complet)**:

   $score$ $motif​$ = $σ(W′ ⋅ mean({hi′′})+b′)$