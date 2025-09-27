# Group Aggregation (GA)
Formule générale (GAGA original):
Pour un nœud cible 𝑣, un groupe 𝑔 ∈ {1..𝑃} et un hop 𝑘:  

$$hv,g​(k)=1∣Vv,g​(k)∣α ​u∈Vv,g​(k)∑​φ(xu​,eu,v​)$$  

$$𝑉𝑣,𝑔(𝑘)$$ : ensemble des voisins de 𝑣 à distance 𝑘 appartenant au groupe 𝑔  
φ(⋅) : projection (MLP/linéaire) des features du nœud et de l’arête   
α∈[0.5,1] : facteur de normalisation (évite qu’un groupe avec beaucoup de voisins domine).  
Ainsi, au lieu d’un seul vecteur par nœud, on génère une séquence structurée :   
$$Hv​=[hv​∣∣hv,g1​(1)​,…,hv,gP​(1)​∣∣hv,g1​(2)​,…]$$   
C’est cette séquence que le Transformer va traiter.

## GAGA adapté à ce projet:



